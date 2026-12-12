# 把检查步骤保存为 Pi Skill

假设你经常检查文档中的相对链接。可以把检查范围、报告格式和一个示例放进 `SKILL.md`，下次直接按名称调用。

[安装和调用](#section-3) · [编写说明文件](#section-4) · [排错](#section-7)

**怎样确认生效**　假设技能名叫 `docs-check`，在启用了技能的会话里输入 `/skill:docs-check`，给它一份测试文档，核对它能否指出失效链接。

## 1. 写一个最小示例

在测试项目里新建 `.agents/skills/docs-check/SKILL.md`。下面两条分隔线之间是名称和用途，后面是执行步骤。

```markdown
---
name: docs-check
description: 检查 Markdown 文档中指向本地文件的相对链接。
---

逐条检查指定文档中的相对链接。以文档所在目录为起点，确认目标文件存在。
跳过外部网址和页内锚点。只报告失效链接、所在文件和行号，不修改文件。
```

## 2. 试一次调用

在测试文档里写入 `[示例](./missing-example.md)`，确认这个目标文件不存在。重新启动助手，确认信任项目内容后，在对话里输入下面这行。将 `README.md` 换成你的测试文档名。

```text
/skill:docs-check 检查 README.md
```

如果报告指出了测试链接，就可以移除测试内容。准备共享技能前，先运行 `git check-ignore -v .agents/skills/docs-check/SKILL.md` 检查忽略规则。本仓库忽略 `.agents/`，本地示例不会随文档分发。

<a id="section-3"></a>

## 3. 如何安装和调用

### Skill 从哪些位置加载

Pi 会扫描下列位置，包含 `SKILL.md` 的目录会被**递归发现**：

| 位置 | 作用范围 | 说明 |
|---|---|---|
| `~/.pi/agent/skills/` | 用户级 | 对所有项目生效，和 Pi 的设置目录同级 |
| 项目 `.pi/skills/` | 项目级 | 受**项目信任**保护（见下） |
| `~/.agents/skills/` | 用户级 | Agent Skills 规范位置 |
| `.agents/skills/` | 项目级 | 从工作目录向上、到仓库根为止逐级查找 |
| Pi 包（`packages`） | 按包 | 用包分发一个或多个 Skill |

项目级 Skill 可以放在：

```text
.agents/skills/<skill-name>/SKILL.md
```

`settings.json` 的 `skills` 数组还可以额外指定 Skill 文件或目录。

### 项目信任是前提

项目级 Skill 里的文件**可能会让模型执行脚本或改文件**，所以 Pi 在加载项目本地资源前必须先拿到信任决定（见 [`配置-权限与规则.md`](./配置-权限与规则.md) 第 1 节）。没信任时项目 Skill 不会生效：

```bash
pi --approve        # 本次直接信任项目资源
pi --no-approve     # 本次完全不加载项目本地资源
```

交互界面里用 `/trust` 保存决定，之后不再问。**装载陌生人仓库的 Skill 前一定先看内容**。

### 调用方式

自动匹配，或强制调用：

```text
/skill:pdf-tools extract report.pdf     # 参数会追加到已加载指令之后
```

其它与调用相关的开关：

| 方式 | 作用 |
|---|---|
| `pi --skill <path>` | 临时加载一个 Skill，不写进配置 |
| `enableSkillCommands`（settings） | 控制 Skill 是否出现在 `/` 命令菜单；设为 `false` 时手动输入 `/skill:name` 仍可用 |
| `SKILL.md` 里 `disable-model-invocation: true` | 只允许显式命令调用，禁止模型自动选中 |
| `/reload` | 编辑 Skill 后在当前会话里重新加载 |

### 第三方 Skill 与分发

按 Skill 项目的说明安装。例如用 Skills CLI 全局安装：

```bash
npx skills add <owner>/<repository> -g
```

全局安装适合个人长期使用；**团队共享的规则应优先放进仓库并纳入版本控制**，而不是各自全局装一份。

要在团队或跨项目分发一组 Skill，用 [Pi 包](https://github.com/earendil-works/pi-coding-agent)（`pi install <source>`）通过 npm 或 git 发布，并保持环境初始化、运行时依赖声明在包内。

<a id="section-4"></a>

## 4. 目录与 frontmatter

`SKILL.md` 以 frontmatter 开头，正文直接写指令：

```markdown
---
name: pdf-tools
description: Extract text and tables from PDF files. Use when reading, converting, or inspecting PDFs.
---

# PDF tools

读取要转换的文档之前先看 `references/formats.md`。脚本路径相对于本 Skill 目录执行。
```

Agent Skills 规范定义的字段：

| 字段 | 用途 |
|---|---|
| `name` | 命令名和显示名 |
| `description` | 给模型用的路由描述，决定何时加载 |
| `license` | 许可证名称或随附的许可证文件 |
| `compatibility` | 环境要求 |
| `metadata` | 附加键值元数据 |
| `allowed-tools` | 实验性的预授权工具列表 |
| `disable-model-invocation` | 对模型隐藏该 Skill，只能显式调用 |

写 frontmatter 的几条硬规则：

- **`name`** 用小写字母、数字和连字符，首尾和中间都不能出现连续连字符，最长 64 字符。
- **`description`** 最长 1024 字符，必须写清"做什么"和"什么时候适用"。像 `Helps with PDFs` 这种给不出路由信息的描述等于没写。
- **必须有 `description`**，格式错误或缺 description 的 Skill 不会被加载。
- 同名冲突时保留**先发现**的那个，并给出告警。
- Pi 不强制 `name` 和父目录同名，但其它 Agent Skills 实现可能强制，**保持同名更可移植**。
- frontmatter 里的引用文件用**相对 Skill 目录的路径**；Pi 会告诉模型 Skill 的位置，让它自己解析。

## 5. Skill 和 Kit 怎么分工

有些团队把可重复执行的脚本或命令行工具称作 Kit。比如检查链接时，脚本负责解析路径、检查文件，Skill 负责说明检查哪些文档、如何报告问题。简单任务只写说明就够用。

## 6. 团队使用规范

- 先找已有 Skill、Kit 和仓库工具，再考虑新增实现。
- 一个 Skill 只解决一类清晰问题，不把多个无关工作流揉在一起。
- 不在 Skill 或文档中提交密码、Token、私钥及其他敏感信息。
- 不用扩大沙箱或跳过审批来掩盖范围不清的问题；先缩小任务和权限。
- 需要修改文件时，明确修改范围、不要触碰的内容和验证命令。
- Skill 中的脚本、模板和资源应优先复用，不要在提示词中重复维护同一份逻辑。
- `.agents/` 下的 Agent 可读文件使用英文；面向团队的 `agent/` 文档可以使用中文。

推荐的任务提示词：

```text
/skill:github-cli 只处理登录模块。先说明根因，再做最小修改，最后运行相关测试；不要做无关重构。
```

<a id="section-7"></a>

## 7. 常见问题排查

### Skill 没有被调用

1. 确认 Skill 名称和目录名一致。
2. 确认文件路径为 `.agents/skills/<name>/SKILL.md`（或第 3 节里的其它加载位置）。
3. 检查 frontmatter 是否完整，尤其是 `name` 和 `description`。
4. **确认当前项目已被信任**——没信任时项目级 Skill 不加载（用 `/trust` 或 `pi --approve`）。
5. 在对话中显式使用 `/skill:name`，排除自动匹配描述不准确的影响。
6. 编辑后 `/reload`；名称冲突时确认保留的是哪一个（启动诊断会告警）。

### Skill 做了不该做的事

检查 `description` 和正文是否写得过宽。补充"不适用场景"、输入边界、权限限制和完成后的验证要求，而不是在每个调用方增加临时补丁。

### Skill 越写越长

删除重复的命令说明和通用常识。稳定的解析、校验和输出逻辑移到 Kit；Skill 只保留路由、编排和解释结果所需的规则。

### 启动时提示 Skill 无效 / 被跳过

按第 4 节的规则逐条核对：`name` 的字符与长度、是否缺 `description`、frontmatter 是否是合法 YAML。Pi 对大多数非法字段只告警不停止启动，所以"没报错"不代表"加载了"——以 `/` 命令菜单和启动头部列出的资源为准。

## 8. 提交前检查

- 是否复用了已有 Skill 或 Kit？
- 触发条件和不适用场景是否明确？
- 是否包含最小权限和敏感信息约束？
- 是否有一个最小可运行的验证方式？
- 是否同步更新了相关 Skill、Kit 或说明？
- 是否只改动了完成任务所需的文件？


---

原示例基于 Pi 0.87.x，请以本机 `pi --help` 为准。Windows 下的命令差异可查 [Windows 指南](../windows.md)。[返回 Pi 入门](./README.md)
