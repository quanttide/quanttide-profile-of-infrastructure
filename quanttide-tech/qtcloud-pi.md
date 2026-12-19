# qtcloud-pi（服务入口不能常驻，Agent 运行时应随取随用）

> 2026-12-19 账单排查与按需化方案。qtcloud-pi 是 Pi 的薄适配服务：对外提供 Agent 创建、消息、工作区文件接口，内部用 E2B SDK 管理 Agent Sandbox 极速版。

## 今日发现

智能体沙箱是账单里的主要消耗项，主要来自 7 个服务沙箱：12-18 连续发布时，每次部署都新建服务沙箱而不清理旧实例；默认模板 `base` 是 2 vCPU / 2 GiB，`SERVICE_TIMEOUT_MS` 默认 24 小时。

已先做止血：

- 新建低配模板 `qtcloud-pi-service`（1 vCPU / 1024 MB / 10240 MB），基于 `base` 镜像；
- 默认模板切到 `qtcloud-pi-service`，`SERVICE_TIMEOUT_MS` 从 24 小时降为 1 小时；
- 服务沙箱写入 metadata `qtcloud-pi-role=service`，部署健康后清理旧服务沙箱；
- 重启部署验证：新服务沙箱 `/health` 正常，清理了 5 个旧版 `legacy-service` 沙箱。

但 1 小时 TTL 只是缩短常驻，不是零空闲按需。

## 需求

- 没有请求时不应该为 qtcloud-pi 的接入层付费；
- 上层 `qtcloud-work` 无感：会话里的 `AgentID` 可复用，Agent 过期时返回明确的 404 让调用方重建；
- Agent 运行环境按 Agent 创建与释放，不随部署叠加；
- 内网访问仍是唯一入口，不暴露公网。

## 意图

- qtcloud-pi 的 provider HTTP 服务从 Agent Sandbox 服务沙箱迁到 FC 3.0 按量函数，空闲缩容到 0；
- `AgentManager` 无状态化：内存 Map 只做缓存，未命中时按 `agentId` 用 E2B SDK `Sandbox.connect` 重连 Pi 运行时沙箱；
- 部署只保留 Pi 运行时沙箱相关逻辑，不再创建服务沙箱；
- 服务入口固定为 FC 内网 HTTP 触发器地址，qtcloud-work 的 `QTCLOUD_PI_BASE_URL` 改为指向该地址。

## 规格

- 服务端：TypeScript + Hono，容器镜像跑在 FC 3.0，0.5 vCPU / 512 MB，函数超时 300 秒；
- 入口：FC 内网 HTTP 触发器（`disableURLInternet = true`），同 VPC 内 qtcloud-work 经内网访问；
- Agent 生命周期：
  - 创建：`Sandbox.create(template, timeoutMs)` → setup/start → 等待 `/health` → `createSession(sandboxId)`；
  - 已有 Agent：先从本地缓存查找，未命中则 `Sandbox.connect(agentId)` 重连，不重复 setup/start/createSession；
  - 沙箱不存在或已过期：`SandboxNotFoundError` / 404 统一转成 HTTP `404`；
  - 运行时沙箱默认 TTL 30 分钟（`SANDBOX_TIMEOUT_MS`），释放走 `DELETE /agents/{id}`；
- 配置沿用 `E2B_API_KEY`、`DEEPSEEK_API_KEY`、`GITEA_BASE_URL`、`GITEA_TOKEN`、`AGENT_TEMPLATE`、`PI_MODEL`；
- 网络走 `quanttide-platform` 系统级 VPC 与 Agent Sandbox PrivateLink 终端节点，控制面与运行时域名均用私网地址。

## qtcloud-work 适配

- `QTCLOUD_PI_BASE_URL` 指向 qtcloud-pi 的 FC 内网触发器；
- 去掉服务沙箱流量令牌假设：FC 内网触发器不需要 `e2b-traffic-access-token`；
- `workspace/changes` 与 `workspace/apply` 遇到 qtcloud-pi 的 404，返回明确的 `404 not_found`，并清掉会话记录里的 `AgentID`，由调用方重新初始化；
- `sendMessage` 保留「Agent 过期重建并重试一次」；
- 创建 Agent 冷启动超时默认上调到 180 秒，和 qtcloud-work FC 超时对齐；
- 补充 Agent 过期与 404 语义测试。

## 落地与验证

- qtcloud-pi provider 已迁到 FC 3.0 按量函数 `qtcloud-pi-prod`（0.5 vCPU / 512 MB / 300 秒，内网 HTTP 触发器，空闲缩容到 0），Terraform 管理函数、角色、触发器与 PrivateLink 终端节点；
- `AgentManager` 无状态化：缓存未命中按 `agentId` 重连运行时沙箱，缺失统一 `404`；
- qtcloud-work 已发布 `provider/v0.1.2-alpha.1`，`QTCLOUD_PI_BASE_URL` 指向 `https://qtcloud-pi-prod-<hash>.cn-hangzhou-vpc.fcapp.run`；
- 端到端验证：经 qtcloud-work assistant 发送消息返回流式事件，随后释放会话成功；
- 已清理旧 Agent Sandbox 服务沙箱与默认 VPC 的旧 PrivateLink 终端节点，平台 VPC 终端节点保留。

（2026-12-19）
