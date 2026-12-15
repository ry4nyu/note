# Winc 使用指导（Windows）

Winc 在这套环境里负责三件事：**看代码、管工作区、开终端**。写代码和跑任务交给终端里的 Pi / Claude Code / Codex，所以配置目标是"按需加载、终端优先、少开模块"——Winc 启动快、大文件不卡，正好当这个轻量外壳。

- 官网：<https://winc.si/zh-cn/>
- 下载：<https://winc.si/zh-cn/downloads/>
- 源码：<https://github.com/DEEIX-AI/Winc>
- 操作手册：<https://winc.si/zh-cn/manual/>

本文以 **Winc 0.3.601**（Windows 安装版）为准。

## 1. 定位：默认关掉 LSP、插件和 SSH

Winc 自带语法高亮和轻量的跳转定义/查找用法，不依赖语言服务器也能用；再挂 LSP、插件、SSH 远程只会：

- 启动额外辅助进程（`winc-pty` / `winc-watch` / 语言服务器），大仓库里占内存
- 和终端里的 agent 抢同一个工程：一边改文件，一边重索引、弹诊断
- 触发项目配置里的外部命令，增加确认弹窗和信任风险

所以推荐：**LSP 默认关、插件默认关、SSH 远程按需开**。Winc 的 AI 只保留"生成提交信息"（可选，不配也能用），聊天和改代码都在终端里。

## 2. 装完先做的三件事

1. 开始页或设置页（`Ctrl+Alt+S`）里选好界面语言、主题和模块；设置页左侧分类对应下面的配置节。
2. 用编辑器打开配置（`%APPDATA%\winc\config.json`），把第 3 节里需要的项合并进去。改之前先备份一份；**保存后立即生效，不用重启**。
3. 打开命令面板（`Ctrl+Shift+A`）熟悉命令；键位在「设置 → 快捷键」里查看和改动，默认方案是 IntelliJ IDEA，也能切到 VS Code / Eclipse。

配置文件位置（Windows）：

```text
%APPDATA%\winc\config.json        # 用户配置
<项目目录>\.winc\config.json      # 项目配置，可随仓库提交
<项目目录>\.winc\run.json         # 项目运行配置，可随仓库提交
```

便携 ZIP 版把配置和状态放在 `winc.exe` 旁边的 `data` 目录里。项目配置只接受 `format`、`files`、`plugins.active`、`lsp.servers` 和 `lsp.select` 这几节，其余键会被忽略并报配置问题。

## 3. config.json：精简配置

Winc 的 `config.json` 按 **JSONC** 读取，可以用 `//`、`/* */` 注释和末尾逗号，只写需要改的项。下面是一份和"轻量化 + 终端优先"有关的精简配置（其余保持默认）：

```jsonc
{
  "language": "zh-CN",
  "theme": "light",

  "editor": {
    "size": 15,
    "closeWhenEmpty": false,
    "openFolderInNewWindow": true,
    "restoreFolder": true,
    "autoSave": false,
    "hotExit": false
  },
  "ui": {
    "size": 15
  },

  "terminal": {
    "enabled": true,
    "size": 15,
    "position": "right",
    "confirmClose": false,
    "shellIntegration": true,
    "applicationPriority": true
  },

  "git": {
    "enabled": true,
    "trustAllRepositories": true,
    "inlineBlame": false
  },

  "lsp": {
    "enabled": false,
    "autoStart": false
  },
  "plugins": {
    "enabled": false
  },

  "format": {
    "commands": {
      "go": false,
      "rust": false
    }
  },

  "keyboard": {
    "keymap": "idea",
    "shortcuts": {
      "copyRelativePath": ["f3"],
      "revealInFinder": ["f1"]
    }
  },

  "update": {
    "autoCheck": true
  }
}
```

几个关键项：

