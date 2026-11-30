# battle-city-3d 项目上下文快照（2026-11-30）

> 供后续窗口接续。敏感信息按本窗口"只记路径"实践从简——部署凭据/IP 见 zcode 私有记忆 `tank3d-battle-city-project`。

## 一句话现状

three.js《坦克大战》复刻，公开仓 `vicfei/battle-city-3d`（MIT，英文主文档 + zh-CN 翻译）。**M1 单机核心已完成并部署**（issue #1–#9 关闭，里程碑 M1 关闭）；M2 在线组队（#10–#12）未开工。

## 关键路径

- 本地克隆：`/home/ubuntu/tank3d`（main；构建 `npm run build`，启动 `npm start`）
- 部署：systemd `battle-city-3d.service`，PORT=8410，开机自启；改码流程 = main 合 PR 后 `npm run build && sudo systemctl restart battle-city-3d`
- 设计文档（权威）：仓库 `docs/DESIGN.md`（en）/ `docs/zh-CN/DESIGN.md`（zh）；改设计须双语文档同步
- 回放/演示资产：`src/client/public/demo.json`（seed 3 胜局快照日志）；GIF `docs/assets/demo.gif`；重录 `npm run record-demo && npm run capture-demo`
- 推广材料：`/home/ubuntu/tank3d-promo/`（XHS 文案 + 配图 9 件，打包 xhs-materials-20261129.tar.gz；wsl2 侧 scp 拉取）

## 已定关键决策（改动需走 issue→PR）

- 纯 2D 俯视模拟（shared/ 无 DOM/Node API），three.js 仅表现层；服务器权威 30Hz tick / 15Hz 快照 / JSON；客户端预测已实现本地玩家移动（shared/sim/movement.ts 与引擎共用规则）
- 房间码制、无账号、HTTP 直连（预留全局口令）；玩家间无伤害；按住连发；道具仅玩家生效
- 仓库纪律（AGENTS.md）：公开仓禁写节点私有信息；英文优先；issue→分支→PR，自审自合并（fleet DISCIPLINES §5）

## 待办（下一步）

- M2：#10 房间与大厅、#11 快照同步双人化、#12 Bot 队友位（bot.ts 驱动器已就绪，接 add_bot 即可）
- M3：#13 预测补火力/道具状态重放（已部分完成）、#14 断线重连、#15 BGM 全音效包、#16 演出
- M4：#17 测试扩充、#18 部署套件文档化、#19 发布打磨（真实截图已可替换 preview 图）
- 试玩反馈待收集：难度/手感调节（用户试玩后定）

## 已知坑（排障记录）

- 握手禁止固定延迟（慢链路竞态，#24）；UI 状态用 e2e DOM 断言而非截图目测（#26 教训）
- vite 多 HTML 入口须绝对路径 rollupOptions.input；npm 拦 esbuild postinstall 需 `node node_modules/esbuild/install.js`
- 无头验证：playwright 缓存 Chromium + `--enable-unsafe-swiftshader`；回放 seek 可做确定性逐帧截取
