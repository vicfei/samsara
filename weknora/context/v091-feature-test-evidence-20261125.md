# WeKnora v0.9.1 五特性实测证据档（新加坡节点，2026-11-25）

日期：2026-11-25｜窗口：sg-weknora-cont｜栈：compose 项目 `weknora-official`（`/home/ubuntu/weknora-official`）
镜像：app/frontend/docreader 均 `wechatopenai/weknora-*:v0.9.1`，DB `paradedb/paradedb:v0.25.11-pg17`｜迁移版本 137（dirty=false）｜租户 10000

标注约定：**【复核】** = 收官阶段在 v0.9.1 栈上重新取到的一手输出；**【前半段】** = 本任务前半段实测、本轮未重取（原始输出随上下文压缩丢失）。
上游状态比对基准：`Tencent/WeKnora` main @ `71c32af927`（2026-11-24T06:57Z，preflight 实时 fetch 与之吻合）。

## 1. 节点变更记录（本任务对节点做的改动）

1. **切到 v0.9.1**（15:04 CST 前后）：app/frontend/docreader/postgres 四容器换镜像；`schema_migrations` 134 → 137。
2. **扩展目录升级**（17:28–17:30 CST，按官方文档 `website-docs/01-getting-started/06-paradedb-upgrade.md`）：
   - 起因：数据卷里 pg_search 扩展目录仍是 0.22.2 / vector 0.8.1，而二进制是 0.25.11。迁移 000099/000115 是一次性的，旧镜像时期已记为执行过，换镜像后不会重跑——文档"自动迁移的范围"一节明确写了这种情况必须手工执行。
   - 步骤：停 `WeKnora-app`（17:28:23，确认 0 连接）→ `pg_dumpall` 备份 → 在临时库 `wkn_pgtest` 上演练 → 依次在 `paradedb`、`template1`、`WeKnora` 三个库的事务内执行 `ALTER EXTENSION pg_search UPDATE` / `ALTER EXTENSION vector UPDATE`（均 rc=0）→ 删临时库 → 验证 → 起应用（17:29:40，约 9 秒后 healthy，日志 "Database is up to date (version: 137)"）。
   - 应用停机窗口：**17:28:23–17:29:40 CST，约 77 秒**。
   - 备份：`/home/ubuntu/weknora-backup-20261125-1728-pre-ext-upgrade.sql`（pg_dumpall，6,942,229 字节，mode 600，sha256 前缀 `0d5fbec45ae01b0c`）。**内含加密密钥材料，不要打印、不要外传。**
   - 终态【复核】：三个库均为 pg_search 0.25.11 / vector 0.8.4；`paradedb.version_info()` = `0.25.11|release`；0 个无效索引；204 embeddings / 228 chunks / 21 KB。
3. **节点上关键词检索当前是坏的（上游 #4899，不是节点配置问题）**【复核】2026-11-25 18:11–18:12 CST，在 `v091-img-text` 上做三相对比：
   - 现状（节点上全部 21 个在用知识库的 `question_generation_config` 均为空）：默认混合检索 → 200、10 条命中，但关键词那一半在数据库里报 `Unsupported query shape`（应用日志 `internal/application/repository/retriever/postgres/repository.go:311`），**实际只返回了向量结果**；纯关键词检索（`disable_vector_match:true`）→ `500 code=1007`，消息是数据库原文；纯向量 → 200、10 条。
   - 变通办法（来自 #4899 评论）：把该库 `question_generation_config` 设为 `{"enabled": true}` 后，纯关键词 → 200、5 条命中，数据库不再报错；还原为空后立刻又变回 500。测试库已还原为空。
   - 影响：在本节点做检索相关测试，拿到的"混合检索"其实是纯向量。需要关键词检索时先给该库打开上述开关——注意打开后该库之后新入库/重建的文档会走 LLM 生成问题，产生模型用量。数据库容器是 2026-11-25 15:04:38 CST 随切版以 `paradedb/paradedb:v0.25.11-pg17` 重建的；切版前本节点是否也这样，今天没有验证。未对任何知识库应用变通办法。

## 2. #4899：ParadeDB 关键词检索 panic（前称 IM9）【前半段】

