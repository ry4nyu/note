# PowerShell 7：装好它，别让 agent 乱写命令

**一句话**：Windows 原生跑 agent，先把 PowerShell 7（`pwsh`）装上，再在 `AGENTS.md` 里写死"不许用 bash 和 cmd 语法"。Windows 自带的 5.1 语法老、默认编码坑多，是 agent 命令翻车的头号原因。

本篇接 [`windows.md`](./windows.md)：那篇讲三个 agent 在 Windows 上怎么配，这篇只讲 shell 本身。

## 1. 为什么必须是 7，不是系统自带的 5.1

Windows 自带的是 Windows PowerShell 5.1（`C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`），20 年没大动过。agent 生成的命令经常是"现代 PowerShell"，跑到 5.1 上就报解析错误：

| 写法 | 5.1 | 7 |
|---|---|---|
| `cmd1 && cmd2` / `cmd1 \|\| cmd2` | ❌ 语法错误 | ✅ 7.0+ |
| `$a ? $b : $c` 三元 | ❌ | ✅ 7.0+ |
| `$x ?? 'default'`、`$x ??= v` | ❌ | ✅ 7.0+ |
| `ForEach-Object -Parallel` | ❌ | ✅ 7.0+ |
| `Set-Content -Encoding utf8NoBOM` | ❌ | ✅ 7.2+ |
| `$IsWindows` / `$IsLinux` | ❌ | ✅ 6.0+ |
| `ConvertFrom-Json -AsHashtable`、`Test-Json` | ❌ | ✅ 6.0+ |
| `curl` / `wget` 别名 | ⚠️ 指向 `Invoke-WebRequest`，`curl -X POST` 直接报错 | ✅ 已移除，`curl` 就是真 curl.exe |
| 重定向 `>` 默认编码 | UTF-16LE（其他工具读成乱码） | UTF-8 无 BOM |
| `2>&1` 接原生命令 | stderr 变成 ErrorRecord，配 `$ErrorActionPreference='Stop'` 直接中断 | 正常 |

就冲编码和 `&&` 这两条，也值得装 7。装完两个版本**共存**：`pwsh` 是 7，`powershell` 还是 5.1，互不影响。

## 2. 安装

```powershell
winget install --id Microsoft.PowerShell --source winget -e
```

没有 winget 就用 MSI：到 <https://github.com/PowerShell/PowerShell/releases> 下 `PowerShell-7.x.x-win-x64.msi`（7.4 是 LTS，稳定优先选它；个人机追最新正式版）。

验证：

```powershell
pwsh -NoProfile -Command '$PSVersionTable.PSVersion'   # 期望 7.x
Get-Command pwsh                                       # 期望 C:\Program Files\PowerShell\7\pwsh.exe
```

装完重开终端刷 PATH。想让 Windows Terminal 默认就是 `pwsh`：`设置` → `启动` → 默认配置文件选 **PowerShell 7**（或直接 `wt -p "PowerShell 7"`）。

## 3. 让 agent 用 `pwsh`，而不是 bash

| Agent | 怎么切 | 
|---|---|
| Pi | `~/.pi/agent/settings.json` 里 `defaultTools` 去掉 `bash`、加 `powershell`：`["-bash", "+powershell"]`。细节见 [`windows.md`](./windows.md) 第 5 节 |
| Claude Code | settings 的 `env` 里 `"CLAUDE_CODE_USE_POWERSHELL_TOOL": "1"`。细节见 [`windows.md`](./windows.md) 第 3 节 |
| Codex | 按平台自动选 shell，没有开关；确认方式见下面的自检 |

**别两个 shell 都留着**。同时有 `bash` 和 `powershell` 工具时，模型会按"感觉"挑一个，于是同一个仓库里一半命令是 bash 一半是 PowerShell，路径、引号、通配符规则全对不上。

**自检**（让 agent 跑这三条，一眼看出它到底在哪）：

```text
$PSVersionTable.PSVersion    → 7.x 才是 pwsh；5.1 是系统老版本
Get-Process | Select -First 1 → 报错说明它在 bash 里
$env:PATH                     → 返回空说明它把 PowerShell 变量写成了 bash 的 $PATH
```

## 4. agent 最常写错的地方（bash → PowerShell）

PowerShell 不是 bash 的方言，是另一套语言：管道传**对象**不是文本，变量是 `$env:NAME` 不是 `$NAME`，转义是反引号不是反斜杠。agent 训练数据里 bash 占压倒多数，所以下面这些错误会反复出现。

### 4.1 命令名：Unix 命令根本不存在

