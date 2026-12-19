# 应用部署（CI + IaC + 阿里云）

> 主题：把量潮应用部署到阿里云——OSS 静态桶 + CDN + DNS + 证书，以及 provider 侧的 FC。
> 本篇只写当前成立的做法与系统的实际行为，括号内是该条的实证来源；过程记录归工作日志。

## 系统默认（动手前必须知道的）

这些默认值都不是部署想要的结果，不显式覆盖就会撞上：

- **新建 OSS 桶默认开启"阻止公共访问"**——`set-acl public-read` 报 `Put public bucket acl is not allowed`，bucket-policy 报 `Put public bucket policy is not allowed`。属账号级防护，admin 组带 `AliyunOSSFullAccess` 也一样拦，CLI 无法关闭。走私有回源，别折腾公共读（qtgame-tycoon 实证）
- **CDN 域名默认 HTTP only**——不绑证书就是 `SSL alert handshake failure`
- **`terraform apply -auto-approve` 只跳确认，不跳变量输入**——缺无默认值的必填变量时交互等待，CI 卡 15-20 分钟且日志不可见。必须 `-input=false` + 显式 `-var`
- **OSS 静态托管对未上传的 key 返回 `NoSuchKey` XML**，不返回 SPA 的 index.html——私有回源下 `error_document` 也不兜底，深链必须逐个上传无扩展名 key
- **CI 环境没有 terraform**——`terraform: command not found`（exit 127），须加 `hashicorp/setup-terraform@v3`
- **`manyuanrong/setup-ossutil@v1` 从未发布**——只有 `@v3.0`
- **CDN 域名首次添加后处于 `configuring`**——持续 5-30 分钟，须轮询 `DescribeCdnDomainDetail` 到 `DomainStatus=online` 再触发部署
- **泛域名证书只匹配一层子域**——`*.example.com` 覆盖 `health.example.com`，不覆盖 `studio.health.example.com`；两层子域须 acme.sh 单独签发
- **Let's Encrypt 拒绝通配符与显式同名域名同时下单**——只保留通配符即可
- **`acme.sh` 证书目录名含字面星号**（`*.example.com_ecc/`）——shell 不加引号会展开成一堆目录
- **阿里云 RAM 角色/策略是账号级共享**——`AliyunCDNAccessingPrivateOSSRole` 全账号站点共用一份，新项目同名创建报 409
- **`DescribeCdnDomainConfigs` 的 `--FunctionNames` 是逗号分隔字符串**——传 JSON 数组报 `InvalidFunctionName.ValueNotSupported`，功能名本身有效
- **单域名功能配置没有 Set API**——用 `BatchSetCdnDomainConfig`（`--DomainNames` + `--Functions`，函数 JSON 内含 `functionName`/`functionArgs`）
- **`aliyun oss set-acl` 设桶级 ACL 需要 `-b`**——否则按对象路径解析报错
- **`acme.sh` 子命令写作 `--issue`**——写成 `issue` 会被解析成密钥名
- **CDN 域名的备案号 Description 无 CLI 参数可设**——只能在控制台填

## 必查的接缝（两处必须一致，单看一边看不出来）

- **CDN 源站 ↔ 上传目标**：cdn.tf 的 `sources.content` 与 deploy 的 `OSS_BUCKET` 必须相同，不一致 → 回源空桶 → 全站 404。部署前 `aliyun oss ls oss://<桶>/` 数 Object Number 对比 cdn.tf
- **批量替换域名 ↔ DNS `rr` 独立值**：`sed 's/old.com/new.com/g'` 只命中完整域名串，cdn.tf 里 `rr = "health"` / `rr = "studio.health"` 是独立字段不被覆盖 → terraform 成功但 `nslookup` NXDOMAIN。替换后必须 `grep -B1 -A4 alidns_record cdn.tf` 人工核对
- **删资源 ↔ 引用者**：删了 fc.tf，outputs.tf 里 `alicloud_fcv3_function.this` 还在 → `Reference to undeclared resource`。删文件前 grep 全部 `data.` 与资源引用，outputs 只留实际存在的资源
- **上传桶 ↔ `-target` 列表**：桶必须有 terraform 资源且在 `-target` 里，不靠历史存在——否则 `NoSuchBucket`。每个上传桶都要显式建
- **本地 Flutter 版本 ↔ CI pin**：`flutter-version` 硬编码——先用某版把三条门禁在本机跑绿，再把 CI pin 升到那一版，升完核对 `which flutter` 指向同一版（曾有新旧两套 SDK 并存、`.bashrc` 指旧版）
- **workflow 里的文件名 ↔ 仓库实际文件**：写 `dist/favicon.svg` 而 public/ 里是 `vite.svg` → `Error: stat dist/favicon.svg`
- **入口文件的 Cache-Control ↔ 整包上传顺序**：`index.html` 及 Flutter Web 的 `manifest.json`、`flutter_bootstrap.js` 必须先传、带 `no-cache`，其余整包长缓存（`--exclude` 排除入口文件）。整包先传会让入口页带长缓存落地，窗口期内被边缘节点缓存 → 用户端白屏而本机 curl 全 200
- **workflow 提交时间 ↔ tag**：workflow 晚于 tag 提交时 tag push 不触发部署——删 tag 重打（`git tag -d` + `git push origin :refs/tags/<tag>` + 重打 + push）
- **`paths` 过滤 ↔ tag 推送**：`paths` 对 tag 同样生效，发布提交必须落在过滤路径内；把 workflow 文件自身也列进 paths，改 CI 才会被自己触发验证