- 即上游 #4899（2026-10-30 开，bug + needs-triage，无 assignee，4 条确认评论，含生产数据）。**不投第三个 PR**：#4908（+41/−3，CI 绿）与 #5611（+90/−2，附集成测试）两个正确的小 PR 已排队数周，瓶颈是维护者分诊。
- 根因：`paradedb.score()` 是占位函数，函数体是 `panic!("Unsupported query shape…")`（pg_search 0.25.11 `customscan/basescan/projections/score.rs`），靠规划期被 Custom Scan 替换。只要 WHERE 里有任一**列对列**比较，`extract_all_possible_quals` 返回 None → 退化为普通 `Index Scan` + `Filter` → `score(id)` 由常规执行器求值 → **返回行数 ≥1 时必然 panic**（0 行不报错）。
- 触发点：PR #4096 引入的"排除生成问题"谓词含两处列对列比较（`source_id <> chunk_id`、`substr(source_id, 1, length(chunk_id) + 1) = chunk_id || '-'`），而它在 `QuestionGenerationDisabled(kb)`（配置为 nil 或 enabled:false）时挂上——也就是几乎所有文档型 KB。
- 修法已在本节点验证等价：`starts_with(source_id, chunk_id || '-')` 保住 Custom Scan。
- 测试方法教训：用 `SELECT count(*) FROM (SELECT paradedb.score(id) … LIMIT n)` 做探针是错的——外层不引用 `score()` 时规划器会把它剪掉，panic 永远不会触发。必须跑与应用完全相同的语句形态并看 EXPLAIN。

## 3. 可提交 PR 的候选（按价值排序）

### A. 个人凭据保险库加固（新特性，v0.9.1 迁移 000136）

| 项 | 现象【复核】 | 代码锚点（v0.9.1 = main） |
|---|---|---|
| V1 删除后密文留在库里 | 创建 → 200；删除 → 成功，列表不再显示，再删返回 404 "saved credential not found"；**DB 行仍在，`deleted_at` 已置，`secret_ciphertext` 长度 229** | `internal/application/repository/credential_vault.go:106-112`（普通 GORM 软删除）；`internal/types/credential_vault.go:42`（`DeletedAt gorm.DeletedAt`）；`migrations/versioned/000136_credential_vault.up.sql:20` 给 `deleted_at` 建了索引，但全仓没有任何清理代码 |
| V2 空用户名被接受 | `username: "   "` → 200，落库为 `''` | `internal/application/service/credential/vault.go:129-136`（`normalizeUsername` 只查长度；对比 `checkPassword` 有 "password is required"） |
| V4 尾随 JSON 垃圾被接受 | `<合法对象> {"evil":1} trailing` → 200 并创建 | `internal/handler/credential_vault.go:51` 起的 `decodeVaultBody`：只调一次 `Decode`，不检查后面是否还有内容 |

修法：删除改硬删除（`Unscoped().Delete`；产品没有"恢复"功能，唯一索引本身是 `WHERE deleted_at IS NULL` 的部分索引，硬删除不影响重建同名条目）；`normalizeUsername` 加非空校验；`decodeVaultBody` 解码后再读一次确认 EOF。V3（保险库未调用 `types.CheckSameSite`）【前半段】不可利用，可并入也可不并入。

### B. 图片查询加固（#4823 引入的 `query_image`）

