# LibreTV Cloudflare Workers 部署说明（GitHub 自动构建版）

本目录是可直接部署到 Cloudflare Workers 的 LibreTV 源码：

- 基于上游 `LibreSpark/LibreTV` **v2.24.4**
- 已合入上游 **PR #994** 的 4 个 Cloudflare Workers 修复提交（并解决了与 v2.24.4 的冲突）：
  - Workers 上所有服务端上游请求改用平台原生 `fetch`，修复 `上游请求失败: ERR_OPTION_NOT_IMPLEMENTED The options.ALPNProtocols option is not implemented`
  - 修复订阅拉取（含 `raw.githubusercontent.com`）、豆瓣推荐、直播清单、代理/播放清单
  - Workers 搜索按每批 2 个源分批请求，避免 `Too many subrequests by single Worker invocation`
  - 配额/TLS/配置类平台错误不再误判为源站故障、不再自动停用点播源
- 已配置 OpenNext Cloudflare 适配（`@opennextjs/cloudflare` + `wrangler`）：
  - `wrangler.jsonc`：`nodejs_compat`、`global_fetch_strictly_public`、`LIBRETV_WORKERS_PUBLIC_EGRESS=1`、`compatibility_date = 2026-12-01`（`WeakRef` 需要 ≥ 2025-05-05，否则运行时报 `WeakRef is not defined`）
  - `open-next.config.ts`、`public/_headers`、`.nvmrc`
  - 已实测打包体积约 **1.32 MiB gzip**（Workers 免费版上限 3 MiB）

> 原 `D:\libretv`（Windows 网页/桌面版）不受影响，本目录是独立的 CF 部署源码。

---

## 一、准备

另一台电脑需要：

1. 安装 Git：<https://git-scm.com/downloads>（Windows 安装时保持默认即可）
2. 一个 GitHub 账号
3. 一个 Cloudflare 账号（用于 Workers Builds 自动构建）
4. 能访问 GitHub 和 Cloudflare（国内网络若直连 GitHub 超时，请先开代理/VPN，或按下方“代理”说明操作）

不需要提前安装 Node.js 或 `node_modules`——Cloudflare 构建时会自动执行 `npm ci`。只有想在本机先验证/命令行部署时才需要 Node.js ≥ 20。

---

## 二、上传到 GitHub

本目录已经是一个初始化好的 Git 仓库，分支为 `main`，历史中包含所有修复和配置提交。`node_modules`、`.next`、`.open-next` 等均已忽略，不会进入仓库。

### 1. 在 GitHub 新建空仓库

浏览器打开 <https://github.com/new>：

- Repository name 随意，例如 `libretv-cf`
- 可见性 Public / Private 都可以
- **不要**勾选 “Add a README file”“Add .gitignore”“Choose a license”（保持空仓库）
- 点击 Create repository

### 2. 在本目录推送到 GitHub

在本目录（`LibreTV` 文件夹）打开 PowerShell / 终端：

```powershell
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

把 `<你的用户名>/<仓库名>` 换成你自己的。首次推送会弹出 GitHub 登录（或要求 Token），按提示完成即可。

> 如果目标仓库里已经有别的历史，且这个仓库只用来部署 LibreTV，可以强制覆盖：
> `git push -u origin main --force-with-lease`

#### 如果 GitHub 连不上（timeout / 443 超时）

- 方式 A：开代理后设置 Git 代理（端口按你的代理软件实际端口改）：
  ```powershell
  git config --global http.proxy http://127.0.0.1:7897
  git push -u origin main
  git config --global --unset http.proxy
  ```
- 方式 B：使用 GitHub Desktop / VS Code 登录 GitHub 后推送（网络同样需可用）。
- 方式 C：换一台能正常访问 GitHub 的电脑/网络完成推送。

> 本仓库共约 200 个文件，超过 GitHub 网页“上传文件”一次 100 个的上限，不建议用浏览器拖拽上传；请用 Git 或 GitHub Desktop。

---

## 三、在 Cloudflare 上部署（Workers Builds）

前提：Cloudflare 账号已能打开 <https://dash.cloudflare.com>。

### 情况 A：新建 Worker

1. Cloudflare Dashboard → **Workers & Pages** → **Create**（Create application）
2. 选择 **Workers** → **Import a repository** / **Connect to Git**（不同界面文案可能是 “Import a repository”）
3. 按提示授权 Cloudflare 访问 GitHub，选择刚才的仓库和分支 `main`
4. 构建设置：
   - **Build command**：`npx @opennextjs/cloudflare build`
   - **Deploy command**：`npx @opennextjs/cloudflare deploy`
   - **Root directory**：`/`（留空/仓库根目录）
5. 保存并部署，等待 1–2 分钟构建完成。

### 情况 B：更新你原来那个 Worker（沿用原地址/域名）

1. 先确认原来 Worker 的名字（Workers & Pages 列表里显示的名字）。
2. 把 `wrangler.jsonc` 里的 `"name": "libretv"` 改成那个名字，提交并推送：
   ```powershell
   notepad wrangler.jsonc   # 修改 "name": "你的Worker名"
   git add wrangler.jsonc
   git commit -m "chore: use existing worker name"
   git push
   ```
3. Dashboard 进入原 Worker → **Settings** → **Builds**（或 Build）→ 连接 GitHub 仓库；若原来已连接过 Git，推送后会自动构建。把 Build / Deploy command 确认成上面的两条即可。

### 配置访问密码（必须）

Worker 页面 → **Settings** → **Variables and Secrets** → **Add** → 类型选 **Secret**：

- 名称：`PASSWORD`
- 值：你访问 LibreTV 时要输入的密码

其余变量**不需要**手动添加，已在 `wrangler.jsonc` 里：

- `LIBRETV_WORKERS_PUBLIC_EGRESS = "1"`（普通变量）
- 兼容标记：`nodejs_compat`、`global_fetch_strictly_public`

注意：如果 Dashboard 里手动覆盖了同名明文变量、或把 `LIBRETV_WORKERS_PUBLIC_EGRESS` 删掉，会出现 `Cloudflare Workers 出网未配置` 报错。若遇到 Dashboard 管理的变量覆盖配置，请把 `LIBRETV_WORKERS_PUBLIC_EGRESS` 也设为 Secret（值 `1`）。

---

## 四、部署后检查

1. 打开 Worker 地址（`https://<worker名>.<你的子域>.workers.dev` 或你绑定的域名）
2. 输入 `PASSWORD` 登录
3. 设置 → 数据源订阅 → 订阅你的订阅链接；或直接在首页搜索
4. 正常情况下不会再出现 `ERR_OPTION_NOT_IMPLEMENTED ... ALPNProtocols`

