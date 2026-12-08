# 应用部署（CI + IaC + 阿里云）

> 2026-08 至 2026-09 五次建站实证：qthealth（health.example.com site+studio 双站，6 轮 CI）、
> qtcloud-agent（agent.cloud.example.com 双站，4 轮）、qtfiction（fiction.example.com，仓库根 Vite，
> 4 轮）、qtgame-tycoon（tycoon.game.quanttide.com，4 类坑）、qtdata（studio 门禁进 CI）。

## 标准链路

```
<app>/* tag → Actions：
  terraform init（OSS 远程状态）+ apply（首次建基础设施）
  → build（flutter/npm）→ ossutil cp 上传 OSS 静态桶
  → CDN 刷新 → acme.sh 证书绑定（HTTPS）
```

## GitHub Actions 流水线

### 四端验证（ci-verify.yml）

push/PR 触发，验证全端构建与测试：

| 端 | 工具 | 验证命令 |
|----|------|---------|
| cli (Rust) | dtolnay/rust-toolchain | cargo build + cargo test |
| provider (Go) | actions/setup-go | go build + go vet + go test |
| studio (Flutter) | subosito/flutter-action | flutter pub get + analyze + test |
| site (React) | actions/setup-node | npm ci + npm run build |

### 部署流水线（deploy-*.yml）

tag 触发（`provider/*`、`studio/*`、`site/*`）——按 tag 前缀分前缀，避免组件 Release 互误触发：

```yaml
on:
  push:
    tags:
      - 'studio/**'  # 或 provider/** / site/**
```

关键 steps：

1. **Setup terraform**：`uses: hashicorp/setup-terraform@v3`（CI 默认无 terraform）
2. **Apply infrastructure**：`terraform init -backend-config=... && terraform apply -input=false -auto-approve -var ... -target ...`
3. **Setup ossutil**：`uses: manyuanrong/setup-ossutil@v3.0`（v1 版本从未发布）
4. **Build + Upload + CDN refresh**

### ossutil 语法（v3）

```bash
# 正确（v3 参数顺序：源在前，目标在后，选项在后）
ossutil cp src/site/dist/ oss://bucket/ -r -f --meta=Cache-Control:public,max-age=31536000

# 错误（v1 参数顺序）
ossutil cp -r -f src/site/dist/ oss://bucket/
```

## Terraform

### 必加标志：`-input=false`

```bash
terraform apply -input=false -auto-approve
```

`-auto-approve` 跳过确认但不跳过变量输入——缺必填变量时 terraform 交互等待，CI 永远挂起（qthealth 卡 20 分钟，日志不可见）。所有无默认值的 variable 必须显式传 `-var`：

```bash
-var image=placeholder   # FC 镜像等必填变量无默认值时必须传
```

### `-target` 绕过共享资源冲突

`EntityAlreadyExists.Policy/Role`（409）——CDN 私有回源 RAM 角色 `AliyunCDNAccessingPrivateOSSRole`/Policy 是**账号级共享资源**（qtcloud-secret 部署时已创建），新应用复制模板同名创建即冲突。站点部署只需 OSS/CDN/DNS，跳过 RAM 与 FC：

```bash
terraform apply -input=false -auto-approve \
  -var region=cn-hangzhou \
  -var image=placeholder \
  -target=alicloud_oss_bucket.studio \
  -target=alicloud_cdn_domain_new.studio \
  -target=alicloud_cdn_domain_config.studio_private_back \
  -target=alicloud_cdn_domain_config.studio_root_rewrite \
  -target=alicloud_cdn_domain_config.studio_https_force \
  -target=alicloud_alidns_record.studio
```

`-target` 会自动带上目标的依赖链。触发条件：CDN 域名配置不依赖 RAM 资源时可用；若 CDN config 引用了 RAM role/attachment，需先 import 共享资源到 state。

### `-target` 的 state 后果

- `-target` 创建的资源进入 state，其余不进
- 下次全量 apply 会尝试创建未进 state 的资源（RAM 等）
- 长期解法：共享 RAM 资源改为 data source 引用（对齐 qtcloud-secret 的 platform.tf 模式）

### 远程状态

