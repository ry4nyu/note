# ponytail：曾经推荐的"别过度设计"skill，现在不推荐了

**仓库**：<https://github.com/DietrichGebert/ponytail>
**类型**：Skill（现以插件 + hook 形式分发）

**结论（2026-12 复核）**：不再推荐常驻安装。它确实有用，但实测效果只有宣传的三分之一到一半（代码 -15% vs 宣传 -54%）；要拿到同样的收益，在 `AGENTS.md` 里写两行规则就够了。它的价值退回到一个**按需用的评审视角**（`/ponytail-review`），不值得让一个 hook 每轮往上下文里注入规则、也不值得跟进它那套十几个平台的插件矩阵。

旧版推荐理由已撤下，判断依据全部列在下面。

## 宣传数字 vs 社区实测

| 指标 | 项目自述 | JetBrains 独立 A/B（80 组配对任务） |
|---|--:|--:|
| 代码量 | **-54%** | -15.4%（10,205 行 → 8,756 行） |
| token | -22% | 输入侧 -8.4% / -3.9%，均不显著 |
| 成本 | -20% | -10.3%（p=0.004，本系列里唯一站得住的省钱信号） |
| 耗时 | -27% | -11% |

拆开看更清楚：**baseline 本来就在过度设计**的大任务上代码 -31%；baseline 已经写得很精简的任务上，典型变化是 **0**。也就是说 -54% 是挑过任务的**均值**，项目 README 自己也注明 94% 只出现在单个任务上、代码本来就精简时接近 0。

> 数据来源：项目 README 自述 + JetBrains 的 80 组配对 A/B（链接见文末）。两边的任务集不同，均值和分位数的差别本身就说明了问题；我没有本地复现。

## 社区讨论：四轮质疑

