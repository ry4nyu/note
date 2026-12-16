# GitLab CLI（glab）使用指南

`glab` 是 GitLab 官方的开源命令行工具，支持 GitLab.com 和自建 GitLab。可以用它查询 Issue、查看合并请求（Merge Request，简称 MR）、排查 CI/CD 流水线，以及调用 GitLab API。如果用过 `gh`，常用的 `gh pr` 对应 `glab mr`，查询工作流的 `gh run` 对应查询流水线的 `glab ci`。[官方文档](https://docs.gitlab.com/cli/) · [GitHub CLI 指南](./gh.md) · [工具索引](./README.md)

## 在 Windows 上安装和登录

在 PowerShell 中用 WinGet 安装或更新 `glab`。如果安装后找不到命令，重新打开终端再检查版本。Agent 如果运行在 WSL 或容器里，需要在对应环境中安装并登录。[Windows 安装说明](https://gitlab.com/gitlab-org/cli/-/blob/main/docs/installation_options.md)

```powershell
winget install --id GLab.GLab --exact --source winget
glab version

# 更新已有安装
winget upgrade --id GLab.GLab --exact --source winget
```

GitLab.com 可以通过浏览器登录。使用公司自建 GitLab 时，将 `gitlab.example.com` 换成公司的 GitLab 域名，然后按提示选择实例提供的认证方式。[认证文档](https://docs.gitlab.com/cli/authentication/)

```powershell
# GitLab.com
glab auth login --hostname gitlab.com --web
glab auth status --hostname gitlab.com

# 自建 GitLab
glab auth login --hostname gitlab.example.com
glab auth status --hostname gitlab.example.com
```

## 在 WSL 中安装和登录

如果 WSL 2 中已经配置了 Linux 版 Homebrew，可以在 WSL 终端用 GitLab 官方支持的方式安装。[GitLab CLI 安装说明](https://gitlab.com/gitlab-org/cli/#homebrew) · [Homebrew 的 WSL 安装说明](https://docs.brew.sh/Homebrew-on-Linux)

```bash
brew install glab
glab version

# 更新已有安装
brew upgrade glab
```

在提供 `glab` 包的 Ubuntu 或 Debian 版本上，也可以直接用 APT 安装。发行版的软件包可能较旧。如果后文的参数在 `glab <子命令> --help` 中找不到，可以通过 Homebrew 获取新版。

```bash
sudo apt update && sudo apt install glab
glab version

# 更新已有安装
sudo apt update && sudo apt install --only-upgrade glab
```

在同一个 WSL 环境中登录。GitLab.com 的登录提示如果提供 `Device` 选项，可以用设备码在 Windows 浏览器里完成授权。旧版 `glab` 可以按提示使用个人访问令牌。自建实例使用实际域名，按交互提示选择认证方式。[认证文档](https://docs.gitlab.com/cli/authentication/)

```bash
# GitLab.com
glab auth login --hostname gitlab.com
glab auth status --hostname gitlab.com

# 自建 GitLab
glab auth login --hostname gitlab.example.com
glab auth status --hostname gitlab.example.com
```

## 查询 Issue、MR 和流水线

在本地仓库里，`glab` 可以根据 Git remote 识别项目。脚本里可以用 `--repo`（简写 `-R`）显式指定项目。将下面的 URL 换成实际项目地址，保留完整域名可以明确指定 GitLab 实例。`123` 是项目内的 MR 编号，对应网页上显示的 `!123`。[Issue 查询](https://docs.gitlab.com/cli/issue/list/) · [MR 查询](https://docs.gitlab.com/cli/mr/view/) · [MR 改动](https://docs.gitlab.com/cli/mr/diff/)

```powershell
$repo = 'https://gitlab.example.com/group/project'

# 查询最近 20 个打开的 Issue
glab issue list --repo $repo --per-page 20 --output json

# 查看 MR 详情、差异和对应的流水线
glab mr view 123 --repo $repo --output json
glab mr diff 123 --repo $repo
glab ci get --repo $repo --merge-request 123 --output json
```

排查失败流水线时，先列出失败的流水线，再查询其中失败的作业。下面的 `456` 换成流水线 ID，`789` 换成作业 ID。[流水线列表](https://docs.gitlab.com/cli/ci/list/) · [流水线详情](https://docs.gitlab.com/cli/ci/get/) · [作业日志](https://docs.gitlab.com/cli/ci/trace/)

```powershell
glab ci list --repo $repo --status failed --per-page 5 --output json
glab ci get --repo $repo --pipeline-id 456 --status failed --with-job-details --output json
glab ci trace 789 --repo $repo
```

需要调用其他接口时，可以用 `glab api`。下面的命令通过项目路径查询默认分支，`%2F` 是路径中 `/` 的 URL 编码。如果项目位于子组下，每一级之间的 `/` 都要编码。[API 命令](https://docs.gitlab.com/cli/api/) · [项目 API](https://docs.gitlab.com/api/projects/#retrieve-a-project)

```powershell
glab api 'projects/group%2Fproject' --hostname gitlab.example.com --jq '.default_branch'
```

## 创建草稿 MR

将源分支推送到 GitLab，并把 MR 正文保存为 UTF-8 编码的 `mr-body.md`。示例假定源分支和目标分支在同一个项目里，执行前把项目地址、分支名和标题换成实际值。成功后，`glab` 会输出 MR 链接。[创建 MR 命令](https://docs.gitlab.com/cli/mr/create/)

```powershell
glab mr create --repo $repo --source-branch feature-branch --target-branch main `
  --draft --title '修复登录状态刷新' --description-file ./mr-body.md --yes
```

## 让 Agent 使用 glab

在 Agent 的终端中验证 `glab version` 和 `glab auth status --hostname gitlab.example.com`，再用一个只读任务试跑，例如「用 `glab` 查看 `group/project` 的 MR !123，汇总改动、流水线状态和 MR 链接」。脚本可以用 `--output json` 读取支持该选项的命令输出，再用 PowerShell 的 `ConvertFrom-Json` 提取字段。[MR 输出格式](https://docs.gitlab.com/cli/mr/view/)

在无人值守环境中，可以通过密钥管理器向进程注入 `GITLAB_TOKEN`，并将 `GITLAB_HOST` 设为目标实例域名。环境变量中的令牌优先于本地登录凭据。在 GitLab CI 作业里，也可以设置 `GLAB_ENABLE_CI_AUTOLOGIN=true`，让 `glab` 对支持的接口使用 `CI_JOB_TOKEN`。[环境变量](https://docs.gitlab.com/cli/configuration/) · [CI 作业认证](https://docs.gitlab.com/cli/authentication/#ci-job-token)