```bash
terraform init -backend-config="bucket=<org>-terraform-state" \
  -backend-config="key=<app>/<scope>.tfstate" -backend-config="region=cn-hangzhou"
```

CI secrets `ALIYUN_ACCESS_KEY_ID/SECRET` → 环境变量 `ALICLOUD_ACCESS_KEY/SECRET`（terraform 不读 `~/.aliyun/config.json`）。

### CDN 域名与 DNS

cdn.tf 里 `alicloud_alidns_record`（阿里云 DNS，rr 如 `"health"`）——域名解析生效快。**DNS 的 `rr` 是独立值**，批量替换域名串时不会被覆盖（见下"复制模板适配"）。

## 排障链（按出现顺序）

qthealth 首次部署 health.example.com 的 6 轮 CI 修复，任何 qtcloud-* 应用首次部署都会遇到同类问题：

1. **`setup-ossutil@v1` 不存在** → 改 `manyuanrong/setup-ossutil@v3.0`（v1 版本从未发布）
2. **CI 无 terraform** → `terraform: command not found`（exit 127）→ 加 `hashicorp/setup-terraform@v3` 步骤
3. **terraform apply 卡死 20 分钟** → `image` 变量无默认值，`-auto-approve` 遇未传变量交互等待输入 → 修：`-input=false` + `-var image=placeholder`
4. **RAM 409 EntityAlreadyExists** → `AliyunCDNAccessingPrivateOSSRole`/Policy 被 qtcloud-secret 创建过（账号级共享）→ 修：`-target=` 只建本项目资源（OSS 桶 + CDN 域名 + configs + DNS），跳过 platform.tf/fc.tf
5. **HTTPS handshake failure** → CDN 域名默认 HTTP only，无证书 → 修：acme.sh 签发 + `SetCdnDomainSSLCertificate` 绑定
6. **全站 404** → CDN 源站指向空桶 `<app>-studio`（terraform 建的）而上传目标是 `<app>-site` → 修：`aliyun cdn ModifyCdnDomain --Sources '[...<app>-site...]'` 直改源站（CLI 直改比重跑 terraform 快）+ 同步修 cdn.tf 保持 IaC 一致

排查 404：`aliyun oss ls oss://<桶>/`（输出可能被 head 截断，先数 Object Number）对比 cdn.tf `sources.content`。

## 复制模板适配的隐藏坑

首次部署从已部署仓库（qthealth 等）复制 terraform/workflows 适配，除上面已知项外还有 4 个隐藏坑（qtcloud-agent 2026-08-21 双站 4 轮排障）：

1. **漏复制 platform.tf（data source）** → `Error: Reference to undeclared resource`（oss.tf 引用 `data.terraform_remote_state.platform` 取 resource_group_id）。platform.tf 必须复制（内容是共享 data source，无副作用）。同时**清理 outputs.tf**：删了 fc.tf 就要删 outputs.tf 里 `alicloud_fcv3_function.this` 引用——outputs 只留实际存在的资源。
2. **site 桶资源缺失** → `NoSuchBucket`（studio-bucket.tf 只有 studio 桶，site 桶是历史遗留手动建的，新应用没有）。修：新建 `site-bucket.tf`（bucket=`<app>-site`，website 配置同 studio 桶）+ deploy-site.yml 的 `-target` 加 `alicloud_oss_bucket.site`。**每个上传桶都要有 terraform 资源并在 -target 列表里**，不靠历史存在。
3. **DNS rr 批量替换 bug（最阴）** → `sed 's/health.example.com/agent.cloud.example.com/g'` 只替换完整域名串，cdn.tf 里 `rr = "health"` / `rr = "studio.health"` 是独立值不被覆盖 → terraform 成功但 DNS 记录仍是旧子域 → `nslookup` NXDOMAIN、curl HTTP 000。修：手动改 rr 为 `"agent.cloud"` / `"studio.agent.cloud"` 后重打 tag（apply 幂等更新记录）。**批量替换后必须 `grep rr cdn.tf` 人工核对**（`grep -B1 -A4 alidns_record`）。
4. **单域名证书双发** → 两层/三层子域各需一张 acme.sh 单域名证书，两条 `--issue` 串行；CDN 域名建好后统一绑定。

