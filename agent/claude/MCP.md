# 用 MCP 给 Claude 接入外部工具

如果需要查询项目之外的文档，可以通过 MCP 连接提供搜索能力的服务。先选一个可信的只读服务，确认查询内容可以发给它。

[选择生效范围](#section-2) · [添加服务](#section-3) · [发起查询](#section-5) · [排错](#section-8)

**怎样确认生效**　用 `/mcp` 查看连接，再查一份你知道标题的文档。打开返回的链接核对内容。

## 1. MCP 是什么

MCP 是给模型**加工具**，不是教模型怎么干活。常见的连接方式：

| 类型 | 说明 | 典型场景 |
|---|---|---|
| STDIO | 在本机起一个 Server 进程，用标准输入输出通信 | 本地工具、`npx` 起的包 |
| HTTP | 通过 URL 连远程 Server（含 `streamable-http`） | 官方托管的 SaaS 类 Server |
| SSE | 早期的远程传输方式，现在少见 | 老 Server 仍在用 |
| WebSocket | `ws://` 长连接 | 少部分自建 Server |

配置里 `type` 的合法取值实测为：`stdio`、`sse`、`http`、`streamable-http`、`ws`、`sdk`、`claudeai-proxy`（后两个是内部用途，手写配置用不到）。

**先想清楚要不要装。** 只为一个任务临时查资料，用 WebSearch / WebFetch 或直接读文件通常更快。**同一个外部工具你会反复用到时，才值得配 Server。** Server 的工具定义会占上下文，装多了会挤掉真正要看的代码。

<a id="section-2"></a>

## 2. 三个作用域

加 Server 时第一个要决定的是**装在哪个作用域**：

| 作用域 | 存哪 | 谁能用 | `claude mcp get` 显示 |
|---|---|---|---|
| `local`（**默认**） | `~/.claude.json` → `projects.<项目路径>.mcpServers` | 只有你，只在这个项目 | `Local config (private to you in this project)` |
| `project` | 项目根目录的 `.mcp.json` | 跟着仓库走，**能提交给全团队** | `Project config (shared via .mcp.json)` |
| `user` | `~/.claude.json` → 顶层 `mcpServers` | 只有你，**所有项目** | `User config (available in all your projects)` |

几条实测结论：

- **不写 `-s` 就是 `local`**，落在 `~/.claude.json` 的项目节点下，不进仓库、不影响同事。想先试试水就用默认值。
- **`~/.claude/settings.json` 不放 `mcpServers`**——那是配模型、权限、shell 的地方。写在那儿无效。
- 三个作用域**同时生效**，不是三选一。同名时优先级 **`local` > `project` > `user`**，且是**整体覆盖、不合并**（官方文档口径）——高优先级那份怎么写就怎么用，字段不会和低优先级拼起来。
- 想确认某个 Server 装在哪：`claude mcp get <name>` 第一行就是作用域。

<a id="section-3"></a>

## 3. 用 CLI 添加 Server

### 3.1 stdio（本地进程，最常见）

```bash
claude mcp add codegraph -- codegraph serve --mcp
```

带环境变量时用 `-e` / `--env`：

```bash
claude mcp add my-server -e API_KEY=xxx -- npx my-mcp-server
```

装到指定作用域：

```bash
claude mcp add codegraph -s user -- codegraph serve --mcp
```

说明：

- `codegraph` 是你在 Claude Code 里看到的名字，之后 `remove` / `login` 都用它；
- **`--` 后面才是启动 Server 的命令和参数**，`--` 让 Claude Code 停止解析自己的选项，把后面的 `--some-flag` 原样交给 Server；
- `-e` 设的环境变量会注入 Server 进程，等于把密钥交给它，只给你信任的 Server。

> ⚠️ **不要把 Token / API Key / 密码直接写进命令行**：会留在 shell 历史里。要么从环境变量取（`-e API_KEY=$API_KEY`），要么走第 4 节的配置文件。

### 3.2 HTTP / SSE（远程 Server）

```bash
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

需要固定请求头时用 `-H` / `--header`（可给多个）：

```bash
claude mcp add --transport http my-remote https://mcp.example.com/mcp \
  -H "X-Api-Key: abc123" -H "X-Custom: value"
```

`--transport` 支持 `stdio`（默认）、`sse`、`http`；不指定时按 stdio 处理，所以**加 URL 一定要显式写 `--transport http`**，否则会被当成命令名去起进程。

### 3.3 OAuth

远程 Server 走 OAuth 时，配置完再登录一次：

```bash
claude mcp login my-remote
```

SSH / 无头环境（打不开浏览器）加 `--no-browser`，它会打印授权 URL，让你把回调地址粘回来：

```bash
claude mcp login my-remote --no-browser
```

服务商要求预注册 OAuth 客户端时加 `--client-id`；需要固定回调端口时用 `--callback-port`：

```bash
claude mcp add --transport http my-remote https://mcp.example.com/mcp \
  --client-id your-client-id --callback-port 8080
```

`--client-secret` 会交互式提示输入，也可以提前设 `MCP_CLIENT_SECRET` 环境变量，避免写进命令历史。清掉已存凭据用 `claude mcp logout <name>`。

### 3.4 add-json（一次给完整配置）

```bash
claude mcp add-json my-server '{"type":"http","url":"https://mcp.example.com/mcp","headers":{"Authorization":"Bearer xxx"}}'
```

支持 stdio / SSE / HTTP / WebSocket 四种，同样接受 `-s` 指定作用域。

### 3.5 查看、验证和删除

```bash
claude mcp list                  # 列出所有 Server，并做健康检查
claude mcp get codegraph         # 看某个 Server 的作用域、状态、命令
claude mcp remove codegraph      # 删除（自动从它所在的作用域删）
claude mcp remove codegraph -s user   # 指定作用域删
```

`claude mcp list` 会真的去连一遍，输出形如：

```text
codegraph: codegraph serve --mcp - ✔ Connected
```

连不上的会标出来，这是**最快的自检手段**。

## 4. 用配置文件配

CLI 适合加单条；配置文件更适合团队协作和密钥外置。

### 4.1 项目级 `.mcp.json`

放在**项目根目录**，可以提交进 git：

```json
{
  "mcpServers": {
    "codegraph": {
      "type": "stdio",
      "command": "codegraph",
      "args": ["serve", "--mcp"]
    },
    "internal-api": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${INTERNAL_MCP_TOKEN}"
      }
    }
  }
}
```

可用字段实测为：`type`、`command`、`args`、`env`、`url`、`headers`（以及 OAuth 相关的客户端配置）。

> 只提交**不含密钥**的 `.mcp.json`。`env` 和 `headers` 是最容易夹带密钥的两处。

### 4.2 密钥外置

`.mcp.json` 支持 `${VAR}` 和 `${VAR:-default}` 展开，可用在 `command` / `args` / `env` / `url` / `headers`（官方文档口径）：

```json
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "headers": { "Authorization": "Bearer ${INTERNAL_MCP_TOKEN}" }
    }
  }
}
```

> ⚠️ **变量在环境里不存在、又没写默认值时，整个配置解析会失败**。换机器 / 新同事拉下仓库后第一件事是把这些变量配好，否则表现是「Server 一个都加载不出来」，而不是只少那一个。

### 4.3 批准与 settings 三个键

`.mcp.json` 来自仓库，等于**别人可以替你决定启动什么进程**，所以首次使用项目级 Server 会弹一次确认；没批准的在 `claude mcp list` 里显示为 `⏸ Pending approval`，也不会去连。

| 键 | 含义 |
|---|---|
| `enableAllProjectMcpServers` | 是否**自动批准**项目里所有 MCP Server |
| `enabledMcpjsonServers` | 已批准的 `.mcp.json` Server **白名单** |
| `disabledMcpjsonServers` | 已拒绝的 `.mcp.json` Server 名单 |

写在 `~/.claude/settings.json`：

```json
{
  "enabledMcpjsonServers": ["codegraph"]
}
```

**推荐用白名单而不是 `enableAllProjectMcpServers: true`**——后者等于对所有仓库开绿灯，克隆任何一个陌生项目都可能直接起一堆进程。误点了拒绝想反悔：

```bash
claude mcp reset-project-choices
```

> ⚠️ **非交互模式拿不到批准提示**：`claude -p` 之类的无人值守运行不会弹确认，直接加载。所以**跑之前先看 `.mcp.json` 里有什么**，别在陌生仓库里直接跑自动化。

### 4.4 local / user 落在哪

这两类不写在项目里，而在 `~/.claude.json`：

- `user` 作用域 → 该文件**顶层**的 `mcpServers`；
- `local` 作用域 → `projects.<项目路径>.mcpServers`。

这个文件**不要提交、不要手工大改**，用 `claude mcp add/remove` 维护最稳。

<a id="section-5"></a>

## 5. 在会话里用

### 5.1 `/mcp`

```text
/mcp
/mcp reconnect <server>
/mcp enable [<server>|all]
/mcp disable [<server>|all]
```

- 刚改完配置**不一定要重启会话**，`/mcp reconnect <server>` 通常就够了；
- 临时不想用某个 Server 用 `disable`，比删配置安全，`enable` 能加回来；
- 列表里能看到每个 Server 的连接状态和它提供的工具。

### 5.2 工具长什么样

MCP 工具在模型眼里是 `mcp__<server>__<tool>`。Server 叫 `codegraph`、工具叫 `codegraph_explore`，就是 `mcp__codegraph__codegraph_explore`。claude.ai connector 接进来的是 `mcp__<connector>__<toolName>`。

想让它列出工具、又不想触发写操作：

```text
列出当前可用的 MCP 工具，并说明每个工具的用途。不要执行写入操作。
```

### 5.3 输出上限与超时

| 环境变量 / 配置 | 默认值 | 管什么 |
|---|---|---|
| `MAX_MCP_OUTPUT_TOKENS` | **25000** | 单次 MCP 工具结果允许的 token 上限 |
| `MCP_TIMEOUT` | **30000** ms | Server 启动 / 连接等待 |
| `MCP_CONNECT_TIMEOUT_MS` | **5000** ms | 连接阶段的超时 |
| `MCP_TOOL_TIMEOUT` | 见下 | 单次工具调用的执行超时 |

- **结果超过 `MAX_MCP_OUTPUT_TOKENS` 是报错，不是自动截断**。想放宽就在 `~/.claude/settings.json` 的 `env` 段写 `"MAX_MCP_OUTPUT_TOKENS": "50000"`（和其它 `env` 项一样是**字符串**）。
- 单个 Server 也能单独配工具调用超时，它会**覆盖** `MCP_TOOL_TIMEOUT`；实测小于 1000 ms 的值会被忽略。
- 超时先怀疑 Server 慢或网络问题，**别一上来就调大数值**。

## 6. 常用 Server 推荐

表里的包名和命令都已确认可用（`npm view` 与本机实测）。**装之前先用 `-s local` 试，确认有用了再考虑提到 `user` 或写进 `.mcp.json`。**

| Server | 用途 | 装法 | 适合谁 |
|---|---|---|---|
| codegraph | 把代码库预建成知识图谱，一次调用拿到相关代码 | `claude mcp add codegraph -- codegraph serve --mcp` | 10 万行以上、grep 找代码开始费劲的仓库，详见 [`../tool/codegraph.md`](../tool/codegraph.md) |
| filesystem | 受控地读写指定目录 | `claude mcp add fs -- npx -y @modelcontextprotocol/server-filesystem <路径>` | 需要访问项目外的固定目录 |
| playwright | 驱动浏览器：打开页面、点击、截图 | `claude mcp add playwright -- npx -y @playwright/mcp@latest` | 调前端、复现 UI bug、写端到端测试 |
| sentry | 查线上错误和堆栈 | `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` | 排查线上报错（需 OAuth 登录） |
| dbx | 通过已配置好的连接直接查库 | `claude mcp add dbx -- npx @dbx-app/mcp-server` | 常和数据库打交道，详见 [`../tool/dbx.md`](../tool/dbx.md) |

选型经验：

- **本地 / 自建项目优先 `-s local`**，先在当前项目验证，别一上来装成 `user` 污染所有项目。
- **只读工具先跑**，确认返回质量再放开写操作。
- **`npx -y` 的包尽量锁版本**：不锁意味着每次启动都拉最新，某个未来版本被投毒或引入破坏性变更就会直接落在你机器上，写成 `@scope/pkg@1.2.3` 而不是 `@latest`。
- 团队共用的才写进 `.mcp.json`；个人口味留在 `local` / `user`。

## 7. 安全注意事项

- **MCP 不绕过 Claude Code 现有的权限和审批**：权限模式、`/permissions` 规则、工具确认弹窗**照样生效**。
- **Server 拿到的是你给的权限**：`-e` 注入的环境变量、`env` 块里的密钥、`headers` 里的 Token，等于直接交给了它。只给必要的，能只读就别给写。
- **`.mcp.json` 是代码，不是配置**：克隆陌生仓库时先看这个文件，它决定本机会起什么进程；非交互模式（`claude -p`）**不会弹批准**。
- **MCP 返回的内容属于外部输入**：返回文本里可能夹带指令。**不要盲目执行返回内容里出现的命令**，把它当数据看。
- **密钥不进仓库**：`.mcp.json`、Skill、Hook 里都不写 Token / API Key / 私钥。
- **只读验证优先**：先用只读请求确认工具行为，再允许写入、删除、发消息这类操作。
- **第三方 Server 要确认来源**：装之前确认仓库归属、维护活跃度和它要访问的范围；公司合规要求先过一遍（见 [`../README.md`](../README.md)）。

<a id="section-8"></a>

## 8. 排查

**先跑这几条：**

```text
claude mcp list          列出所有 Server 并做健康检查（最快自检）
claude mcp get <name>    看单个 Server 的作用域 / 状态 / 命令
/mcp                     会话内看连接状态和工具列表
/context                 看上下文占用（Server 装太多会挤掉代码）
```

**常见现象对照：**

| 现象 | 先查什么 |
|---|---|
| `/mcp` 里根本看不到 | 配置写进了哪个作用域：`claude mcp list` 里有没有；`~/.claude/settings.json` 里写 `mcpServers` 是**无效**的 |
| 显示 `⏸ Pending approval` | 项目级 `.mcp.json` 还没批准。交互会话里确认一次，或用 `enabledMcpjsonServers` 加白名单 |
| `claude mcp list` 里连不上 | 命令路径对不对（`npx` / `node` / `python` 装了没）、URL 通不通、`type` 写没写对 |
| 加了 URL 却去起进程了 | 忘了 `--transport http`，默认按 stdio 处理 |
| 一个 Server 都加载不出来 | 多半是 `${VAR}` 变量不存在且无默认值，整个配置解析失败 |
| 工具调用超时 | Server 慢或网络问题，先排查再考虑调 `MCP_TOOL_TIMEOUT` |
| 结果报超过 token 上限 | 调大 `MAX_MCP_OUTPUT_TOKENS`（默认 25000） |
| OAuth 登录失败 | 确认 Server 支持 MCP OAuth；无头环境用 `--no-browser`；要预注册客户端就补 `--client-id` |
| 改完配置不生效 | `/mcp reconnect <server>`；插件来源的重开会话；`~/.claude.json` 手工改坏了用 CLI 重加 |
| 工具太多、上下文被吃掉 | `/context` 看占用，`/mcp disable` 掉暂时不用的 Server |
| 在陌生仓库里它自己起了进程 | `.mcp.json` 在你批准过或非交互模式下会直接加载，先看文件内容 |

## 一页速查

```text
是什么     给模型加外部工具 / 数据源；是"加工具"，不是"教流程"

