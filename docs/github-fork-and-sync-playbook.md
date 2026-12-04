# GitHub Fork 与本地同步实战手册

> 记录时间：2026-12-04
> 适用范围：在企业内网/代理环境下，从官方仓库 Fork 到个人账号，并完成本地克隆、CI 与分支保护配置、开发分支创建的完整流程。

本文档基于 `NousResearch/hermes-agent` → `ivanyinusa/hermes-agent` 的实战过程整理，重点还原**网络排查**与**同步步骤**，供同类场景复用。

---

## 1. 背景与目标

| 项目 | 说明 |
|---|---|
| 官方仓库 | `NousResearch/hermes-agent` |
| 个人 Fork | `ivanyinusa/hermes-agent` |
| 本地工作目录 | `F:/工作/数仓架构/hermes-agent` |
| 账号 | `ivanyinusa`（Ivan Yin） |

目标：在受限网络下完成 Fork、本地落地、CI 启用、分支保护、开发分支创建，并建立可复用的同步工作流。

---

## 2. 环境约束：代理是核心变量

本机出网经本地代理 `127.0.0.1:12212`，环境变量中 `HTTP_PROXY` / `HTTPS_PROXY` 均指向它。实测该代理对不同 GitHub 端点的行为如下：

| 端点 | 代理行为 | 直连（NO_PROXY）行为 |
|---|---|---|
| `api.github.com` GET | 放行 | 正常 |
| `api.github.com` POST | **伪造 404**（请求体中写入操作未生效） | **正常，HTTP 201** |
| `api.github.com` PUT | 返回 502（但操作实际生效） | 正常 |
| `github.com` Git 协议 | TLS 连接重置 / `invalid index-pack output` / HTTP 413 | **正常** |
| `codeload.github.com` tar 包 | 可用但极慢（约 1 MB/min） | — |

**关键结论**：对 GitHub 域名设置 `NO_PROXY` 绕过代理是最优解：

```bash
export NO_PROXY="github.com,api.github.com"
export no_proxy="github.com,api.github.com"
```

此后 API 创建 ref 立即返回 201，`git fetch` 也在 31 秒内完成。

---

## 3. Fork 创建

### 3.1 为什么没用 GitHub Desktop

原计划下载 GitHub Desktop GUI 完成 Fork，但实测安装包 289 MB，经代理下载约 1 MB/min，预计需 4–5 小时；且本机无任何标准凭据存储（Windows 凭据管理器 0 条目、无 Git Credential Manager、无 SSH 密钥、浏览器 Cookie 无 github.com）。**结论：放弃 GUI，改走网页端点一次点击 + API**。

### 3.2 网页端 Fork

在已登录的浏览器打开 `https://github.com/NousResearch/hermes-agent`，点击 **Fork**，确认 Owner 为 `ivanyinusa`，点击 **Create fork**。

验证：

```bash
curl -sS https://api.github.com/repos/ivanyinusa/hermes-agent | grep '"fork"'
# "fork": true
```

---

## 4. 本地克隆

仓库含完整历史约 1.59 GB，采用浅克隆降低体积：

```bash
git -c http.sslBackend=openssl clone --depth 1 \
  https://gh-proxy.com/https://github.com/NousResearch/hermes-agent.git .
```

> 直连 `github.com` 在代理下报 `schannel: server closed abruptly`，切换 OpenSSL 后端仍失败，最终通过镜像 `gh-proxy.com` 完成。落地约 468 MB / 29,306 个文件。

---

## 5. Remote 结构设计

合理的四通道结构，区分「官方 upstream」与「个人 origin」，并各配一条绕过代理的镜像通道：

| Remote | URL | 用途 |
|---|---|---|
| `origin` | `https://github.com/ivanyinusa/hermes-agent.git` | 个人 Fork（语义正确） |
| `upstream` | `https://github.com/NousResearch/hermes-agent.git` | 官方上游 |
| `mirror` | `https://gh-proxy.com/https://github.com/ivanyinusa/hermes-agent.git` | 代理环境下访问 Fork |
| `upstream-mirror` | `https://gh-proxy.com/https://github.com/NousResearch/hermes-agent.git` | 代理环境下访问上游 |