排障顺序特征：terraform 报 undeclared → 补文件；上传报 NoSuchBucket → 补桶；访问 NXDOMAIN → 查 DNS rr。

## 私有回源与根路径

### 公共读被"阻止公共访问"拦截

2024 后新建 OSS 桶默认开启"阻止公共访问"——`set-acl public-read` 报 `Put public bucket acl is not allowed`，bucket-policy 报 `Put public bucket policy is not allowed`。**不折腾公共读**，标准方案是桶保持 `private`，CDN 开私有回源（qtgame-tycoon 实证：用户属 admin 组且有 `AliyunOSSFullAccess`，仍 403——是账号级防护不是 RAM 权限问题，CLI 无法关闭）：

```
aliyun cdn BatchSetCdnDomainConfig --DomainNames <域名> --Functions '[
  {"functionArgs":[{"argName":"private_oss_auth","argValue":"on"}],"functionName":"l2_oss_key"},
  {"functionArgs":[{"argName":"source_url","argValue":"^/$"},{"argName":"target_url","argValue":"/index.html"},{"argName":"flag","argValue":"break"}],"functionName":"back_to_origin_url_rewrite"},
  {"functionArgs":[{"argName":"enable","argValue":"on"}],"functionName":"https_force"}
]'
```

账号级角色 `AliyunCDNAccessingPrivateOSSRole` 已由 `modules/cdn-auth` 创建过一次，全账号站点共享，直接复用。CI 上传用 AccessKey 不受影响，公网访问全部经 CDN 鉴权回源。

### 根路径回源 403

`/index.html` 等对象路径回源正常（响应头 `x-oss-cdn-auth: success`），但根路径 `/` 返回 403 `You are forbidden to list buckets`——CDN 把 `/` 当作 OSS 列举请求回源，回源鉴权不覆盖该请求。修：`back_to_origin_url_rewrite` 把 `/` 及未知路径改写为 `/index.html`（`flag: break`，`source_url` 用负向断言正则排除真实产物）。配置后根路径与深链均 200。

排查方法：找一个同模式的线上域名（如 `strategy.quanttide.com`）做配置 diff，差异即答案。

### CDN 域名首次添加

`configuring` 状态持续 5-30 分钟——后台轮询 `DescribeCdnDomainDetail` 的 `DomainStatus=online` 再触发部署。CNAME 也在该接口的 `Cname` 字段。

## SPA 深链 404（XML NoSuchKey）

OSS 静态托管对未上传 key 返回 NoSuchKey XML（非 SPA 壳）——私有回源模式下 error_document 不兜底。修：workflow 动态列举全部路由生成**无扩展名 key**（`--meta "Content-Type:text/html"`）：

```yaml
for s in $(ls -d data/series/*/ | xargs -n1 basename); do
  ossutil cp dist/index.html oss://BUCKET/series/$s -f --meta "Content-Type:text/html" ...
  ossutil cp dist/index.html oss://BUCKET/read/$s -f --meta "Content-Type:text/html" ...
  for f in $(ls data/series/$s/*.md | xargs -n1 basename); do
    ossutil cp dist/index.html "oss://BUCKET/read/$s/${f%.md}" -f --meta "Content-Type:text/html" ...
  done
done
```

章节 file 名无 `.md`（series.ts 解析时去扩展名）——key 必须对应 React Router 的实际路径段。只传一级 key 时更深路径仍 404。路由集合须**动态列举**（如 `for s in $(ls -d data/series/*/)`），不要硬编码。

workflow 文件名坑：qtfiction workflow 写 `dist/favicon.svg` 但 public/ 里是 `vite.svg` → `Error: stat dist/favicon.svg`——改 `dist/vite.svg`（上传名可仍为 favicon.svg）。

## CDN 与缓存