首次访问或首次搜索可能稍慢（冷启动、上游探测）；搜索选中源时前端会自动按每批 2 个源分批调用，不需要额外配置。

---

## 五、常见问题

| 现象/报错 | 原因与处理 |
| --- | --- |
| `上游请求失败: ERR_OPTION_NOT_IMPLEMENTED The options.ALPNProtocols option is not implemented` | 部署的仍是旧代码。确认 CF 构建的是本仓库 `main` 分支、Build command 为 `npx @opennextjs/cloudflare build`，重新部署。 |
| `ReferenceError: WeakRef is not defined` | `compatibility_date` 太旧（< 2025-05-05）。保持 `wrangler.jsonc` 的 `"compatibility_date": "2026-12-01"`，不要被 Dashboard 旧配置覆盖。 |
| `Cloudflare Workers 出网未配置...` | 缺少 `LIBRETV_WORKERS_PUBLIC_EGRESS=1` 或 `global_fetch_strictly_public` 标记。保留 `wrangler.jsonc` 配置；必要时把该变量设为 Secret。 |
| `服务器未设置 PASSWORD 环境变量` | 没加 `PASSWORD` Secret，按上文添加后重新部署。 |
| 搜索返回 `413 此部署需要分批搜索` / `Too many subrequests...` | 前端会按每批 2 个源分批请求，正常不会触发；若出现请强制刷新页面清旧前端缓存。 |
| 个别源超时/失败 | 上游源站自身不可达或被限制，不代表部署坏了；换源或其他源可用即正常。 |
| 订阅地址 `raw.githubusercontent.com` 在某网络打不开 | Cloudflare 边缘可访问；若订阅仍失败看具体报错，不要用本机直连结果判断。 |
| 构建失败，提示 Node 版本 | 本仓库带 `.nvmrc`（22）；若仍失败，在 Workers Builds 的环境变量里加 `NODE_VERSION=22`。 |

---

## 六、备选：命令行直接部署（不想用 Workers Builds 时）

在已安装 Node.js ≥ 20 的电脑上，进入本目录：

```powershell
npm ci
```

登录 Cloudflare（三选一）：

```powershell
# 方式 1：设备码登录（无本地回调，链接可在手机打开）
npx wrangler login --device

# 方式 2：API Token（Dashboard → My Profile → API Tokens → Create Token → Edit Cloudflare Workers 模板）
$env:CLOUDFLARE_API_TOKEN = "你的Token"
$env:CLOUDFLARE_ACCOUNT_ID = "你的Account ID"
```

设置密码并部署：

```powershell
npx wrangler secret put PASSWORD     # 输入访问密码
npm run deploy                       # = opennextjs-cloudflare build && opennextjs-cloudflare deploy
```

`wrangler.jsonc` 默认 Worker 名为 `libretv`；更新已有 Worker 时同样先改成原 Worker 名。

本地预览（可选，Windows 也可用）：

```powershell
# 新建 .dev.vars（不要提交），内容：PASSWORD=test123
npx opennextjs-cloudflare build
npx wrangler dev --port 8787 --ip 127.0.0.1
```

预览环境出口网络跟你本机一致，无法访问的订阅源在本机预览里也会超时；以 Cloudflare 线上部署结果为准。