| 配置 | 作用 |
|---|---|
| `language` / `theme` | 界面中文、浅色主题；`theme` 也可用 `auto` 跟随系统 |
| `editor.autoSave` / `editor.hotExit` | 关掉自动保存和热退出：agent 改完文件后由你显式保存，不用恢复一堆未保存缓冲区 |
| `editor.restoreFolder` | 启动时恢复上次的目录和标签页 |
| `editor.openFolderInNewWindow` | 打开外部目录时开新窗口，不顶掉当前窗口 |
| `terminal.enabled` / `terminal.position` | 开启终端并停靠右侧，和终端里的 CLI 并排看代码 |
| `terminal.shellIntegration` | 按命令分块显示输出、命令间跳转、折叠输出、自动加载项目 Python 环境 |
| `terminal.applicationPriority` | **关键**：焦点在终端时把快捷键优先交给终端程序（详见第 4 节） |
| `terminal.confirmClose` | 关闭仍在运行的终端不弹确认框；如果怕误关 agent 命令，可改成 `true` |
| `git.enabled` / `git.inlineBlame` | 开 Git 面板，关掉光标行的逐行追溯，界面更干净 |
| `git.trustAllRepositories` | 跳过"是否信任仓库"的确认；只对你自己可信的仓库打开 |
| `lsp.enabled` / `lsp.autoStart` | 关语言服务器和自动启动，靠内置高亮和轻量跳转 |
| `plugins.enabled` | 关插件模块；要跑官方插件的构建/测试/格式化时再单独打开并批准需要的程序 |
| `format.commands` | 按语言覆盖格式化命令；这里把 go / rust 关掉，只在需要时手动格式化（`Ctrl+Alt+L`） |
| `keyboard.shortcuts` | 自定义快捷键，整组替换命令的默认键；不需要就删掉这一节 |

> 不要一次把所有模块都关了：Git 和终端要留在「设置 → 模块」里开启；WSL 目录用命令面板的「打开 WSL 目录」打开，不需要 SSH 远程模块，要连远端 Linux 主机时再开 SSH 远程。

## 4. 让终端里的 CLI 能收到快捷键

**这是最容易漏的一步。** 焦点在终端里时，Winc 会先自己消化快捷键，结果 Pi / Claude Code / Codex 里 `Ctrl+A`、`Ctrl+E`、`Ctrl+K`、`Shift+Tab` 这些 TUI 常用键经常没反应。

修法：在配置里打开

```jsonc
"terminal": {
  "applicationPriority": true
}
```

含义是"终端应用优先"：快捷键优先交给终端里的程序，只有终端管理（如 `Alt+F12`、`Ctrl+Shift+T`）和复制/粘贴（`Ctrl+Shift+C` / `Ctrl+Shift+V`）仍由 Winc 处理。

验收（在 Winc 终端里跑 `pi` 或 `claude` 试）：

- `Ctrl+A` / `Ctrl+E` 到行首 / 行尾
- `Ctrl+P` / `Ctrl+N` 翻历史或切模型
- `Shift+Tab` 切换思考等级 / 计划模式
- 复制截图后在终端里按 `Ctrl+Shift+V`：本机终端会保存图片并输入路径，SSH 远程终端会把图片上传到远端再输入远端路径

某个键还是没反应：打开「设置 → 快捷键」搜索命令或按键（命令面板里执行「快捷键」也行），看是谁抢了它，再在 `keyboard.shortcuts` 里改绑或加一组。注意 `Ctrl+K` 在编辑器里是 Git 提交、在终端里是清屏（终端清屏默认是 `Ctrl+Shift+K`），以当前焦点所在区域为准。

## 5. 日常用法

### 打开项目

Windows 安装包会把 `winc` 加入 `PATH`（WSL 里也能用同一个命令）：

```powershell
winc .                    # 打开当前目录
winc -a .                 # 把当前目录添加到已有窗口的工作区
winc file.rs:12:5         # 打开文件并跳到第 12 行第 5 列
winc --wait file          # 等标签页关闭后再退出，适合当 Git 编辑器
cargo build 2>&1 | winc - # 读取标准输入
winc -d old.txt new.txt   # 并排比较两个文件
```