但当确认 `NO_PROXY` 直连可用后，优先使用直连，mirror 仅作备用。

---

## 6. CI 与分支保护

### 6.1 CI 检查无需新增

上游 CI 体系已随 Fork 完整复制（34 个 workflow，全部 active）。`ci.yaml` 中设计了聚合 gate：

- Job：`all-checks-pass`
- Check 名称：`All required checks pass (v2)`
- 依赖 14 个子 job（tests / lint / js-tests / rust-tests / e2e 等）

分支保护只需 require 这一个 check，即可覆盖全部子检查。

### 6.2 分支保护配置（API）

```bash
curl -X PUT \
  -H "Authorization: Bearer $GH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "required_status_checks": {
      "strict": true,
      "contexts": ["All required checks pass (v2)"]
    },
    "enforce_admins": true,
    "required_pull_request_reviews": {
      "dismiss_stale_reviews": true,
      "required_approving_review_count": 0
    },
    "restrictions": null,
    "allow_force_pushes": false,
    "allow_deletions": false,
    "required_conversation_resolution": true
  }' \
  https://api.github.com/repos/ivanyinusa/hermes-agent/branches/main/protection
```

配置要点：

- `strict: true`：合并前分支须与 main 同步。
- `required_approving_review_count: 0`：单人 Fork 若设 1，无法自己批准自己的 PR，会死锁。
- `allow_fork_syncing: false`：GitHub 对已 Fork 仓库的强制行为，非配置失误。

### 6.3 授权方式

使用短期 Classic PAT（scope 仅 `repo`，有效期 90 天）。配置完成后立即删除 token。

---

## 7. 开发分支创建

### 7.1 为什么 push 新分支失败

浅克隆本地只有 depth 1 的对象，push 新分支时需打包大量对象：

- 直连：`pack-objects died of signal 15` / `send-pack: unexpected disconnect`
- 镜像：HTTP 413（请求体超出代理限制）

### 7.2 最优解：API 创建 ref

远端已有目标 commit 的全部对象，创建新分支本质只是创建一个 ref 指针，零对象传输：

```bash
NO_PROXY="api.github.com" no_proxy="api.github.com" \
curl -X POST \
  -H "Authorization: Bearer $GH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ref":"refs/heads/develop","sha":"<COMMIT_SHA>"}' \
  https://api.github.com/repos/ivanyinusa/hermes-agent/git/refs
# HTTP 201
```

本地同步：

```bash
NO_PROXY="github.com,api.github.com" no_proxy="github.com,api.github.com" \
git fetch --depth 1 <REMOTE_URL> develop

git reset --hard FETCH_HEAD
git update-ref refs/remotes/origin/develop <COMMIT_SHA>
git config branch.develop.remote origin
git config branch.develop.merge refs/heads/develop
```

---

## 8. 同步工作流（日常使用）

```bash
# 拉取上游更新
NO_PROXY="github.com,api.github.com" no_proxy="github.com,api.github.com" \
git fetch upstream-mirror main

# 合并到 develop
git checkout develop
git merge upstream/main

# 推送到个人 Fork（对象增量通常很小，直连可用）
NO_PROXY="github.com,api.github.com" no_proxy="github.com,api.github.com" \
git push origin develop
```

提 PR 到 `ivanyinusa/hermes-agent` 的 `main` 时，CI 会自动运行 `all-checks-pass`，通过后即可合并。

---

## 9. 排查经验清单