## 报错的真实含义

报错描述的是它看到的那一层，不是出错的那一层：

| 报错说的 | 实际是什么 | 怎么办 |
|---|---|---|
| `InvalidCertificate.TooLong` | 证书目录的字面星号被 shell 展开，PEM 内容为空或拼接错乱 | `cat ~/.acme.sh/'*.example.com_ecc'/fullchain.cer` 加引号 |
| `InvalidSSLPub` | ① glob 匹配到多个 `*_ecc` 目录，拼了多张证书；② `tr -d '\n'` 删掉了 PEM 换行 | 单引号字面化目录名；PEM 原样 `$(cat ...)` 不删换行 |
| `InvalidFunctionName.ValueNotSupported` | `--FunctionNames` 要逗号字符串，传了 JSON 数组 | 功能名没问题，改参数格式 |
| terraform 卡住不动、日志空白 | 在等一个无默认值的必填变量 | `-input=false` + `-var <占位>` |
| `Reference to undeclared resource` | 复制模板漏 platform.tf，或 outputs.tf 残留已删资源的引用 | 补 data source，重写 outputs |
| `NoSuchBucket`（上传时） | 该桶没有 terraform 资源 / 不在 `-target` 里 | 新建 bucket.tf + 补 `-target` |
| `NXDOMAIN`（部署 success 后） | DNS `rr` 是独立值，没随域名串替换 | 手动改 cdn.tf 的 rr，重打 tag |
| `Put public bucket acl is not allowed` | 账号级"阻止公共访问"，不是 RAM 权限问题 | 放弃公共读，走 `l2_oss_key` 私有回源 |
| `gh run list` 显示 queued | 列表是缓存——实际可能 in_progress，也可能已被 cancel | 用 `gh api "repos/<o>/<r>/actions/runs/<id>" -q '.status + " " + (.conclusion // "")'` 直查 |
| `gh` 报 `could not read Username` | token 过期 | 公开仓 Actions 走未认证 API 就读得到，用 `curl api.github.com/...` |
| `curl` exit 60 但 `openssl verify` 返回 0 | 本地 CA bundle 缺根（hermes venv 的 certifi），不是站点故障；且 openssl 不校验主机名 | `curl --cacert /etc/ssl/certs/ca-certificates.crt` 对比；主机名不匹配看 python/curl 的 `Hostname mismatch` |

## 标准链路

```
<app>/* tag → Actions：
  terraform init（OSS 远程状态）+ apply（首次建基础设施）
  → build（flutter/npm）→ ossutil cp 上传 OSS 静态桶
  → CDN 刷新 → acme.sh 证书绑定（HTTPS）
```

## 流水线

### 四端验证（ci-verify.yml）

push/PR 触发：

| 端 | 工具 | 验证命令 |
|----|------|---------|
| cli (Rust) | dtolnay/rust-toolchain | cargo build + cargo test |
| provider (Go) | actions/setup-go | go build + go vet + go test |
| studio (Flutter) | subosito/flutter-action | flutter pub get + analyze + test |
| site (React) | actions/setup-node | npm ci + npm run build |

### 部署流水线（deploy-*.yml）

tag 触发，按前缀分工（`provider/*`、`studio/*`、`site/*`），避免组件 Release 互误触发：

```yaml
on:
  push:
    tags:
      - 'studio/**'  # 或 provider/** / site/**
```

关键 steps：

1. **Setup terraform**：`uses: hashicorp/setup-terraform@v3`
2. **Apply infrastructure**：`terraform init -backend-config=... && terraform apply -input=false -auto-approve -var ... -target ...`
3. **Setup ossutil**：`uses: manyuanrong/setup-ossutil@v3.0`
4. **Build + Upload + CDN refresh**