- **WSL 项目**：在命令面板执行「打开 WSL 目录」选择发行版里的目录；也可以直接在 WSL 终端里运行 `winc .`。
- **找文件**：`Ctrl+Shift+N`（或连按两次 `Shift`）转到文件，`Ctrl+Shift+F` 在文件中查找，`Ctrl+G` 转到行，`Ctrl+F12` 跳到当前文件的符号，`Ctrl+E` 打开最近文件。
- **切标签**：`Ctrl+Tab` 按最近使用切换，`Ctrl+Alt+←` / `Ctrl+Alt+→` 在导航历史里后退/前进，`Ctrl+F4` 关闭标签页。

### 终端

- `Alt+F12` 聚焦或隐藏终端（配置里停靠在右侧）。
- `Ctrl+Shift+T` 新建终端，`Ctrl+Shift+'` 最大化面板，`Ctrl+Shift+]` / `Ctrl+Shift+[` 切换终端标签，`Ctrl+Shift+F` 在终端输出里查找，`Ctrl+↑` / `Ctrl+↓` 在命令之间移动。
- Shell 集成会自动识别命令块，失败的命令会标出退出码，`F2` / `Shift+F2` 在错误间跳转。
- 在终端里跑 agent：`pi` / `claude` / `codex`。标签页状态点通过 OSC 7501 显示运行中、已完成、需要批准/回答/登录、出错等状态，鼠标悬停能看到说明和进度，后台标签需要处理时会提醒。

### 运行配置

项目目录下的 `.winc/run.json` 保存常用命令（JSONC，根对象只有 `configurations`）：

```json
{
  "configurations": [
    {
      "name": "test",
      "command": "go",
      "args": ["test", "./..."],
      "cwd": "."
    },
    {
      "name": "dev",
      "command": "npm",
      "args": ["run", "dev"],
      "env": { "NODE_ENV": "development" }
    }
  ]
}
```

- `Shift+F10` 运行当前配置，`Ctrl+F2` 停止；`command` 交给 shell 执行，可以用别名、管道和 PATH。
- 没有 `run.json` 时，Winc 会根据 `package.json`、`Cargo.toml`、`go.mod`、`pyproject.toml` 等文件识别常用命令，不写入项目。
- 第一次运行配置或加载项目 Python 虚拟环境前会确认命令、目录和环境变量；只运行你信任的项目。

### Git

- `Alt+0` 显示当前文件的差异，`Alt+9` 显示日志/提交图。
- `Ctrl+K` 提交，`Ctrl+T` 拉取，`Ctrl+Shift+K` 推送，`Ctrl+Alt+Z` 回滚光标处的更改块。
- 未提交的更改、分块暂存、单行提交、冲突处理都在 Git 面板里完成；需要生成提交信息时再在「设置 → AI」配置模型。

### 预览

- `Shift+Alt+1` / `Shift+Alt+2` / `Shift+Alt+3` 在仅源代码、分栏、仅预览之间切换。
- Markdown 支持公式、Mermaid 图和标题目录；图片、SVG、PDF、Word、Excel 也能直接预览，适合在 Winc 里复查 `officecli` 生成或修改的文档。

## 6. 注意

- Winc 迭代很快，配置键以编辑器里打开 `config.json` 时的诊断为准：未知键、缺失值和类型错误会标出行列并给出最接近的键名。完整键表见官方手册附录 C/D。
- 手动编辑 `config.json` 保存后立即生效，**注释会保留**；通过「设置」页修改时，Winc 只改写变化的项，但如果原文件带注释会先备份为 `config.json.bak` 再写出无注释版本。想保留注释就直接改文件。
- `config.json` 不要写真实密钥、token 或代理凭据的提交副本。启用「生成提交信息」后 `ai.apiKey` 会保存在本机用户配置里；放到仓库里的示例一律用占位符。
- `git.trustAllRepositories: true` 会跳过对仓库凭据助手和钩子的信任询问，仅在确认仓库来源可信时使用。
- 当前 0.3.601 的终端标签状态点已支持 OSC 7501；pi 的标签图标映射和 OSC 9;4 进度环尚未支持，需要时关注上游版本更新。
- 提交 `.winc/config.json` 前确认只包含团队共享的 `format` / `files` / `plugins.active` / `lsp` 部分；个人字体、主题、快捷键留在用户配置里。