- **源站必须与上传桶一致**：cdn.tf `sources.content` 与 deploy.yml `OSS_BUCKET` 必须相同，不一致 → CDN 回源空桶 → 404（qthealth 真实事故）
- **入口文件先传 no-cache**：`index.html` 及 Flutter Web 的 `manifest.json`、`flutter_bootstrap.js` 必须先传、带 `Cache-Control: no-cache`；其余资源整包长缓存（`--exclude` 排除入口文件）。整包先传会让入口页带长缓存落地，窗口期内被 CDN 边缘节点缓存 → 用户端白屏但本机 curl 全 200
- **发版后刷新 CDN**：`aliyun cdn RefreshObjectCaches --ObjectPath https://<域名>/ --ObjectType Directory`——`main.dart.js` 等长缓存资源名不带 hash，不刷新则改版不生效
- **Service Worker 缓存种子数据**：CDN 托管 Web 时，Service Worker 加载种子数据会形成缓存，而种子数据高频更新时 Service Worker 本身不变——种子更新不生效（Flutter 播种数据场景）
- **白屏排查顺序**：先刷 CDN 边缘缓存 → 仍白屏则浏览器控制台看第一条报错、逐个核对资源可达性（`main.dart.js`、`assets/FontManifest.json`、`canvaskit.wasm` 应全 200）→ 排除资源问题后再看渲染器首包（CanvasKit wasm 数 MB，弱网下白屏数秒是加载慢不是故障）

## 证书（acme.sh + 阿里云 CDN）

### 泛域名只匹配单层子域

```
*.example.com    → health.example.com ✅
                   health.cloud.example.com ❌
                   studio.health.example.com ❌
```

两层子域须 acme.sh 签发单域名证书（90 天续期 + reloadcmd 重绑）。

### 签发与绑定

acme.sh 已配阿里 DNS 凭证（`~/.acme.sh/account.conf` 有 `SAVED_Ali_Key/SAVED_Ali_Secret`，`dns_ali` 自动加 TXT 验证）：

```bash
~/.acme.sh/acme.sh --issue -d <域名> --dns dns_ali --server letsencrypt
# 产物在 ~/.acme.sh/<域名>_ecc/{fullchain.cer,<域名>.key}

aliyun cdn SetCdnDomainSSLCertificate --DomainName <域名> --SSLProtocol on --CertType upload \
  --SSLPub "$(cat ~/.acme.sh/<域名>_ecc/fullchain.cer)" \
  --SSLPri "$(cat ~/.acme.sh/<域名>_ecc/<域名>.key)"
```

绑定后等 30-60s 生效（qthealth 实测 45s，HTTP 200）。

### InvalidSSLPub 的三个变体

- **glob 匹配多个目录 → 拼接多张证书**：`~/.acme.sh/*.example.com_ecc/` 会匹配 agent.cloud/health.cloud 等全部 `*.example.com_ecc` 目录（`*` 是通配符）→ 拼接多张证书 → `InvalidSSLPub`。必须单引号字面化：`cat ~/.acme.sh/'*.example.com_ecc'/fullchain.cer`
- **`tr -d '\n'` 删换行**：PEM 必须保留换行，直接 `$(cat fullchain.cer)` 传参
- **glob 展开异常报 `InvalidCertificate.TooLong`**：证书目录名含字面星号，`cat` 无引号时 shell 展开错乱，PEM 内容空/错——报错信息误导（说 TooLong 实际是空），用引号保护即成功

### 续期自动重绑（reloadcmd）

qtgame-tycoon 新增 `~/.acme.sh/deploy-cdn-cert-tycoon.sh` 作为 `--reloadcmd`，续期成功后自动重新绑定——与既有的 `deploy-cdn-cert-health.sh`、`deploy-cdn-cert-data-studio.sh` 同款。

Let's Encrypt 拒绝通配符与显式同名域名同时下单，只保留通配符即可。

### 平台 SAN 清单不覆盖的子域

`quanttide-platform` 的 `ssl-cert.yml` SAN 清单不含 `*.game.quanttide.com`，直接复用会导致 HTTPS 无法建立——需单独签发。

## 门禁进 CI：一个文件两个作业

2026-09-24 qtdata studio 落地。家族里 studio 的 CI 是一个文件两个作业——分支/PR 只跑门禁，tag 才部署。先例：qtcloud-work 的 `release-studio.yml`；qtdata 沿用 `deploy-studio.yml`（家族注释里点名过 qtdata 用这个名字，**别改名**）。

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
    if: startsWith(github.ref, 'refs/tags/studio/')   # 用 if 把部署限在 tag 上