### ossutil 语法（v3）

```bash
# 正确（v3：源在前，目标在后，选项在后）
ossutil cp src/site/dist/ oss://bucket/ -r -f --meta=Cache-Control:public,max-age=31536000

# 错误（v1 参数顺序）
ossutil cp -r -f src/site/dist/ oss://bucket/
```

## Terraform

### 必加标志

```bash
terraform apply -input=false -auto-approve -var region=cn-hangzhou -var image=placeholder
```

所有无默认值的 variable 必须显式传 `-var`。

### `-target` 绕过共享资源冲突

CDN 私有回源的 RAM 角色是账号级共享（已由 `modules/cdn-auth` 或首个站点创建过），同名创建报 409。站点部署只需 OSS/CDN/DNS，跳过 RAM 与 FC：

```bash
terraform apply -input=false -auto-approve \
  -var region=cn-hangzhou -var image=placeholder \
  -target=alicloud_oss_bucket.studio \
  -target=alicloud_cdn_domain_new.studio \
  -target=alicloud_cdn_domain_config.studio_private_back \
  -target=alicloud_cdn_domain_config.studio_root_rewrite \
  -target=alicloud_cdn_domain_config.studio_https_force \
  -target=alicloud_alidns_record.studio
```

`-target` 自动带上依赖链。适用条件：CDN 域名配置不依赖 RAM 资源；若 CDN config 引用了 RAM role/attachment，需先 import 共享资源到 state。

### `-target` 的 state 后果

- `-target` 创建的资源进 state，其余不进
- 下次全量 apply 会尝试创建未进 state 的资源（RAM 等）
- 长期解法：共享 RAM 资源改为 data source 引用（对齐 qtcloud-secret 的 platform.tf 模式）

### 远程状态

```bash
terraform init -backend-config="bucket=<org>-terraform-state" \
  -backend-config="key=<app>/<scope>.tfstate" -backend-config="region=cn-hangzhou"
```

CI secrets `ALIYUN_ACCESS_KEY_ID/SECRET` → 环境变量 `ALICLOUD_ACCESS_KEY/SECRET`（terraform 不读 `~/.aliyun/config.json`）。

### 复制模板适配

从成熟仓库（qtcloud-secret 是完整版：providers/oss/cdn/fc/platform/locals/variables/outputs/versions + tfvars.example，10 文件含 FC 函数部署）复制时：替换 `<app>` 与域名；**移除 JWT/密钥相关**（provider 无鉴权时删 variables + fc.tf 环境变量）；`terraform fmt -recursive` + 残留 grep 校验。

## 私有回源与根路径

桶保持 `private`，CDN 开三个功能，公网访问全部经 CDN 鉴权回源：

```
aliyun cdn BatchSetCdnDomainConfig --DomainNames <域名> --Functions '[
  {"functionArgs":[{"argName":"private_oss_auth","argValue":"on"}],"functionName":"l2_oss_key"},
  {"functionArgs":[{"argName":"source_url","argValue":"^/$"},{"argName":"target_url","argValue":"/index.html"},{"argName":"flag","argValue":"break"}],"functionName":"back_to_origin_url_rewrite"},
  {"functionArgs":[{"argName":"enable","argValue":"on"}],"functionName":"https_force"}
]'
```

**根路径回源 403**：`/index.html` 等对象路径回源正常（`x-oss-cdn-auth: success`），但 `/` 返回 403 `You are forbidden to list buckets`——CDN 把 `/` 当作 OSS 列举请求回源，回源鉴权不覆盖。`back_to_origin_url_rewrite` 把 `/` 及未知路径改写为 `/index.html`（`flag: break`，`source_url` 用负向断言正则排除真实产物）。

排查方法：找一个同模式的线上域名（如 `strategy.quanttide.com`）做配置 diff，差异即答案。

**CDN 域名修改**用 CLI 直改（比 terraform apply 快且安全）：

```bash
aliyun cdn ModifyCdnDomain --DomainName <域名> \
  --Sources '[{"type":"oss","content":"<桶>.oss-cn-hangzhou.aliyuncs.com","port":80,"priority":20}]'
```

## SPA 深链

OSS 静态托管对未上传 key 返回 NoSuchKey XML，私有回源下 error_document 不兜底。workflow 用动态列举生成**无扩展名 key**（`--meta "Content-Type:text/html"`）：

