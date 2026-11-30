# 交接 Prompt：新加坡节点 ZCode 会话续接（2026-11-22）

> 交接来源：sg-weknora-cont 窗口（R62-R84 轨迹），上下文将满。
> 接收窗口照本卡自取最新纪律与登记册，调用方不再手工补粘。

## 固定启动块

- 开工前先读 https://github.com/vicfei/protocol 的 `COORDINATION.md` 与 `DISCIPLINES.md` 并遵守
- 读登记册尾部：`/home/ubuntu/WeKnora/.context/upstream-issues-register-merged-20260907.md` 的 R62～R84 段
- 读项目边界令：`/home/ubuntu/WeKnora/AGENTS.md`（含承诺点预检④ + 竞争令）
- 承诺点预检：`bash ~/WeKnora/.context/preflight-upstream.sh [目标issue]`

## 任务上下文

见登记册 R62-R84 + 前一交接 `/home/ubuntu/WeKnora/.context/HANDOFF-sg-session-20261110.md`（R55-R61 段）。

关键在途项（R80-R84 时点快照，须取现值）：
- Tencent/WeKnora PR #5591（E 案修复 #5305）：当时 MERGEABLE CI 绿；上游漂移持续
- CubeSandbox #2142：已 MERGED（wsl2 执行）
- #5716：CLOSED（#5721 竞品覆盖）
- image_vector 姊妹 bug：证据备好（.context/imgvec-sister-repro-evidence.md），等 #5591 状态变化
- vicfei/dsh-research：双语化完成（a84ae40）
- vicfei/dsh-gap-radar：hub-landscape-2026-11.md + 下载看板（48h 结转已修）