```

门禁三条按平台契约（Dart = `dart format` + `flutter analyze`），再加 `flutter test`：

```yaml
- run: dart format --set-exit-if-changed --output=none .
- run: flutter analyze
- run: flutter test
```

**三处与先例的差异，照抄时注意**：

- qtcloud-work 那份门禁只有 `analyze + test`，没有 `dart format`，而契约明写 dart format 是门禁的一半——qtdata 补齐了；要不要回头给 qtcloud-work 也补，属跨仓不一致，问用户别自行动手
- `paths` 过滤对 tag 推送**同样生效**，发布提交必须落在 `src/studio/**`（改版本号/CHANGELOG 正好在那里）；把 workflow 文件自身也列进 paths，改 CI 才会被自己触发验证
- **Flutter 版本要跟本地同版**：`flutter-version` 是硬编码的——先用某版把三条门禁在本机跑绿，再把 CI pin 升到那一版（qtdata 实测 3.44.9 三条全绿后才从 3.44.8 升上去）。升完核对本机 `which flutter` 指向同一版（曾有新旧两套 SDK 并存、`.bashrc` 指旧版的情况）

**别停在「本地三条绿」**：同一份 workflow 在 GitHub 上真跑一次、读到 run 号与逐步骤结果，才是最硬的证据（qtdata 那次两次 run 都 success，文档里直接记 run id 备查）。

### 验证 CI 真跑了（公开仓免 gh auth）

`gh` 的 token 会过期（报 `could not read Username`），但**公开仓的 Actions 走未认证 API 就读得到**——推完等 1-3 分钟再查：

```bash
# 最近几次运行
curl -s "https://api.github.com/repos/<owner>/<repo>/actions/runs?per_page=3" | python3 -c "
import json,sys
for r in json.load(sys.stdin)['workflow_runs']:
    print(r['name'], r['head_sha'][:7], r['event'], r['status'], r['conclusion'], r['html_url'])"

# 逐作业逐步骤（门禁过没过、部署是不是按设计 skip）
curl -s "https://api.github.com/repos/<owner>/<repo>/actions/runs/<run_id>/jobs" | python3 -c "
import json,sys
for j in json.load(sys.stdin)['jobs']:
    print(j['name'], j['status'], j['conclusion'])
    for s in j.get('steps', []): print('  -', s['name'], s['status'], s['conclusion'])"
```

判读：**部署作业 `skipped` 就是正确结果**（分支推送不该部署）；门禁各步全 `success` 才算过。轮询写法——`for i in $(seq 1 12); do ... sleep 20; done`，`status` 变 `completed` 即停。

`gh run list` 的状态会缓存误导（显示 queued 可能实际 in_progress，已 cancel 的仍显示 queued）——查真实状态用 `gh api "repos/<org>/<repo>/actions/runs/<id>" -q '.status + " " + (.conclusion // "")'`。

## 多站部署（同应用多域名）

一个应用部署多个 Web 站（官网 `health.example.com` + 客户端 `studio.health.example.com`）的模式：

1. **IaC 复制资源组**：cdn.tf 复制现有域名块生成新资源组——`alicloud_cdn_domain_new.<新名>`（新域名 + 对应源站桶）+ **独立**的 config 三件套（private_back/root_rewrite/https_force，`domain_name` 引用新资源）+ `alicloud_alidns_record.<新名>`（rr 为完整子域如 `studio.health`）；资源名注意与已有不冲突（`.studio` 被 site 用 → 新的用 `.studio_web`）
2. **workflow 补 IaC apply 步骤**：deploy-studio.yml 复制自 secret 时没有 terraform 步骤（假设 IaC 已落地）——新站需补 `hashicorp/setup-terraform@v3` + `terraform apply -input=false -auto-approve -target=<新资源组>`（state key 用 `<app>/studio.tfstate`）
3. **证书**：两层子域泛域名不匹配——acme.sh 单域名签发 → 绑定后 `curl https://<域>` 验证 200
4. **CI 触发**：每个站独立 tag 前缀（`site/*`、`studio/*`）——同 tag 重打需先删远端再重打
5. **CI 环境变量残留**：模板复制会带旧站 env（如 `PROVIDER_BASE_URL`/`AUTH_BASE_URL` 指向 qtcloud-secret 的 FC）——无鉴权应用可清理，不影响部署

## IaC 要点

- 复制模板（qtcloud-secret 是完整版：providers/oss/cdn/fc/platform/locals/variables/outputs/versions + tfvars.example，10 文件含 FC 函数部署）适配：替换 `<app>`、域名；**移除 JWT/密钥相关**（provider 无鉴权时删 variables + fc.tf 环境变量）；`terraform fmt -recursive` + 残留 grep 校验
- 复制后 grep 全部 `data.` 与资源引用，确认引用源都在
- CDN 域名修改用 aliyun CLI 直接改（比 terraform apply 快且安全）：

```bash
aliyun cdn ModifyCdnDomain --DomainName <域名> \
  --Sources '[{"type":"oss","content":"<桶>.oss-cn-hangzhou.aliyuncs.com","port":80,"priority":20}]'
```

## 常见报错速查

| 报错 | 原因 | 修复 |
|------|------|------|
| `setup-ossutil@v1` not found | 版本号错误 | 改 `@v3.0` |
| `terraform: command not found` | CI 无 terraform | 加 `hashicorp/setup-terraform@v3` |
| terraform 卡住不动 | 缺必填变量，交互等待 | 加 `-input=false` + `-var image=placeholder` |
| `Reference to undeclared resource` | 复制模板漏 platform.tf / outputs.tf 残留 fc 引用 | 补 platform.tf，重写 outputs.tf |
| `EntityAlreadyExists.Policy` | RAM 角色/策略已存在（账号级共享） | `-target` 跳过或改 data source 引用 |
| `NoSuchBucket` | 上传桶无 terraform 资源 / 不在 -target | 新建 bucket.tf + 补 -target |
| NXDOMAIN | DNS rr 独立值未随域名替换 | 手动改 cdn.tf 的 rr，重打 tag |
| `InvalidCertificate.TooLong` / `InvalidSSLPub` | 证书通配符展开 / PEM 换行 | shell cat 加引号保护；不删换行 |
| `SSL alert handshake failure` | HTTPS 证书未绑定 | acme.sh 签发 + 绑定 CDN |
| HTTP 404 / 内容不对 | CDN 源站指向空桶 | 核对 cdn.tf sources 与 deploy OSS_BUCKET |
| 根路径 403 `forbidden to list buckets` | CDN 把 `/` 当 OSS 列举回源 | 配 `back_to_origin_url_rewrite` |
| 桶 ACL `Put public bucket acl is not allowed` | 账号级"阻止公共访问" | 放弃公共读，走 `l2_oss_key` 私有回源 |

## 关键命令备忘

```bash
# workflow 运行
gh run list --workflow=deploy-site.yml
gh run view <run-id> --log-failed | grep -iE "Error|error"
gh run rerun <id> --failed          # runner 波动失败重试

# 桶与函数
aliyun oss ls oss://<bucket>/
aliyun fc ListFunctions | grep <app>
aliyun fc ListTriggers --functionName <fn>   # httpTrigger.urlInternet

# 证书与 CDN
DescribeCdnDomainDetail                 # DomainStatus=online 才触发部署；CNAME 在 Cname 字段
DescribeCdnDomainConfigs --FunctionNames <名>   # 逗号分隔字符串，传 JSON 数组报 InvalidFunctionName.ValueNotSupported

# 重打 tag 触发
git tag -d <tag> && git push origin :<tag> && git tag <tag> && git push origin <tag>
```

## 教训

- terraform apply 一律 `-input=false`（CI 环境）
- 阿里云 RAM 资源是账号级共享——新项目部署用 `-target` 隔离
- CDN 源站与上传桶必须一致
- 证书绑定后 `curl` 验证（handshake failure = 未绑，404 = 源站问题）
- `aliyun oss set-acl` 设桶级 ACL 需要 `-b` 选项，否则按对象路径解析报错
- `acme.sh` 的子命令写作 `--issue`，写成 `issue` 会被错误解析成密钥名
- CDN 域名的备案号 Description 字段无 CLI 单参数可设，只能在控制台填写
- **排障先查历史仓库 IaC**——grep 已上线仓库的 `manifests/terraform/`（qtcloud-agent cdn.tf 的 `l2_oss_key private_oss_auth=on` 私有回源方案就是这么一轮找到的），不要从零猜
