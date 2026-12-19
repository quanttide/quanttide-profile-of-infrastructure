# qtcloud-gitea（常驻成本的根因是预留实例默认值）

> 2026-12-19 账单排查与 terraform 收敛。自托管 Gitea，跑在 FC 3.0 容器镜像上，数据在 RDS 与 NAS，产物在 OSS。

## 今日发现

账单排查中，函数计算里的 `qtcloud-gitea-prod` 是主要消耗项。不是健康检查、不是请求量，根因是 Terraform 的预留实例默认值：

- `alicloud_fcv3_provision_config` 由 `fc_provisioned_instances` 控制，默认 `1`；
- 函数规格默认 `fc_cpu = 2`、`fc_memory = 4096`，预留实例 `target = 1` 且 `always_allocate_cpu = true`；
- 实例一创建就常驻计费，与有没有请求无关。

## 需求

- 自托管 Gitea 要随时可访问，但不允许为了「热」而长期占用高配预留容量；
- 成本要能从 Terraform 变量看出来，默认值必须是按量、非常驻；
- 健康检查是可用性保障，不承担成本原因。

## 意图

- 把常驻收敛成显式开关：默认不预留实例，需要时再显式调 `fc_provisioned_instances`；
- 规格降到够用即可，避免为低并发仓库养高配实例；
- 成本项与 Terraform 变量一一对应，改配置就能改账单。

## 规格

- `fc_cpu = 1`、`fc_memory = 1024`（原 2 / 4096）；
- `fc_provisioned_instances = 0`，不创建 `alicloud_fcv3_provision_config`（原默认 1）；
- `alicloud_fcv3_trigger` 保留 FC 内网入口，健康检查保留；
- 修改落在 `manifests/terraform/variables.tf`（与 `fc.tf` 注释、README、开发指南同步）。

## 落地与验证

- 应用仓 `qtcloud-gitea` 提交 `88dfa3d`，父仓提交 `f390d69`；
- 线上 `qtcloud-gitea-prod`：`cpu=1`、`memorySize=1024`、`lastUpdateStatus=Successful`；
- 预留配置：`target=0`、`current=0`；
- 远端 `qtcloud-gitea/terraform.tfstate` 中函数为 1 vCPU / 1024 MB，且已无 provision config 资源。

（2026-12-19）