| 项 | 现象【复核】 | 代码锚点（v0.9.1 = main） |
|---|---|---|
| IM1 纯图片查询触发空查询重排 | 200，但 `meta.rerank.outcome = "model_error"`，`error` 里是厂商原文 `status 400 … "query should not be empty"`；每次纯图片请求都白白调一次重排模型后回退 | `internal/application/service/chat_pipeline/rerank.go:39-182`：只跳过"无候选"和"无模型"两种情况，没有空查询守卫，第 122 行直接用 `RewriteQuery` 调 `reranking.Rerank` |
| IM2 多库图片查询静默丢库 | `mm-on + text` 两库 → 200，命中全来自 `mm-on`，`meta` 只有 `rerank` 一个键，没有任何"某库被跳过"的提示；同一条件单库时却是 500 | `internal/application/service/chat_pipeline/search.go`：分组嵌入失败只记第一条错误并跳过该组（:521-535，:637）；`OnEvent` 只有"出错且零结果"才报错，有部分结果就只打日志 `kb_search_partial_failure`（:127-135） |
| IM5 客户端错误返回 500 | 单库模型不支持图片 → `500 code=1007`（消息本身清楚且可操作）；文本字节声明成 PNG → `500 code=1007` | `internal/application/service/knowledgebase_search.go:87,93`：返回裸 `fmt.Errorf`，被归类为内部错误 |
| IM5b 声明类型白名单与嗅探不一致 | 同一张 PNG：裸 base64 → 200；`data:image/png;base64,…` → 200；`data:application/octet-stream;base64,…` → `400 "query_image must be one of png, jpeg, webp or gif"`。而错声明成 `image/gif` 的 PNG 能过门，文本声明成 `image/png` 也能过门、到下游嗅探才失败（变成上面的 500） | `internal/handler/session/qa.go:1085-1090`：`if mediaType == "" { mediaType = http.DetectContentType(decoded) }`——有声明就不嗅探 |
| IM4 纯图片 + 关向量 → 空成功 | `query_image` + `disable_vector_match:true` → 200，0 命中，`rerank.outcome = no_candidates`。图片没有关键词形态，这个组合永远不可能有结果 | `internal/handler/session/qa.go` 的 `knowledgeSearchOptions` 只拒绝两个 disable 同时为 true |
| IM11 纯空白查询被接受 | `query: "   "` → 200，10 条命中，且重排照常执行 | `internal/handler/session/qa.go:947`：`request.Query == ""` 精确比较，没有 `TrimSpace` |

修法要点：重排阶段在"查询文本去空白后为空"时跳过并给出独立 outcome；多库图片查询把被跳过的目标放进 `meta`（或按 `GetQueryImageEmbedding` 注释里自己写的原则——"静默回退会答非所问"——任一目标不支持就整体报错）；这几类请求级错误改成 400 族；`decodeQueryImage` 一律先嗅探（声明类型仅用于一致性校验）；`query_image` + `disable_vector_match` 直接 400；空检查加 `TrimSpace`。全部是单元测试可覆盖的小改动。

### C. 语音输入错误分类（#4804 引入）

| 项 | 现象【复核】 | 代码锚点（v0.9.1 = main） |
|---|---|---|
| VC1 智能体保存不校验 `asr_model_id` | PUT 智能体，`asr_model_id` 填悬空 UUID → 200；填 `'not-a-model-id'` → 200；填聊天模型 ID → 200。随后转写：前两者 `500 code=1007 "failed to load ASR model"`（details: "model not found"），后者 `503 code=1008`（details 带厂商 `status 404` 原文） | `internal/application/service/agent_service.go:1650-1664`：`ValidateConfig` 只管 `MaxIterations`，全文件无 ASR 字样。对比：租户默认设置 `internal/handler/tenant_default_settings.go:83-88` 和 KB 解析设置 `knowledgebase.go:711` 都校验了 `ModelTypeASR`——同一字段三个入口，只有智能体漏了 |
| VC3 转写失败一律 503 | 【复核】模型选错 → 503；【前半段】超出厂商容量限制的音频 → 503（应为 400/413） | `internal/handler/session/voice_input.go:128`（模型加载失败是 :119 的 500）：`Transcribe` 的任何错误都包成 `NewServiceUnavailableError("transcription failed")`。应用自身上限 25 MiB，厂商上限可能更低 |

修法要点：智能体创建/更新时对 `asr_model_id` 复用 `requireModelType(…, types.ModelTypeASR, …)`；转写失败按厂商状态码分类（4xx → 400/413/422，传输错误和 5xx 才保留 503）。语音主流程本身正常：qwen3-asr-flash 端到端中文、英文转写均通过【前半段】。

### D. 低优先 / 未验证

