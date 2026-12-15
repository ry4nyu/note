# 把检查步骤保存为 Codex Skill

例如，每次提交文档前都要查相对链接、命令和占位符。把这三项写进 `SKILL.md`，约定只报告问题和文件位置。

[安装和调用](#section-3) · [排查未触发的原因](#section-6) · [提交前检查](#section-7)

**怎样确认生效**　假设技能名叫 `docs-check`，安装后输入「`$docs-check` 检查 README.md」。用一条已知失效的测试链接确认它能指出问题。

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
$docs-check 检查 README.md
```

如果报告指出了测试链接，就可以移除测试内容。准备共享技能前，先运行 `git check-ignore -v .agents/skills/docs-check/SKILL.md` 检查忽略规则。本仓库忽略 `.agents/`，本地示例不会随文档分发。

<a id="section-3"></a>

## 3. 如何安装和调用

### 使用第三方 Skill

按 Skill 项目的安装说明执行。例如使用 Skills CLI 全局安装：

```bash
npx skills add <owner>/<repository> -g
```

安装后在 Codex 对话中使用：

```text
$skill-name 你的任务描述
```

全局安装适合个人长期使用；团队共享的规则应优先放进仓库并纳入版本控制。

### 使用项目级 Skill

项目级 Skill 可以放在：

```text
.agents/skills/<skill-name>/SKILL.md
```

`SKILL.md` 至少应包含 YAML front matter 中的 `name` 和 `description`，并在正文中写清楚适用范围、执行规则和验证方式。Skill 名称应稳定、简短，描述应能帮助 Agent 正确触发或跳过它。

如果新建或修改后没有出现在可用 Skill 列表中，先检查目录、文件名、front matter 和当前会话是否需要重新加载；不要复制一份内容到多个位置来“修复”加载问题。

## 4. Skill 和 Kit 怎么分工

有些团队把可重复执行的脚本或命令行工具称作 Kit。比如检查链接时，脚本负责解析路径、检查文件，Skill 负责说明检查哪些文档、如何报告问题。简单任务只写说明就够用。

## 5. 团队使用规范

- 先找已有 Skill、Kit 和仓库工具，再考虑新增实现。
- 一个 Skill 只解决一类清晰问题，不把多个无关工作流揉在一起。
- 不在 Skill 或文档中提交密码、Token、私钥及其他敏感信息。
- 不用扩大沙箱或跳过审批来掩盖范围不清的问题；先缩小任务和权限。
- 需要修改文件时，明确修改范围、不要触碰的内容和验证命令。
- Skill 中的脚本、模板和资源应优先复用，不要在提示词中重复维护同一份逻辑。
- `.agents/` 下的 Agent 可读文件使用英文；面向团队的 `agent/` 文档可以使用中文。

推荐的任务提示词：

```text
$skill-name 只处理登录模块。先说明根因，再做最小修改，最后运行相关测试；不要做无关重构。
```

<a id="section-6"></a>

## 6. 常见问题排查

### Skill 没有被调用

1. 确认 Skill 名称和目录名一致。
2. 确认文件路径为 `.agents/skills/<name>/SKILL.md`。
3. 检查 front matter 是否完整，尤其是 `name` 和 `description`。
4. 在对话中显式使用 `$skill-name`，排除自动匹配描述不准确的影响。
5. 重新加载或重新开始会话后再检查可用列表。

### Skill 做了不该做的事

检查 `description` 和正文是否写得过宽。补充“不适用场景”、输入边界、权限限制和完成后的验证要求，而不是在每个调用方增加临时补丁。

### Skill 越写越长

删除重复的命令说明和通用常识。稳定的解析、校验和输出逻辑移到 Kit；Skill 只保留路由、编排和解释结果所需的规则。

<a id="section-7"></a>

## 7. 提交前检查

- 是否复用了已有 Skill 或 Kit？
- 触发条件和不适用场景是否明确？
- 是否包含最小权限和敏感信息约束？
- 是否有一个最小可运行的验证方式？
- 是否同步更新了相关 Skill、Kit 或说明？
- 是否只改动了完成任务所需的文件？


---

Windows 下的命令差异可查 [Windows 指南](../windows.md)。[返回 Codex 入门](./README.md)