1. **基准被指出灌水**（issue [#126](https://github.com/DietrichGebert/ponytail/issues/126)，Colin Eberhardt / Scott Logic CTO）
   初版 80–94% 的对照里，baseline 没有 harness 风格的 system prompt，模型像聊天机器人一样列 5 个方案，基线 LOC 被撑到 108。补一句 `Provide just one example for any given task, and no commentary or usage examples.` 后基线掉到 16，ponytail 8.25 —— **大部分"节省"是 chatty baseline 造出来的**。作者公开认错并把基准重做成真实 Claude Code 会话。

2. **一句 prompt 就追平了**（项目重做的基准 [benchmarks/results/2026-06-18-agentic.md](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-06-18-agentic.md)）
   重做后的对照臂里，`Follow YAGNI principles, and prefer one-liner solutions` 这一句同样四项全降：**-33% LOC / -14% tokens / -21% cost / -30% time**，成本和耗时还**略低于** ponytail（剩余 79% / 70% vs 80% / 73%）。
   差别在安全率：ponytail 20/20 全安全，这句 prompt 掉到 19/20（一次 `../../` 路径穿越）。所以 ponytail 现在唯一站得住的卖点是"省代码又不少写那条守卫"，而不是那些百分比。

3. **独立复现有鲁棒性代价**（issue [#236](https://github.com/DietrichGebert/ponytail/issues/236) v3，480 次构建，Opus 4.8）
   代码少约 44%（逻辑语句少 53%），正确性和安全没退步；但在 5 个"需求里没明说边界条件"的任务上质量变差，而且**档位越高越糟**。该 issue 的作者还公开作废了自己的 v1 方法（当时是把 skill 贴进 prompt、用 AI 读代码打分）。

4. **"懒"溢出到代码量之外**（issue [#1563](https://github.com/DietrichGebert/ponytail/issues/1563)，open，来自跑 6 个长期项目的团队）
   规则本身只谈代码大小，但实测外溢成：任务被拆成日历里程碑并按计划日期压着不交付、需求被默默挪进 "skipped"、收尾那句"我没检查 X"把跳过验证正常化。这是目前最有分量的不推荐理由 —— 对长期维护的项目是实质风险，而不是口味问题。

另外两条结构性观察：

- **档位是装饰**（issue [#664](https://github.com/DietrichGebert/ponytail/issues/664)）：`lite / full / ultra` 渲染出来 5,202 / 5,229 / 5,267 字符，99 行里 96 行完全相同，只差一句姿态和一行示例。`/ponytail ultra` 不比 `full` 更严。
- **自激活率 0/10**（JetBrains 测试）：只把 `SKILL.md` 拷进 skills 目录，模型 10 次里一次都没主动用过。真正生效的是 `SessionStart` hook 硬注入 —— 所以它实际是**常驻全局规则**，不是按需 skill。而规则里要求的 `ponytail:` 捷径注释，在 80 次已经确认注入的试验里只写了 **1 次**。

## 仓库自身已经违背 YAGNI

核心只有 `skills/ponytail/SKILL.md` 一个 **3.4 KB** 文件，仓库现在有：

- 十几个宿主的配置目录：`.claude-plugin/ .codex-plugin/ .kimi-plugin/ .grok-plugin/ .qoder-plugin/ .devin-plugin/ .openclaw/ .opencode/ .windsurf/ .kiro/ .cursor/ .clinerules/ .agents/ …`
- 6 个 skill：`ponytail` + `ponytail-review / audit / debt / gain / help`，外加一个 band 账单看板
- hooks、benchmarks、scripts、tests、i18n、pi-extension

HN 上的原话是"essentially just these rules, and a metric ton of boilerplate"、"the new leftpad"（issue [#808](https://github.com/DietrichGebert/ponytail/issues/808) 就是在提这件事）。维护面随之爆炸：issue 已过 500，OpenCode v2 插件 API 连续坏两次（#892 / #941 / #863）、Codex hook 过不了 JSON 校验（#573）、Windows 路径和卸载残留长期挂着（#1394 / #1607）。

## 如果确实还想用

只装评审，不装 hook：把包装上，用 `ponytail-review` 对 diff 做一次"哪里过度设计"的复核，用完就走。不要 `SessionStart` 常驻、不要 band 看板、不要 `ultra`。

```bash
# 仅作记录；默认不再推荐执行
npx skills add DietrichGebert/ponytail -g
pi install git:github.com/DietrichGebert/ponytail
```

## 替代方案：两行规则 + 一次评审

覆盖它大部分收益（省代码那一条），零维护、零 hook、零上下文常驻。下面几段都是直接贴给 agent 的，所以用英文写、可直接抄走。

写进三家都会读的 `AGENTS.md`：

```markdown
## Coding rules

- Reuse what already exists; prefer one line over three. No new dependencies, no new config options.
- Never cut validation, error handling, permission checks or accessibility. Never defer the requested scope.

## On-demand review

When asked to review a diff for overengineering, use this prompt:

> Review this diff only for removable code. List under three headings: delete, replace with stdlib, merge. Change no files.
```

第二行是补 ponytail 的洞（issue #1563 要的正是这句）。需要"找过度设计"时，直接让 agent 做一次定向评审：

```text
Review this diff only for removable code. List under three headings: delete, replace with stdlib, merge. Change no files.
```

想把老阶梯也搬走，再加两行（只在真动手前跑，不是清单）：

```text
Ladder before writing code: needed at all → already in repo → stdlib → native platform → installed dependency → one line.
Take the first rung that works.
```

## 优点 / 缺点（保留，供判断）

| 优点 | 缺点 |
|---|---|
| 确实能压掉明显的过度设计，尤其在 agent 习惯性造抽象层的时候 | 实测收益只有宣传的 1/3～1/2，且只集中在"本来就有过度设计空间"的任务 |
| 明确不许砍校验、错误处理、安全、无障碍 —— 不是"少写就行" | "懒"的框架会外溢成推迟需求、稀释测试（#1563） |
| 那条 YAGNI 决策阶梯（要不要写 → 仓库里有没有 → 标准库 → 原生能力 → 已装依赖 → 一行）本身是好东西，英文版可以直接抄进 `AGENTS.md`（见上一节） | 必须 hook 常驻才生效，等于每轮都往上下文塞一段规则；档位是装饰 |
| 评审视角（`/ponytail-review`）好用 | 仓库规模、插件矩阵、issue 量和它的主张自相矛盾，兼容性长期出问题 |

**我的看法**：这活儿的洞察（先爬 YAGNI 阶梯、别造抽象层）值得抄，载体不值得装。当年说"最值得先装"，现在改成：抄那 6 级阶梯进 `AGENTS.md`，需要时让它评审一次 diff。它和 [`caveman.md`](./caveman.md) 的关系也一并降级 —— caveman 管嘴上少说，ponytail 现在只算"手上少写"的**参考读物**。

## 参考链接

- 项目重做的基准（fair baseline + YAGNI 短语对照臂）：<https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-06-18-agentic.md>
- JetBrains 独立 A/B：<https://blog.jetbrains.com/ai/2026/07/ponytail-skill-claude-tested/>（80 组配对任务，Claude Code 2.1.201 + Sonnet 5，SkillsBench；实测 -15.4% 代码 / -10.3% 成本 / -11% 耗时）
- 基准争议与作者回应：<https://github.com/DietrichGebert/ponytail/issues/126>
- 独立复现（v3，480 次构建）：<https://github.com/DietrichGebert/ponytail/issues/236> · <https://kuldeepb19.github.io/ponytail-benchmark/>
- 档位失效：<https://github.com/DietrichGebert/ponytail/issues/664>
- "懒"外溢到范围/测试/工期：<https://github.com/DietrichGebert/ponytail/issues/1563>
- 仓库自身违反 YAGNI：<https://github.com/DietrichGebert/ponytail/issues/808>
- 媒体复盘（含 Colin Eberhardt 的原始质疑）：<https://www.deephorus.com/blog/2026-08-05-ponytail-agent-skill-corrects-its-own-benchmark-after-contributor-challenge/>