```yaml
for s in $(ls -d data/series/*/ | xargs -n1 basename); do
  ossutil cp dist/index.html oss://BUCKET/series/$s -f --meta "Content-Type:text/html" ...
  ossutil cp dist/index.html oss://BUCKET/read/$s -f --meta "Content-Type:text/html" ...
  for f in $(ls data/series/$s/*.md | xargs -n1 basename); do
    ossutil cp dist/index.html "oss://BUCKET/read/$s/${f%.md}" -f --meta "Content-Type:text/html" ...
  done
done
```

章节 file 名无 `.md`（前端解析时去扩展名）——key 必须对应路由的实际路径段；只传一级 key 时更深路径仍 404。路由集合须动态列举，不硬编码。

## CDN 缓存

- **发版后刷新**：`aliyun cdn RefreshObjectCaches --ObjectPath https://<域名>/ --ObjectType Directory`——`main.dart.js` 等长缓存资源名不带 hash，不刷新则改版不生效
- **Service Worker 缓存种子数据**：CDN 托管 Web 时 Service Worker 加载种子数据形成缓存，而种子数据高频更新时 Service Worker 本身不变——种子更新不生效
- **白屏排查顺序**：先刷 CDN 边缘缓存 → 仍白屏则看浏览器控制台第一条报错、逐个核对资源可达性（`main.dart.js`、`assets/FontManifest.json`、`canvaskit.wasm` 应全 200）→ 资源都通再看渲染器首包（CanvasKit wasm 数 MB，弱网下白屏数秒是加载慢不是故障）

## 证书

签发与绑定（acme.sh 已配阿里 DNS 凭证，`~/.acme.sh/account.conf` 有 `SAVED_Ali_Key/SAVED_Ali_Secret`，`dns_ali` 自动加 TXT 验证）：

```bash
~/.acme.sh/acme.sh --issue -d <域名> --dns dns_ali --server letsencrypt
# 产物在 ~/.acme.sh/<域名>_ecc/{fullchain.cer,<域名>.key}

aliyun cdn SetCdnDomainSSLCertificate --DomainName <域名> --SSLProtocol on --CertType upload \
  --SSLPub "$(cat ~/.acme.sh/<域名>_ecc/fullchain.cer)" \
  --SSLPri "$(cat ~/.acme.sh/<域名>_ecc/<域名>.key)"
```

绑定后 30-60 秒生效，`curl https://<域名>` 验证 200。

- **两层子域单域名签发**：泛域名不覆盖，单独 `--issue -d <两层域>`；多层子域各需一张，串行签发，CDN 域名建好后统一绑定
- **续期自动重绑**：`~/.acme.sh/deploy-cdn-cert-<名>.sh` 作 `--reloadcmd`，续期成功后自动重新绑定（同款脚本已有 health、data-studio、tycoon 三份）
- **平台 SAN 清单不覆盖的子域**：quanttide-platform 的 `ssl-cert.yml` 不含非主域的通配符（如 `*.game.quanttide.com`），直接复用会导致 HTTPS 无法建立——须单独签发
- **绑定成功的标志**：`DescribeCdnDomainDetail` 的 `ServerCertificateStatus: on`

## 门禁进 CI：一个文件两个作业

分支/PR 只跑门禁，tag 才部署。先例 qtcloud-work 的 `release-studio.yml`；qtdata 沿用 `deploy-studio.yml`（家族注释里点名过，**别改名**）：

```yaml
on:
  push:
    branches: ['**']
    tags: ['studio/*']
    paths: ['src/studio/**', '.github/workflows/deploy-studio.yml']
  pull_request:
    paths: ['src/studio/**', '.github/workflows/deploy-studio.yml']

concurrency:                       # 按 ref 分组：分支上的门禁不会把正在跑的发布干掉
  group: deploy-studio-${{ github.ref }}
  cancel-in-progress: true

jobs:
  quality-gates:                   # 分支与 PR 触发，只跑门禁、不部署
    defaults: { run: { working-directory: src/studio } }
    # steps: Checkout → Setup Flutter(cache: true) → Pub get → Format → Analyze → Test
  build-and-deploy:
    needs: quality-gates
    if: startsWith(github.ref, 'refs/tags/studio/')
```

门禁三条按平台契约（Dart = `dart format` + `flutter analyze`）加 `flutter test`：

```yaml
- run: dart format --set-exit-if-changed --output=none .
- run: flutter analyze
- run: flutter test
```

已知的跨仓不一致：qtcloud-work 那份门禁只有 `analyze + test`，缺契约明写的 `dart format`——要不要回头补属跨仓改动，**问用户别自行动手**。

### 验证 CI 真跑了

公开仓的 Actions 走未认证 API 就读得到，推完等 1-3 分钟再查：

