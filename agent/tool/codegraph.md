# codegraph　查一个函数被谁调用

它会给项目建立索引，通过 MCP 把查询能力交给助手。小项目先试编辑器的「查找引用」即可。安装前检查脚本会改哪些助手配置。

**第一次试用**　选一个你熟悉的函数，让助手列出直接调用它的文件和行号。打开其中两处，确认找到的是调用点，排除同名函数和注释。

[项目仓库](https://github.com/colbymchenry/codegraph) · [其他工具](./README.md)

## 安装

```bash
npm i -g @colbymchenry/codegraph
# 或官方脚本（Linux / WSL）：
curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh
```

然后：

```bash
codegraph install --yes --init    # 自动检测并配置 agent，同时索引当前项目
codegraph status                  # 看索引状态，有 Pending sync 会列出具体文件
codegraph upgrade                 # 升级（会自动识别安装方式）
```

> Windows 原生环境用 `install.ps1`（`irm ... | iex`），见 [`../windows.md`](../windows.md)。

> 注意：`install` **只配置 agent，不索引代码**，每个项目要自己跑一次 `codegraph init`。

## 选择你使用的助手

`codegraph install --yes` 会自己往 Claude Code（`~/.claude.json` / 项目 `.mcp.json`）和 Codex（`~/.codex/config.toml`）写配置，写完用各自命令确认；Pi 手动补一条。

| Agent | 接法 | 确认 |
|---|---|---|
| Pi | `pi mcp add codegraph -- codegraph serve --mcp` | `pi mcp list` |
| Claude Code | `claude mcp add --scope user codegraph -- codegraph serve --mcp` | `claude mcp list` |
| Codex | `codex mcp add codegraph -- codegraph serve --mcp` | `codex mcp list` |

三家的 stdio 启动命令是同一个：`codegraph serve --mcp`。Pi 的手写配置长这样（`~/.pi/agent/mcp.json`，项目级 `.pi/mcp.json`）：

```json
{
  "mcpServers": {
    "codegraph": {
      "command": "codegraph",
      "args": ["serve", "--mcp"],
      "env": { "CODEGRAPH_MCP_TOOLS": "explore,node" },
      "exposure": "codemode",
      "description": "Local CodeGraph index: explore indexed code - verbatim source, call paths, blast radius"
    }
  }
}
```

`CODEGRAPH_MCP_TOOLS` 收窄工具面，`description` 会被 Pi 放进 system prompt 也用于工具搜索排序 —— 两句都不写也能跑，只是 agent 更容易忘记用。

Pi 默认 `exposure: "codemode"`：工具定义不全量进上下文，agent 通过 `searchTools()` 找到再调。别急着改 `direct`，那点工具描述省下来的上下文，正好是 codegraph 要帮你省的那部分。

## 试用示例

配好后正常提问就行，不用点名工具：

- "这个 `OrderService` 的调用方都有谁"
- "改这个接口会影响哪些地方"
- "这个函数在哪定义、谁在调"

每个仓库都要过一次：

```bash
cd ~/work/project
codegraph init            # 建索引
codegraph status          # 改完代码后看同步状态
```

## 常见问题

- **答案里出现已删除的代码**：索引过期。`codegraph status` 看 Pending sync，同步后再问。
- **agent 说没有这个工具**：MCP 没连上。`pi mcp list` / `claude mcp list` / `codex mcp list` 挨个确认；Pi 改完 `mcp.json` 要 `/reload`。
- **Pi 里 agent 从不主动用**：多半是 `description` 没写，或 `exposure` 被改成了别的值。`/mcp` 里看服务器状态和工具数。
- **结果只覆盖一半仓库**：`init` 的目录范围不对，或该语言没解析器；别当权威，当"快速线索"。
- **新项目一开始就装**：反过来 —— 先跑两周，确认 agent 真的在为大仓库发愁再装。

**适合谁**：**10 万行以上**、跨模块调用链复杂、agent 每天要翻七八个文件的仓库。10 万行以下的项目先试编辑器的「查找引用」和 `grep`，通常比建索引快。

## 适用范围和限制

| 优点 | 缺点 |
|---|---|
| 一次调用返回 verbatim 源码 + 调用路径 + 影响面 | **索引要维护**：改完代码 `codegraph status` 会挂 Pending sync，不同步就给你旧代码 |
| 全本地、Rust 内核，不上传代码 | 跨语言/动态语言（鸭子类型、反射、DI）解析不完整，结果当线索别当真相 |
| 支持 Claude Code / Codex / Cursor / opencode / Gemini 等自动配置 | **Pi 不在自动检测列表里**，得手动加一条 MCP |
| 工具集很小（`explore` / `node`），不像别的 MCP 一次灌几十个工具 | 10 万行以下纯属负担：建库、同步、占一条 MCP 配置，收益接近零 |