| ❌ agent 常写 | ✅ 正确 |
|---|---|
| `cat file` / `head -n 20 f` / `tail -n 20 f` | `Get-Content f` / `Get-Content f -TotalCount 20` / `-Tail 20` |
| `grep -rn pat .` | `Select-String -Path .\*.cs -Pattern 'pat'`（递归用 `Get-ChildItem -Recurse -Include *.cs \| Select-String pat`） |
| `find . -name '*.cs'` | `Get-ChildItem -Recurse -Filter *.cs`。注意 `find` 会解析到 `C:\Windows\System32\find.exe`（在文件里搜字符串），`find . -name ...` 直接报 `FIND: Parameter format not correct` |
| `which dotnet` | `Get-Command dotnet` |
| `touch f` | `New-Item -ItemType File f`（文件已存则报错，加 `-Force`） |
| `mkdir -p d` | `New-Item -ItemType Directory -Force d` |
| `rm -rf d` | `Remove-Item -Recurse -Force d` |
| `cp -r a b` / `mv a b` | `Copy-Item -Recurse a b` / `Move-Item a b` |
| `sed -i 's/a/b/g' f` | `(Get-Content f) -replace 'a','b' \| Set-Content f` |
| `xargs cmd` / `wc -l` | 管道接 `ForEach-Object` / `(Get-Content f).Count` 或 `Measure-Object -Line` |
| `tee log` / `kill 1234` / `ps aux` | `Tee-Object log` / `Stop-Process -Id 1234` / `Get-Process` |
| `curl -X POST ...` / `wget -O f url` | `Invoke-RestMethod -Method Post ...` / `Invoke-WebRequest -OutFile f url`；真要用 curl 就写 `curl.exe` |
| `sudo ...` / `chmod +x f` | 提权终端或 `Start-Process pwsh -Verb RunAs`；执行策略替代 chmod |

还有一批 cmd 老名字在 PowerShell 里是**别名**，看着能跑、语义已经变了 —— 这类最危险：

| 别名 | 实际执行的是 |
|---|---|
| `where` | `Where-Object`，不是 `where.exe`；查可执行文件用 `Get-Command` 或 `where.exe` |
| `sc` | ⚠️ **只有 5.1 是** `Set-Content`；7 里这个别名已移除，`sc query` 就是真 `sc.exe`。写 `sc.exe` 两个版本都稳 |
| `cat` / `ls` / `dir` / `type` | `Get-Content` / `Get-ChildItem` / `Get-ChildItem` / `Get-Content`，输出是对象不是文本行 |

### 4.2 变量与引号

```powershell
# ❌ bash
export PATH=$PATH:/c/tools
echo $HOME
FOO=1 cmd

# ✅ PowerShell（进程级，关窗口就没了；永久要写 $PROFILE 或 [Environment]::SetEnvironmentVariable）
$env:PATH = "$env:PATH;C:\tools"
$env:USERPROFILE            # 或 $HOME
$env:FOO = '1'; cmd
```

