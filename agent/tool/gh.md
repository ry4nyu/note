# GitHub CLI（gh）使用指南

`gh` 是 GitHub 官方的开源命令行工具，可以查看 Issue、评审 PR、查询 Actions 运行结果和调用 GitHub API。能执行终端命令的 Agent 可以直接调用 `gh`，并通过 `--json` 读取结果。[项目仓库](https://github.com/cli/cli) · [命令手册](https://cli.github.com/manual/) · [工具索引](./README.md)

## 在 Windows 上安装和登录

在 PowerShell 中安装 GitHub CLI。[Windows 安装说明](https://github.com/cli/cli/blob/trunk/docs/install_windows.md)

```powershell
winget install --id GitHub.cli --source winget
```

更新指令：

```powershell upgrade --id GitHub.cli --source winget
winget upgrade --id GitHub.cli --source winget
```

重新打开终端窗口，确认版本并在浏览器中完成登录。如果 Agent 运行在 WSL 或容器里，请在对应环境里安装 `gh` 并验证认证。[登录命令](https://cli.github.com/manual/gh_auth_login) · [其他平台安装方式](https://github.com/cli/cli#installation)

```powershell
gh --version
gh auth login --hostname github.com --web
gh auth status --hostname github.com
```

### 安装后提示找不到 `gh`

`winget` 写入的是机器级 PATH，已经打开的终端不会自动刷新，所以刚装完就执行 `gh --version` 可能报找不到命令。先确认确实装上了，再刷新当前会话的 PATH，或直接重开终端。

```powershell
winget list --id GitHub.cli
Get-ChildItem "C:\Program Files\GitHub CLI\gh.exe"

# 不重开终端时，从注册表重新读取 PATH
$env:PATH = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')
gh --version
```

如果 `gh auth status` 报令牌无效（`401 Bad credentials`），通常是环境里残留了失效的 `GITHUB_TOKEN` 或 `GH_TOKEN`，它们优先于本地登录凭据。先清除环境变量再重新登录。

```powershell
Remove-Item Env:\GITHUB_TOKEN, Env:\GH_TOKEN -ErrorAction SilentlyContinue
gh auth login --hostname github.com --web
```

先用一个已有权限的仓库验证读取。将 `OWNER/REPO` 换成实际的仓库所有者和仓库名。大多数仓库子命令在本地仓库中可以从 Git remote 推断目标，脚本中建议显式指定 `--repo`。

```powershell
gh repo view OWNER/REPO --json nameWithOwner,defaultBranchRef,url
```

## 在 WSL 中安装和登录

在 WSL 的 Ubuntu 或 Debian 终端中运行下面的 Bash 命令，添加 GitHub CLI 官方 APT 源并安装 `gh`。[Linux 安装说明](https://github.com/cli/cli/blob/trunk/docs/install_linux.md#debian)

```bash
sudo apt update && sudo apt install -y curl ca-certificates &&
  keyring=$(mktemp) &&
  curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg -o "$keyring" &&
  sudo install -d -m 0755 /etc/apt/keyrings &&
  sudo install -m 0644 "$keyring" /etc/apt/keyrings/githubcli-archive-keyring.gpg &&
  rm -f "$keyring" &&
  printf 'deb [arch=%s signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main\n' "$(dpkg --print-architecture)" |
    sudo tee /etc/apt/sources.list.d/github-cli.list >/dev/null &&
  sudo apt update && sudo apt install gh &&
  gh --version
```

后续更新时运行 `sudo apt update && sudo apt install --only-upgrade gh`。安装完成后，在同一个 WSL 环境中登录。如果 WSL 没有自动打开浏览器，可以按终端提示在 Windows 浏览器中打开验证页面并输入设备码。[登录命令](https://cli.github.com/manual/gh_auth_login)

```bash
gh auth login --hostname github.com --web
gh auth status --hostname github.com
```

## 查询 Issue、PR 和 Actions

以下示例可在任意目录运行。把 `123` 换成实际的 PR 编号，把 `123456789` 换成 `gh run list` 返回的 `databaseId`。

```powershell
# 列出最近 20 个开放 Issue
gh issue list --repo OWNER/REPO --state open --limit 20 --json number,title,url

# 读取 PR 信息、改动和检查状态
gh pr view 123 --repo OWNER/REPO --json title,body,baseRefName,headRefName,url
gh pr diff 123 --repo OWNER/REPO
gh pr checks 123 --repo OWNER/REPO

# 查询最近失败的工作流运行，再读取失败步骤的日志
gh run list --repo OWNER/REPO --status failure --limit 5 --json databaseId,displayTitle,url
gh run view 123456789 --repo OWNER/REPO --log-failed
```

Agent 可以用 `--json` 只取需要的字段，再用 `--jq` 过滤或重组输出。需要调用命令尚未覆盖的接口时，可以用 `gh api`。下面两条命令分别提取开放 PR 的链接，以及读取仓库的默认分支。[输出格式](https://cli.github.com/manual/gh_help_formatting) · [API 命令](https://cli.github.com/manual/gh_api)

```powershell
gh pr list --repo OWNER/REPO --state open --limit 10 --json url --jq '.[].url'
gh api repos/OWNER/REPO --jq '.default_branch'
```

## 创建草稿 PR

在本地仓库中准备好提交，将源分支推送到目标仓库，并把 PR 正文保存为 UTF-8 编码的 `./pr-body.md`。示例假定源分支和目标分支在同一个仓库，把 `feature-branch`、`main` 和标题换成实际值。成功后，`gh` 会输出 PR 链接。[创建 PR 命令](https://cli.github.com/manual/gh_pr_create)

```powershell
gh pr create --repo OWNER/REPO --base main --head feature-branch --draft --title "修复登录状态刷新" --body-file ./pr-body.md
```

## 让 Agent 使用 gh

### 安装官方 Skill

终端里能执行 `gh` 后，Agent 就可以用它处理 GitHub 任务。官方 Skill 提供命令选择和参数用法。下面以 Codex 为例，将 `--agent codex` 换为 `--agent claude-code` 或 `--agent pi` 可选择对应客户端。若当前版本没有 `gh skill`，先升级 GitHub CLI。[官方 Skill](https://github.com/cli/cli/tree/trunk/skills/gh) · [安装命令](https://cli.github.com/manual/gh_skill_install)

```powershell
gh skill install cli/cli gh --agent codex --scope user
```

用一个只读任务验证接入，例如「用 `gh` 查看 `OWNER/REPO` 的 PR #123，汇总文件改动、检查状态和 PR 链接」。

### 在 CI 或无人值守环境中认证

用 CI 的密钥配置或运行环境的密钥管理器向 Agent 进程注入 `GH_TOKEN`。对于 GitHub.com，`GH_TOKEN` 优先于本地保存的登录凭据。给令牌配置任务所需的仓库和权限，纯查询任务可使用只读权限。将 `GH_PROMPT_DISABLED` 设为 `1` 可以关闭终端交互提示，避免脚本等待输入。[环境变量](https://cli.github.com/manual/gh_help_environment)

```powershell
$env:GH_PROMPT_DISABLED = '1'
gh repo view OWNER/REPO --json nameWithOwner,url
```

### 使用 MCP 的场景

如果客户端通过 MCP 调用外部工具，可以使用 GitHub 官方 MCP Server。它支持按工具集开放仓库、Issue 和 PR 等操作，也支持仅暴露读取工具。[GitHub MCP Server](https://github.com/github/github-mcp-server)