```bash
curl -s "https://api.github.com/repos/<owner>/<repo>/actions/runs?per_page=3" | python3 -c "
import json,sys
for r in json.load(sys.stdin)['workflow_runs']:
    print(r['name'], r['head_sha'][:7], r['event'], r['status'], r['conclusion'], r['html_url'])"

curl -s "https://api.github.com/repos/<owner>/<repo>/actions/runs/<run_id>/jobs" | python3 -c "
import json,sys
for j in json.load(sys.stdin)['jobs']:
    print(j['name'], j['status'], j['conclusion'])
    for s in j.get('steps', []): print('  -', s['name'], s['status'], s['conclusion'])"
```

判读：**部署作业 `skipped` 是正确结果**（分支推送不该部署）；门禁各步全 `success` 才算过。轮询 `for i in $(seq 1 12); do ... sleep 20; done`，`status` 变 `completed` 即停。别停在「本地三条绿」——同一份 workflow 在 GitHub 上真跑一次、读到逐步骤结果才是证据。

## 多站部署

一个应用部署多个 Web 站（官网 + 客户端子域）：

1. **IaC 复制资源组**：cdn.tf 复制域名块生成新资源组——`alicloud_cdn_domain_new.<新名>`（新域名 + 源站桶）+ **独立**的 config 三件套（`domain_name` 引用新资源）+ `alicloud_alidns_record.<新名>`（rr 为完整子域如 `studio.health`）；资源名注意不与已有冲突（`.studio` 被 site 用 → 新的用 `.studio_web`）
2. **workflow 补 apply 步骤**：从别的站复制的 deploy-studio.yml 可能没有 terraform 步骤——补 `hashicorp/setup-terraform@v3` + `terraform apply -input=false -auto-approve -target=<新资源组>`（state key 用 `<app>/studio.tfstate`）
3. **证书**：两层子域泛域名不匹配，acme.sh 单域名签发 → 绑定后 `curl` 验证 200
4. **CI 触发**：每站独立 tag 前缀（`site/*`、`studio/*`）
5. **CI 环境变量残留**：模板复制会带旧站 env（如 `PROVIDER_BASE_URL`/`AUTH_BASE_URL` 指向旧应用的 FC）——无鉴权应用可清理，不影响部署

## 按需与常驻（2026-12-19 实证）

- **FC 预留实例是显式的常驻成本**：`alicloud_fcv3_provision_config` 由 `fc_provisioned_instances` 控制；默认值不为 0 时，即使没有请求也会常驻计费。核对 Terraform 变量默认值，不用就设 `0`。
- **FC 函数规格跟着默认值走**：默认 `fc_cpu = 2`、`fc_memory = 4096` 这类高配会放大常驻账单；按实际负载降到够用即可。
- **Agent Sandbox 服务沙箱不能当常驻服务入口**：每次部署都会新建，旧实例不清理就叠费用；服务入口迁到 FC 按量函数，运行时沙箱按 Agent 创建与释放。
- **止血三步不等于按需**：降配、缩短 TTL、清理旧实例只能减缓；真正零空闲要换成按量函数 + 无状态服务 + 运行时按需。
- **镜像部署的两个坑**：关闭 provenance/sbom（FC 拒收 unknown/unknown 平台）；同一 tag 不重拉，用不可变 tag。

## 验证

```bash
curl -sI https://<域名>/          # 200 + 无 handshake failure
curl -s <域名>/ | grep "<title>"   # 内容正确
nslookup <域名>                    # DNS 解析（kunlunaq.com = 阿里云 CDN）
aliyun oss ls oss:// | grep -i <app>   # 桶存在
aliyun fc ListFunctions | grep <app>   # 函数在线
```

FC 函数的 HTTP URL 从 `aliyun fc ListTriggers --functionName <fn>` 的 `httpTrigger.urlInternet` 取（`triggerUrl` 字段不存在）。

## 排查顺序

同一处故障的排查先后，按代价从小到大：

1. terraform 报 `undeclared resource` → 补文件（platform.tf 常漏）
2. 上传报 `NoSuchBucket` → 补桶资源 + `-target`
3. 访问 `NXDOMAIN` → 查 DNS `rr`
4. `handshake failure` → 证书没绑；`404` → 源站错桶；`403` 根路径 → 没配根改写
5. 部署 success 但线上没更新 → 查入口文件 Cache-Control、刷 CDN

**排障先查已上线仓库的 IaC**——grep 成熟仓库的 `manifests/terraform/` 与 deploy workflow（私有回源的 `l2_oss_key private_oss_auth=on` 就是这么一轮找到的），不要从零猜、不要先问用户。