- 双引号插值、单引号纯字面量；引号里的 `$` 要写成 `` `$ ``，转义符是反引号 `` ` `` 不是 `\`。
- 反斜杠在 PowerShell 里**只是路径分隔符**，不当转义；但写进 JSON 配置文件要写两个 `\\`。
- 路径含空格必须加引号并用调用符：`& "C:\Program Files\app.exe" args`。

### 4.3 控制流与重定向

```powershell
cmd1; cmd2                      # 顺序执行，不管成败
if ($?) { cmd2 }                # 上一条成功才继续
cmd 2>$null                     # ≈ 2>/dev/null（>/dev/null 直接语法错误）
$LASTEXITCODE                   # 原生命令的退出码；$? 只是布尔值，别当退出码用
```

- 换行续行用反引号 `` ` ``，不用 `\`。
- heredoc `<<EOF` 换成 here-string：`@' ... '@`（不插值）/ `@" ... "@`（插值），首行和收尾的 `@` 都必须顶格独占一行。
- 通配符：PowerShell 只给 cmdlet 参数展开 `*`，调用原生 exe 时原样传过去，别指望它像 bash 那样展开。

### 4.4 编码和执行策略（Windows 独有的两个雷）

- **中文乱码**：`.ps1` 或含中文的输入文件必须存 **UTF-8**；给 5.1 用时还要带 BOM，否则按系统 ANSI 码页读，轻则乱码重则解析失败。
- **「禁止运行脚本」**：`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`。给 agent 起 shell 时可以带 `-ExecutionPolicy Bypass`，但公司有强制策略就以策略为准。
- 想让原生命令非零退出码直接中断脚本（像 bash 的 `set -e`）：7.3+ 设 `$PSNativeCommandUseErrorActionPreference = $true` 加 `$ErrorActionPreference = 'Stop'`。

### 4.5 不要退回 Git Bash 绕坑

踩到不熟的语法时，agent 很爱写 `bash -c "..."` 或改用 Git Bash。Windows 上这条路坑更多：

- MSYS 会把 `/fix-issue`、`/c/Users/...` 当 Unix 路径自动改写成 `C:\...`，命令参数被吃掉。必须加 `MSYS_NO_PATHCONV=1`。
- `tool_input.file_path` 这类来自 Windows 侧的路径**永远是反斜杠绝对路径**，在 bash 里比较前先归一化。
- 换行符（CRLF）、`jq` 有没有装、`node_modules/.bin` 下的 `.cmd` shim 能不能 spawn，全都要单独试。

Windows 原生场景下，一律 `pwsh` + 上面的对照表，比"混用两个 shell"省事。

### 4.6 关掉 ANSI，让 agent 少读垃圾

pwsh 7 的格式化器即使 stdout 被 agent 用管道接走，也照样写 ANSI 颜色序列。实测 `Get-ChildItem` 列一个目录：**16 个转义序列、607 字节**，模型看到的是 `[32;1mName[0m[32;1m Length[0m` 这种碎片——白烧 token，还容易把列名读错。错误记录（`Line |` 那种插入符图）也带同样的彩色前缀。

一次性关掉（PowerShell 7.2+ 认 `NO_COLOR` 约定）：

```powershell
[Environment]::SetEnvironmentVariable('NO_COLOR','1','User')
```

同一条命令实测：ANSI 序列 **0 个**，体积 607 → 519 字节（−15%）。注意这是**用户级环境变量，改的是账号全局状态**，之后所有遵守该约定的 CLI 都没彩色了；已经在跑的 agent 进程要重启才继承。

回退：

```powershell
[Environment]::SetEnvironmentVariable('NO_COLOR', $null, 'User')
```

两个容易踩的点：

- `$PSStyle.OutputRendering = 'PlainText'` 效果一样，但那是会话内设置，agent 每条命令都得写一遍；`NO_COLOR` 一次到位。
- **它管不到列截断**。重定向时格式化宽度固定 120 列，超长值仍被 `…` 砍掉（`C:\Windows\System32\07409496-a423-4a3…` 就是这么来的）。要完整值，让 agent 加 `| Out-String -Width 200`，或改用 `-ExpandProperty`、`ConvertTo-Json -Compress`。这条值得写进 `AGENTS.md`，`NO_COLOR` 不用写——环境变量已经替你做了。

## 5. 抄这段到 `AGENTS.md`

把下面这段加到仓库的规则文件。已有一级标题时，将 `# Shell environment` 改为二级标题。

```markdown
# Shell environment

Use PowerShell 7 (`pwsh`) on Windows.

- Write commands in PowerShell syntax. Use `$env:NAME` for environment variables, here-strings for multiline text, and `2>$null` to discard stderr. Avoid Bash and cmd.exe wrappers.
- Use the repository as the working directory. If each tool call starts a new process, set the working directory for each call and keep temporary variables and functions in that call.
- Use `rg` for search and full cmdlet names for file operations, such as `Get-Content`, `Get-ChildItem`, and `Copy-Item`. Use `-LiteralPath` for exact paths where supported. Quote paths with spaces and use `&` to run an executable at a quoted path.
- Use `&&` when the next command depends on success. Use separate statements for independent commands. Check `$LASTEXITCODE` immediately after a native command when its exit code matters. Use `-ErrorAction Stop` on cmdlets whose failure should stop the script.
- Read complete values with `Select-Object -ExpandProperty <Property>` or `ConvertTo-Json -Compress` when table output is truncated. Save `.ps1` files as UTF-8.
```

按项目需要增删条目。涉及具体命令的 Bash → PowerShell 对照见本篇第 4 节。若已按第 4.6 节设置 `NO_COLOR`，规则文件里可以省掉这项设置。

## 6. 落地清单

1. `winget install --id Microsoft.PowerShell -e`，`pwsh -NoProfile -Command '$PSVersionTable.PSVersion'` 看到 7.x。
2. 关掉 agent 的 bash 工具（见第 3 节），只留一个 shell。
3. 把第 5 节那段贴进 `AGENTS.md`（Pi：`~/.pi/agent/AGENTS.md` 或仓库根；Claude Code：`CLAUDE.md`；Codex：`AGENTS.md`），再按第 4.6 节设好 `NO_COLOR=1` 并重启 agent。
4. 让 agent 跑一遍第 3 节的三条自检，确认它在 `pwsh` 里。
5. 第一个真实任务跑完，`git diff` 看它有没有偷偷改配置或写出一堆 `.bak`。
