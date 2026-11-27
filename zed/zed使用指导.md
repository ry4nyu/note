# Zed 使用指导（Windows）

Zed 在这套环境里只干三件事：**看代码、管工作区、开终端**。写代码和跑任务交给终端里的 Pi / Claude Code / Codex，所以配置目标是"把编辑器本身压到最轻"。

- 官网：<https://zed.dev/>
- 下载：<https://zed.dev/download>

## 1. 定位：为什么关掉 AI 和 LSP

Agent 已经能读全仓库、跑命令、改文件，编辑器再挂一套 AI 补全和 LSP 只是：

- 抢内存和 CPU（大仓库里 LSP 索引常常几 GB）
- 和终端里的 agent 抢同一个文件，改完互相弹诊断
- AI 面板里的模型又贵又不跟你的 agent 共用上下文

所以推荐：**关 AI、关遥测、关 LSP**，Zed 当一个"看得清、开得快、终端好按"的编辑器。

## 2. 装完先做的三件事

1. 根据 zed 第一次打开时指导，配置你喜欢的主题和keymap习惯
2. 开设置（`ctrl-,`）和键位（命令面板 `zed: open keymap`），下面两节的内容直接粘进去。
3. 命令面板跑一次 `zed: open default settings`，对照默认值，确认自己的配置没写错字段（未知字段 Zed 会画黄线）。

配置文件位置（Windows）：

```text
%APPDATA%\Zed\settings.json
%APPDATA%\Zed\keymap.json
```

改之前先备份一份；保存后立即生效，不用重启。

## 3. settings.json：精简配置

只列和"轻量化 + 终端优先"有关的项，其余保持默认。

```json
{
  "disable_ai": true,
  "enable_language_server": false,
  "telemetry": {
    "diagnostics": false,
    "metrics": false,
    "anthropic_retention": false
  },
  "edit_predictions": { "allow_data_collection": "no" },
  "suggest_extensions": false,
  "cli_default_open_behavior": "existing_window",

  "project_panel": { "dock": "left" },
  "git_panel": { "dock": "left", "tree_view": true },
  "terminal": { "dock": "right" },
  "git": { "inline_blame": { "enabled": false } },
  "diff_view_style": "split"
}
```

几个关键项：

| 配置 | 作用 |
|---|---|
| `disable_ai` | 关掉 Agent 面板和内置 AI；AI 活全交给终端里的 CLI |
| `enable_language_server` | 全局关 LSP，不再索引、不再弹诊断 |
| `telemetry.*` | 关遥测、关指标上报 |
| `edit_predictions.allow_data_collection` | 关编辑预测的数据收集 |
| `suggest_extensions` | 打开文件时不再推荐装扩展 |
| `cli_default_open_behavior` | `zed .` 复用已有窗口，不刷一堆新窗口 |

工具面板可以顺手关掉，界面更干净：`"debugger": {"button": false}`、`"outline_panel": {"button": false}`、`"collaboration_panel": {"button": false}`。

> 说明：关掉 LSP 后没有跳转定义、没有补全、没有行内诊断。要临时用某个语言的分析，把 `enable_language_server` 打开、用完再关，比给每个语言单独配服务器省事。

## 4. keymap.json：让终端里的 CLI 能收到快捷键

**这是最容易漏的一步。** Zed 会先自己消化按键，只有没被绑定的键才落进终端，结果 Pi / Claude Code / Codex 里 `ctrl-a`、`ctrl-k`、`shift-tab` 这些 TUI 常用键经常没反应。

修法：在 `Terminal` 上下文把键重绑成 `["terminal::SendKeystroke", "<同一个键>"]`，等于"再发给终端一次"。完整清单见同目录的 [`keymap.json`](./keymap.json)，直接把它 `bindings` 里那一节追加到 `%APPDATA%\Zed\keymap.json` 的数组里。

原理一句话：`Terminal` 上下文优先级高于全局绑定，所以这里能把自己抢回来的键（`ctrl-t` = 项目符号、`alt-f` = 命令面板等）还给终端；**故意不接管** `ctrl-v`、`ctrl-shift-v`、`ctrl-shift-c`、`ctrl-shift-f`，文本复制粘贴和终端内搜索仍走 Zed 自己的。

验收（在 Zed 终端里跑 `pi` 或 `cat` 试）：

- `ctrl-a` / `ctrl-e` 到行首 / 行尾
- `ctrl-p` / `ctrl-n` 翻历史或切模型
- `shift-tab` 切思考等级 / 计划模式
- `alt-v` 粘贴图片（Windows 上首选）

某个键还是没反应，用命令面板的 `zed: open keymap editor` 搜这个键，看是谁抢的，照同样写法加一行。

如果习惯在 Zed 的 Agent 面板里开终端跑 CLI，那节上下文是 `AgentPanel > Terminal`，复制一份 bindings、改掉 `context` 即可。

## 5. 日常用法

- **开项目**：`zed <路径>`，窗口复用（`cli_default_open_behavior: "existing_window"`）。
- **找文件**：`ctrl-p` 文件跳转、`ctrl-shift-f` 全局搜索 —— 这些是 Zed 的，别在 keymap 里让给终端。
- **跑 agent**：命令面板 `workspace: toggle terminal`（terminal dock 在右侧），在里面跑 `pi` / `claude` / `codex`。
- **看 diff**：命令面板 `git panel: toggle focus`，评审前对着 agent 的改动过一遍。
- **切分支**：命令面板 `git: branch`，不用离开编辑器。

键位以 `zed: open keymap editor` 里搜到的为准，别照抄网上的默认键位表。

## 6. 注意

- 版本迭代快，配置项随时可能改名。粘完配置后如果设置页报未知字段，跑 `zed: open default settings` 对照当前的默认名。
- `settings.json` 支持注释和尾逗号，不会因为最后多一个逗号报错；但拼错键名会静默失效，以黄线提示为准。
- `settings.json` 里不要写 API key / token，凭据走环境变量或各自的 CLI 配置文件。