| 现象 | 根因 | 解法 |
|---|---|---|
| `schannel: server closed abruptly` | 代理干扰 TLS | `NO_PROXY` 绕过代理，`http.sslBackend=openssl` |
| API POST 返回伪造 404 | 代理拦截写请求 | `NO_PROXY="api.github.com"` 直连 |
| API PUT 返回 502 | 代理层干扰 | 实际已生效，可复查状态确认 |
| `pack-objects died of signal 15` | push 对象包过大 + 超时 | 用 API 创建 ref 代替 push |
| HTTP 413（镜像 push） | 代理请求体限制 | 同上 |
| `invalid index-pack output` | 1 GB 损坏临时包 | 删除 `.git/objects/pack/tmp_pack_*` |
| 匿名查 workflow 返回 0 | 未认证 API 限制 | 带 token 查询，实际 34 个 active |
| Windows `/tmp` 路径异常 | Git Bash 路径映射 | 用 stdin 管道或工作区路径 |
| `xargs` 失败 | 环境变量过大 | 避免 xargs，直接处理 |
| Fork 后 CI job 永久 `queued`，`runner_name` 为空 | workflow 使用 Blacksmith 专用 runner，Fork 无该服务 | 批量替换为 GitHub-hosted runner（见第 10 节） |
| push workflow 文件被拒：`refusing to allow a PAT ... without workflow scope` | PAT 仅有 `repo` scope，GitHub 禁止无 `workflow` 权限的 token 修改 workflow | 重新生成带 `repo,workflow` scope 的 PAT |

---

## 10. Fork 仓库的 CI Runner 适配

上游仓库使用 Blacksmith 专用 runner（`blacksmith-*vcpu-*`）及专用 action（`useblacksmith/*`）。Fork 仓库无法接入 Blacksmith，导致所有 CI job 永久停留在 `queued`，`runner_name` 为空，PR 的必填检查永远不会完成。

### 替换映射

| 上游（Blacksmith） | Fork（GitHub-hosted） |
|---|---|
| `blacksmith-*vcpu-ubuntu-2404` | `ubuntu-24.04` |
| `blacksmith-*vcpu-ubuntu-2404-arm` | `ubuntu-24.04-arm` |
| `blacksmith-*vcpu-windows-2025` | `windows-2025` |
| `blacksmith-*vcpu-windows-*-arm` / `windows-latest-*-core-arm` | `windows-11-arm` |
| `blacksmith-*vcpu-macos-15` | `macos-15` |
| `blacksmith-*vcpu-macos-latest` | `macos-latest` |
| `useblacksmith/checkout@<sha>` | `actions/checkout@v4` |
| `useblacksmith/build-push-action@<sha>` | `docker/build-push-action@v6` |
| `useblacksmith/setup-docker-builder@<sha>` | `docker/setup-buildx-action@v3` |

本次共替换 47 个 workflow 文件、249 处引用。替换脚本保留在 `.workbuddy/replace-blacksmith.py`（dry-run 默认，加 `--apply` 写入）。

注意事项：
- 注释中的 `useblacksmith/setup-docker-builder` 等文字无需替换，不参与执行。
- `ubuntu-24.04-arm`、`windows-11-arm` 对公开仓库免费可用。
- 替换后必须重新生成带 `workflow` scope 的 PAT 才能推送（见第 11 节）。

---

## 11. 安全提醒

- PAT 仅在配置期间使用，完成后立即到 `https://github.com/settings/tokens` 删除。
- 工作区文件中不应出现任何 token 明文，配置后需验证。
- 分支保护启用 `enforce_admins`，避免误操作绕过检查。
- **PAT scope 矩阵**：
  - 仅 `repo`：可推送普通代码，**不能**修改 `.github/workflows/`（推送被拒）。
  - `repo,workflow`：可推送全部内容，包括 workflow 变更。本次因替换 runner 需二次生成 token。
  - 生成链接：`https://github.com/settings/tokens/new?scopes=repo,workflow&description=hermes-agent-workflow&expires=90`
  - 长期复用：通过 `git credential approve` 写入 Git Credential Manager（Windows 凭据管理器加密存储），更新时重复执行即可覆盖旧凭据。