- **WS1 Wiki 启动任务 ID 碰撞**（仅代码推断，未复现）：`internal/application/service/document_progress_start.go:96-105`，任务 ID = `wiki-start-<sha256(tenant:kb:knowledge:anchor_op_id)[:16]>`，遇 `ErrTaskIDConflict` 计入 `already_queued`。假设：任务重试耗尽被 asynq 归档后，归档记录在保留期内继续占用该 ID，此时"重试"会报已排队而实际不跑。要验证需要重新造一轮失败任务（本轮测试库已无残留的 wiki 待处理操作行）。
- **DD1 桌面接力会话槽位竞争**（仅代码推断）：`internal/handler/session/sandbox_desktop_ws.go`（`DESKTOP_BUSY` 相关路径）。

## 4. 已撤销或判定非缺陷（避免重复走弯路）

- **IM12 `vector_threshold: 2.0` 被接受**：余弦距离取值范围本就是 0–2，不是缺陷，撤销。
- **IM10 访问日志打印整张 base64 图片**：日志格式化器自带截断（超长字段显示为 `[redacted N chars]`），不成立，撤销。
- **IM5b 原表述"声明类型被信任"**：不准确。声明 `image/png` 的文本会被下游嗅探拦下；真正的问题改写为上表（通用二进制类型被拒 + 门禁与实际判定脱节）。
- IM3 / IM7 / IM13：判定不是缺陷【前半段】。

## 5. 其余特性的结论

- **文档与 Wiki 进度面板**：实栈通过；WS1 见上。
- **桌面接力（Sandbox browser handoff）**：后端票据接口代码审完，DD1 见上；浏览器接力流程本身**未测**。
- **图片查询与段落搜索**：检索接口层面结论见 B；引用命名来源知识库、点击引用跳回原文这两点属于界面行为，**未测**。后端侧 `references` 是 `SearchResult` 列表，只带 `knowledge_base_id`（ID、无名称）、`knowledge_title`、`start_at/end_at`、`source_locators`；这两点上游已有排队 PR（#5632、#5763）和我方 #5335，没有新的可认领缺陷。

## 6. 未测项（环境限制）

浏览器自动化后端在本节点不可用（`Browser backend '__no_browser_backend__' is unavailable`），以下只做了代码审阅或接口级验证，界面行为未测：语音按住说话的交互与转写结果插入输入框、桌面接力的界面流程、保险库的保存/填充表单、图片查询的拖拽上传与结果展示、引用的悬停与跳转、进度面板的展示与重试按钮。

## 7. 查重与门禁状态

- 上游查重（17:47 CST，issue + PR）：`credential vault delete` / `secret_ciphertext` / `credential_vault_items` / `"soft delete" credential` 均 0 结果；`query_image rerank` 只命中特性 PR #4823；`"cannot embed the query image"` 只命中引入该消息的 #4941；`asr_model_id` 只命中 #4804；`application/octet-stream` 的命中全是文档解析侧，与查询图片无关。**A、B、C 三组均无人认领。** 保质期 2 小时，开工前须重查。
- 上游 main 比对：A、B、C 涉及的全部代码位置在 main 上与 v0.9.1 一致，均未修复。
- preflight（17:46 CST，未带目标 issue）：**对工作区当前分支 `fix-wiki-finalize-batch` 报 ⚠️**——落后上游 42 个提交，且 4 个文件与上游新提交重叠（`internal/application/repository/task_queue.go`、`internal/application/service/wiki_ingest_batch.go`、`internal/application/service/wiki_ingest.go`、`internal/types/interfaces/task_queue.go`）。该分支上任何 push / 开 PR 前必须先 rebase 评估；新候选 PR 应从最新上游 main 另起分支，不要在这条分支上做。

## 8. 现场残留与清理记录

已清理【复核】：测试账号 `v091-viewer`（已停用，6 条令牌记录删除，旧令牌实测 401）、其两条成员关系、自建的空租户 10027（按仓储层语义软删）、会话 `v091-desk-s1`、保险库全部测试行（表已空）、`/tmp/wkn_token_viewer*`、`/tmp/v091` 下的大文件。产品没有删除用户的接口，`users` 表里留有一条停用的 `v091-viewer` 墓碑行。