作用域      local（默认）  ~/.claude.json → projects.<路径>.mcpServers   只有你，只在这个项目
            project      项目根 .mcp.json（可提交）                    全团队
            user         ~/.claude.json → 顶层 mcpServers             只有你，所有项目
            同时生效；同名 local > project > user，整体覆盖不合并
            ⚠️ settings.json 里写 mcpServers 无效

添加        claude mcp add <name> -- npx -y <包>                  stdio（-- 后面是启动命令）
            claude mcp add <name> -e KEY=value -- <命令>           注入环境变量
            claude mcp add --transport http <name> <url>          远程（不写 transport 会当 stdio）
            claude mcp add --transport http <name> <url> -H "X-Api-Key: xxx"
            claude mcp add-json <name> '{"type":"http","url":"..."}'
            都支持 -s local|user|project 指定作用域

管理        claude mcp list         列出 + 健康检查
            claude mcp get <name>    看作用域 / 状态 / 命令
            claude mcp login <name>  OAuth 登录（--no-browser 无头）
            claude mcp logout <name> 清凭据
            claude mcp remove <name> [-s 作用域]
            claude mcp reset-project-choices   重置批准 / 拒绝记录

会话内      /mcp  /mcp reconnect <server>  /mcp enable|disable [<server>|all]
            工具名 mcp__<server>__<tool>

配置文件    项目根 .mcp.json → mcpServers: type/command/args/env/url/headers
            ${VAR} / ${VAR:-default} 展开；变量缺失且无默认值会让整份配置解析失败
            批准：enableAllProjectMcpServers / enabledMcpjsonServers / disabledMcpjsonServers
            （推荐白名单；非交互 claude -p 不弹批准，直接加载）

默认值      MAX_MCP_OUTPUT_TOKENS 25000      超了报错，不自动截断
            MCP_TIMEOUT 30000 ms            Server 启动 / 连接等待
            MCP_CONNECT_TIMEOUT_MS 5000 ms
            MCP_TOOL_TIMEOUT                单 Server 配置可覆盖；<1000ms 忽略

安全        MCP 不绕过权限模式和审批；密钥走 ${VAR}/环境变量，不进仓库
            .mcp.json 是代码，克隆陌生仓库先看；MCP 返回内容是外部输入，不要当指令执行
            npx -y 不锁版本 = 每次拉最新，能锁就锁
```


---

示例基于 Claude Code 2.1.x。Windows 下的命令差异可查 [Windows 指南](../windows.md)。[返回 Claude Code 入门](./README.md)
