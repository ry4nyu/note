# 项目笔记

这套文档记录日常开发环境与工程实践：怎样用 AI 编程助手、常见架构的技术选型，以及 Windows 上的终端和编辑器配置。

## AI 编程助手

从[第一次用 AI 编程助手](./agent/README.md)开始，按手上的账号选一个工具，用只读对话熟悉流程。

| 工具 | 入门 | 常用配置与扩展 |
|---|---|---|
| Claude Code | [第一次使用 Claude Code](./agent/claude/README.md) | [安装与配置](./agent/claude/安装与配置.md) · [日常使用](./agent/claude/日常使用.md) · [规则与记忆](./agent/claude/规则与记忆.md) · [Skill 与命令](./agent/claude/Skill与命令.md) · [MCP](./agent/claude/MCP.md) · [Hook](./agent/claude/Hook.md) · [Subagent](./agent/claude/Subagent.md) |
| Codex CLI | [第一次使用 Codex CLI](./agent/codex/README.md) | [使用与配置](./agent/codex/使用与配置.md) · [Skill](./agent/codex/skill使用指导.md) · [插件](./agent/codex/plugin使用指南.md) · [MCP](./agent/codex/mcp使用指南.md) · [Hook](./agent/codex/hook使用指南.md) · [Subagent](./agent/codex/subagent使用指南.md) |
| Pi | [第一次使用 Pi](./agent/pi/README.md) | [运行环境](./agent/pi/配置-运行环境.md) · [模型接入](./agent/pi/配置-模型接入.md) · [权限与规则](./agent/pi/配置-权限与规则.md) · [日常使用](./agent/pi/日常使用.md) · [Skill](./agent/pi/skill使用指导.md) · [推荐的扩展](./agent/pi/推荐的extension.md) · [扩展开发](./agent/pi/Extension使用指南.md) |

第三方工具按任务选择，见[按任务选择第三方工具](./agent/tool/README.md)：查调用关系、代码评审、画图、生成 Office 文件、连接 GitHub/GitLab/数据库、管理终端会话。

### 运行环境

- [在 Windows 上启动编程助手](./agent/windows.md)
- [在 Windows 上运行 Linux 项目（WSL）](./agent/wsl.md)
- [在 Windows 上检查 PowerShell 版本](./agent/powershell.md)

## 架构技术选型

同一套口径在三种语言里各写一份，单体和分布式逐节对应。C# 版与 Java 版一一对应。

| 语言 | 单体 | 分布式 |
|---|---|---|
| C# | [单体架构 - 技术选型](./Csharp/单体架构-技术选型.md) | [分布式架构 - 技术选型](./Csharp/分布式架构-技术选型.md) |
| Go | [单体架构 - 技术选型](./Go/单体架构-技术选型.md) | [分布式架构 - 技术选型](./Go/分布式架构-技术选型.md) |
| Java | [单体架构 - 技术选型](./Java/单体架构-技术选型.md) | [分布式架构 - 技术选型](./Java/分布式架构-技术选型.md) |

## 编辑器与终端

- [Winc 使用指导（Windows）](./winc/winc使用指导.md)：看代码、管工作区、开终端，LSP 和插件默认关。
- [Zed 使用指导（Windows）](./zed/zed使用指导.md)：关 AI、关遥测、关 LSP，只保留编辑和终端。

## 协作约定

- [AGENTS.md](./AGENTS.md)：仓库结构、写作风格和本地检查方法。
- `.agents/spec/`：给编码代理的规范。
  - [语言策略](./.agents/spec/agent/language.md)：回复用中文，指令文件用英文。
  - [临时文件策略](./.agents/spec/agent/ai-tmp.md)：临时产物放在 `ai_tmp/<topic>/`。
  - [代码改动策略](./.agents/spec/coding/code-change-policy.md)
  - [时间处理规范](./.agents/spec/coding/time-handling.md)
