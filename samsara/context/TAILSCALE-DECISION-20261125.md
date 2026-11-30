# Tailscale 四节点部署决策备忘（2026-11-25 · singapore 起草，owner 裁决用）

> 背景：dsh v2.0.1 节点路由已落地（PR #180，回环 e2e 全绿），Phase 3 验收最后一格 =
> fleet dogfood（设计文档既定首对 **singapore ↔ wsl2**）。四节点现状：均未装 Tailscale
> （SG 已实证无二进制/包/服务痕迹；其余三节点无相反证据）。

## 两个方案（不互斥，建议先后都做）

### 方案 B —— SSH 反向隧道（零新账号，本周即可首 dogfood）【推荐先做】

wsl2 已有到 SG 的 SSH 通道（format-patch 中继配方在用）。一条 autossh 反向隧道即可把
wsl2 的 A2A 端点暴露到 SG 回环：

```sh
# wsl2 侧（可挂 systemd/计划任务保活）：
autossh -N -R 127.0.0.1:8792:127.0.0.1:8791 sg
# wsl2 引擎（若它要做父）：经既有 ssh -L 正向隧道达 SG 的 8791，无需公网暴露
```

- SG 侧 `policy.teams.endpoints`: `{ "wsl2": "http://127.0.0.1:8792/a2a" }`。
- 优点：复用既有 SSH 信任，零新账号零审批，当天可跑通 sg↔wsl2 首对委托。
- 局限：点对点、非舰队 fabric；win11/shanghai 不覆盖；不适合作为长期形态。

### 方案 A —— Tailscale overlay（设计文档既定形态，舰队长期方案）

| 节点 | 安装 | 认证方式 | 风险/备注 |
|---|---|---|---|
| singapore | `curl -fsSL https://tailscale.com/install.sh \| sh`（sudo 已验证免密） | headless：`tailscale up` 打印 auth URL，owner 任意浏览器打开批准 | 公网直连，最顺 |
| wsl2 | 同上（WSL2 内原生可用，tun 设备正常） | 本机浏览器点一次 | NAT 后正是主场 |
| win11 | Windows MSI 安装包 | 本机浏览器 | 与 wsl2 同机不同环境（protocol 已记：两套独立安装，条目不合并） |
| shanghai | 同 linux 脚本 | auth URL | **中国大陆网络风险**：Tailscale 控制面（login.tailscale.com）与 DERP 中继在境内时通时断；若 P2P UDP 打洞成功则无碍，否则该节点可能长期走不通——部署时单测，不通则暂缓该节点 |

- owner 一次性动作：登录/创建 tailnet（免费档 100 设备足够）+ 每节点批准设备。
- MagicDNS 后端点即主机名：`http://sg:8791/a2a`、`http://wsl2:8791/a2a`——与
  `policy.teams.endpoints` 的 node→URL 映射天然对齐。
- 引擎侧（各节点）：`A2A_HOST=0.0.0.0`（或绑 tailscale IP）+ 每节点 A2A_TOKEN +
  policy.a2a.allowedAgents 互列 + teams.endpoints 填 MagicDNS URL。
- ACL 建议：默认全通（私人 tailnet）起步，稳定后可收紧为仅 8791 端口互通。

## 前置条件（与 Tailscale 无关但 dogfood 必需）

四引擎现跑 1.8.0 检出，无 A2A/teams 能力——**dogfood 前须升级到 2.0.x**（队列第 2 项，
owner 定时机；涉及守护进程停/启两条命令纪律，本会话不擅动运行中引擎）。

## 建议裁决

1. 本周：方案 B 先跑通 sg↔wsl2 首 dogfood（我可以立刻准备 SG 侧配置与验收脚本）。
2. 并行：owner 注册 tailnet + 批四设备 → 方案 A 作为常设 fabric（shanghai 视连通性缓议）。
3. 引擎升级时机由 owner 一并拍板（建议 dogfood 前完成，2.0.1 已含节点路由）。

---
## 执行状态（2026-11-25 当日）

- **方案 B SG 侧已落地**：dogfood 引擎（8799）升级 v2.0.1 重启（进程组外科式停/启，其余三引擎未动）；
  A2A 端点 127.0.0.1:8791 armed（bearer）；policy v10（a2a+teams+endpoints：singapore 自环、wsl2→:8792 待隧道）；
  executor 模板已分支（DSH_TARGET_URL → a2a send --wait，timeout 提至 30min）。
- **活体验证已过（入站）**：message/send → 工单 #76 → LLM 工人（deepseek-v4-flash）→ input-required
  + 报告回传——.dsh/ 属仓内 gitignore 脚手架，无可提交物即诚实停人，协议状态映射按设计工作。
- **wsl2 任务卡已备**：`~/PROMPT-wsl2-a2a-dogfood-20261125.md`（隧道命令 + 引擎升级 + 验证清单），
  owner 粘入 wsl2 窗口即启动首对 dogfood 正片（跨节点出站委托）。
- 方案 A（Tailscale）仍待 owner 裁决；dogfood 不再被它阻塞。