保留（均带 `v091-` 前缀，方便在界面上亲手试特性，可随时删）：知识库 `v091-feat-test`、`v091-img-mm-on`、`v091-img-mm-off`、`v091-img-text`、`v091-prog-kbA…kbD`（含文档、分块、Wiki 页面）；智能体 `v091-voice-agent`；ASR 模型行 `qwen3-asr-flash`（节点上唯一的 ASR 模型，试语音输入需要它）。

未动：`repro-*` 系列、用户 `opencode-manual` / `b-user`。

## 9. 附带观察（任务范围外，仅记录）

节点注册模式为 `self_serve`（公开注册开放），前端绑定 `0.0.0.0:80`、应用 `0.0.0.0:8080`，主机 ufw 未启用。节点网卡只有私网地址（`172.22.48.15/20`），能否从公网直达取决于云侧端口映射与安全组，节点内部无法确认。

栈里有 5 个我无法归属的账号，均为注册当刻即登录、各自自动开了一个工作区。下表为【复核】读数（2026-11-25 18:00 CST；时间均为 CST——首版误写成 UTC 日期，且两个用户名漏了一个字母，已订正）：

| 账号 | 注册时间 | 工作区 | 令牌记录 | 当前有效令牌 | 审计记录 |
|---|---|---|---|---|---|
| `zz59422x7723` | 2026-11-02 02:57 | 10020（成员关系已删） | 8 | 0 | 0 |
| `zzwf5927cf@example.com` | 2026-11-05 18:32 | 10023 | 2 | 0 | 0 |
| `zzwkiknvtf` | 2026-11-14 05:57 | 10024 | 2 | 0 | 0 |
| `zzwk91441izazv` | 2026-11-16 17:14 | 10025 | 4 | 0 | 1 |
| `wkn73rdug3` | 2026-11-20 06:10 | 10026 | 2 | 1 | 0 |

- 这 5 个工作区的会话、知识库、模型均为 0（含已删除行）——**没有任何实际用量**，没有模型额度被消耗的迹象。
- 唯一一条审计记录：`zzwk91441izazv` 注册 3 分钟后请求 `GET /api/v1/system/admin/users`，被 `rbac.access_denied` 拦下。
- 本机溯源（18:05 CST）：对 `.bash_history`、`sessionlog`、`worklog-xnode`、`protocol`、`Naga`、`Samsara`、`WeKnora-portal-proxy`、`Awesome-RAG-Frontier`、`.config`、`.zcode`、`.local`、`Octop` 全文检索这 5 个名字，唯一命中是本次会话自己的记录；`WeKnora-portal-proxy` 的源码与文档里也没有注册相关调用。即本机没有任何脚本或会话创建过它们（不排除从别的设备手工注册）。
- 注册开关的生效优先级（v0.9.1 `internal/handler/auth.go:95-114`）：数据库 `system_settings` 的 `auth.registration_mode`（本节点无此行）> `config/config.yaml` 的 `auth.registration_mode`（本节点无此键；旧环境变量 `DISABLE_REGISTRATION` 本节点为 `false`，设为 `true` 会折算成 `invite_only`）> 硬编码默认值 `self_serve`（**本节点当前生效值**）。可选值 `self_serve` / `invite_only` / `invite_register`。
- 可选处置：注册模式改为 `invite_only`、停用这 5 个账号并吊销令牌、把 80/8080 收窄到内网或 Tailscale。未做任何处理，待用户裁定。

## 10. 过程教训

1. 上下文压缩后，摘要里的结论不能直接入档——本轮复核撤销了 2 项、改写了 1 项、收窄了 2 项。
2. 本节点并行后台子代理会撞 `[1302]` 限流，只能串行。
3. 节点到 DashScope（杭州）的跨境链路慢：小请求 1–7 秒，大文件上传会超时。
4. 换 ParadeDB 镜像后必须按文档手工升级每个库的扩展目录；一次性的迁移脚本不会重跑。
5. 辅助函数里把 `-i` 之类选项经 `${3:-6}` 传给 `head` 会报错——那条命令里 `cd` 还瞬时失败过一次，grep 实际跑在了另一个检出上。比对上游一律用绝对路径 + `gh api …?ref=main`。
