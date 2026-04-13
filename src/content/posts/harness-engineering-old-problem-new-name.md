---
title: "Harness Engineering：一个被重新命名的旧问题"
published: 2026-04-11
description: "OpenAI 那篇爆火文章真正有价值的部分，不是发明了一个新概念，而是把一套 agent-first 的工程实践公开写了出来。问题在于，当 'harness' 被说成新范式时，它也开始吞掉 Agentic Engineering 原本已经清晰的边界。"
tags: ["AI Agent", "OpenAI", "Anthropic", "Agentic Engineering", "Harness Engineering", "工程实践"]
category: "AI 思考"
image: ""
---

> 当一个新概念突然爆火时，我更关心的往往不是它叫什么，而是它到底新增了什么。

## 一、一个让我停下来的词

OpenAI 在 2 月发布了一篇文章，标题很醒目：[*Harness engineering: leveraging Codex in an agent-first world*](https://openai.com/index/harness-engineering/)[^1]。文章一出来，讨论很快就跟了上来。随后几周，Mitchell Hashimoto 的 “Engineer the Harness”[^2]、LangChain 关于 agent harness 的几篇文章[^3][^4]、Martin Fowler 对 harness engineering 的再定义[^5]，再到 Anthropic 连续写的 long-running harness、managed agents，一起把这个词推成了 2026 年 Agent 圈里最热的概念之一。

我最初的直觉却有点别扭。

不是因为这些文章写得不好。恰恰相反，OpenAI 和 Anthropic 写出来的很多工程经验都很实，细节也扎实。但越往下看，我越觉得这里有一个需要拆开的问题：**OpenAI 那篇文章真正有价值的，是它展示的一套 agent-first 工程实践；而 “harness engineering” 这个词本身，并没有带来与之匹配的认知增量。**

更准确地说，这个词不是完全空心，但它很容易把一组原本就属于 Agentic Engineering 的工作重新打包，再用一个更大的名字罩起来。问题不在于它说错了什么，而在于它开始省略边界。

## 二、OpenAI 那篇文章真正写了什么

如果只看标题，很容易以为 OpenAI 在提出一个新的工程范式。但把正文仔细读完，会发现它真正讲的并不是一套全新的理论，而是一份相当具体的实践报告。

OpenAI 讲的是一个极端实验：五个月，零人工手写代码，靠 Codex 在一个新仓库里生成应用逻辑、测试、CI 配置、文档、可观测性和内部工具，最终做到百万行代码、约 1500 个 PR 的规模[^1]。整篇文章反复强调的一件事是：**人类工程师的主要工作，不再是亲自实现功能，而是设计环境、指定意图、搭建反馈回路，让 agent 能持续做出可靠工作。**

这个结论本身并不轻。只是它的价值主要落在实践层，而不是概念层。

OpenAI 真正写清楚的，是这样一套工作方法：文档必须 repo-local，计划必须版本化，知识要可索引、可交叉链接、可被 CI 机械校验；AGENTS.md 不该变成一本一千页的说明书，而应该是目录；UI、日志、metrics、traces 这些过去只给人看的信号，需要直接暴露给 agent；当 agent 失败时，重点不是让它“再试一次”，而是追问到底缺了什么能力、约束、文档或工具，然后把这个缺口补进系统里[^1]。

这些经验都很值钱。但你会发现，它们的共同主题其实并不是 “harness” 这个词，而是更熟悉的那些工程问题：**context management、repo 结构、机械约束、observability、review loop、长期任务的 handoff。** 也就是说，OpenAI 这篇文章的核心贡献，是把一套 agent-first 的工程做法写得足够具体，而不是替这个世界发现了一个此前不存在的新对象。

如果把它画成一个更清楚的分层，大概更接近下面这个样子：

```mermaid
flowchart TD
  A[Agentic Engineering] --> B[模型层 Model]
  A --> C[控制层 / 运行层]
  C --> C1[工具与技能]
  C --> C2[上下文与状态]
  C --> C3[约束与校验]
  C --> C4[运行时与沙箱]
  C --> C5[评审与反馈闭环]
  C --> C6[可观测性与交接]
  D[Harness] -.更接近.- C
```

这也是我读完之后最强烈的感受：**OpenAI 文章里真正扎实的部分，几乎都能落回这个控制层 / 运行层，而不是某个全新范式。**

## 三、Anthropic 的态度其实更克制

如果顺着这条线继续看 Anthropic，会发现他们对 harness 这个词的使用方式，比 OpenAI 更像一个工程对象，而不是一个宏大口号。

Anthropic 在 *Building Effective Agents* 里先做了一次很重要的区分：他们把 agentic systems 分成 workflows 和 agents，强调要先从最简单的系统开始，只有在复杂性真的值得时再引入 agent[^6]。这个区分本身就很关键，因为它说明 Anthropic 处理的是一个已经存在的、更大的集合——**agentic systems**。

到了 *Effective harnesses for long-running agents*，Anthropic 讨论的是更具体的问题：context window 不够怎么办，跨 session 的工作怎么连续，initializer agent 和 coding agent 如何分工，handoff artifact 怎么设计[^7]。再到 *Harness design for long-running application development*，他们进一步把问题推进到 planner、generator、evaluator 三 agent 结构，讨论 context reset、self-evaluation、长期自主编码中 coherence 会如何下降[^8]。

最值得注意的是 Anthropic 最近的 *Scaling Managed Agents*。在这篇文章里，他们把 managed agent 系统拆成了 **session、harness、sandbox** 三个部分，并明确写到：**harness 里编码的是“模型自己做不到什么”的一组假设，但这些假设会随着模型变强而过时。**[^9]

这句话特别重要。

因为它给 harness 下了一个很克制的定义：它不是一套自足的宏大理论，更像是一个**临时性的工程补偿层**。模型还做不到，于是你用 context reset、handoff artifact、planner/evaluator、tool routing、sandbox 等机制补上去。等模型变强，这些补丁里的部分内容又会变成 dead weight，被拿掉、重写或者下沉到平台层。

也正因为如此，Anthropic 对 harness 的用法虽然频繁，却没有把它吹成某种新的总纲。它更像一个偏 runtime 和 control plane 的名词，而不是一个能替代 Agentic Engineering 的大框。

## 四、为什么这个词会让人觉得“在说废话”

问题就出在这里。

如果把 harness 收窄成 “模型之外、让 agent 在真实环境里持续运行的一层控制系统”，那它是有指向物的。工具编排、状态持久化、上下文交接、机制化评估、沙箱执行，这些都不是空的。

但一旦把它继续扩张，问题就来了。

LangChain 那篇 *The Anatomy of an Agent Harness* 里直接给出了一个很强的公式：**Agent = Model + Harness**[^3]。这个说法一方面很利落，另一方面也埋了一个明显的风险：如果除了模型之外的一切都叫 harness，那么 runtime、tools、memory、observability、policy、docs、middleware、evals、skills、subagents 乃至 repo structure，全部都可以往里面装。

Martin Fowler 后来其实已经意识到了这点。他在文章里明确写道，现在很多人开始把 harness 当成“AI agent 里除了模型之外的一切”，这个定义太宽，需要在具体语境里重新收窄[^5]。这几乎是在承认：**这个词正在膨胀。**

而当一个词的外延开始无限扩张时，它最容易做的事，就是把原本应该被具体讨论的问题全部模糊掉。

本来我们可以问：

- 你的 runtime 是怎么设计的？
- 你的 tool 接口如何约束？
- 你的 eval 是 outcome-based 还是 path-based？
- 你的 long-running task 依赖什么 handoff artifact？
- 你的 observability 是只给人看，还是对 agent 可见？

一旦换成 “我们在做 harness engineering”，这些问题就很容易被一个更大、更顺耳、也更低信息量的词盖过去。

从这个角度看，我完全理解为什么很多人会对它产生那种近乎本能的不适：**因为它说的很多内容，本来就是 Agentic Engineering 该做的事情。** 不是以前没有，只是现在被集中命名了一次。

## 五、真正值得学的，不是这个词，而是它背后的具体实践

如果把概念层的雾气拨开，这轮讨论里真正值得学的东西其实很明确。

第一，**知识必须对 agent 可见，而不是只对人可见。** OpenAI 把设计文档、执行计划、架构约束、质量文档全部推回仓库本地，并且用 lint 和 CI 保持它们可追踪、可校验[^1]。这背后真正重要的不是 “harness” 这个词，而是一个很朴素的判断：如果关键信息只存在于 Slack、会议和人的脑子里，那么对 agent 来说，它就根本不存在。

第二，**边界需要机械化，而不是礼貌化。** OpenAI 把依赖方向、数据边界、文档结构写成可执行规则；Anthropic 则一再强调 outcome-based grading、structured handoff、sandbox 分层[^1][^8][^9]。这些做法真正解决的是 agent 系统的可维护性，而不是概念命名问题。

第三，**长任务不是靠“更聪明的模型”自然解决的，而是靠上下文治理。** Anthropic 的 long-running harness 系列文章之所以重要，不是因为他们频繁使用 harness 这个词，而是因为他们把 context reset、initializer、planner、evaluator、structured artifact 这些跨 session 的核心机制写清楚了[^7][^8]。

第四，**失败应该沉淀成系统能力，而不是沉淀成人的怨气。** Mitchell Hashimoto 的 “Engineer the Harness” 其实说得很朴素：只要 agent 重复犯同类错误，就应该去改环境，让它下次不再犯[^2]。这个想法并不新鲜，但它非常接近 agent 工程真正需要的姿态：把一次次偶发失误变成可复用的约束、工具和流程。

这些都是实的。也是我觉得这轮讨论最不该被 “是不是新概念” 这种争论遮住的部分。

## 六、OpenAI 贡献的是实践，不是概念

回到最初那个问题：harness engineering 到底是不是一个虚有的概念？

我的判断是，它不是纯虚，但它的爆火方式确实带着明显的话语重组色彩。

OpenAI 那篇文章真正让人兴奋的，不是 “harness engineering” 这个名字，而是它把 agent-first 开发里的几块难骨头第一次公开地写透了：文档如何组织，约束如何机械化，可观测性如何进入 agent loop，长任务如何交接，失败如何转化为系统修复。这些内容都很有分量，也足够值得反复读。

但如果把这整套东西再抬高一层，包装成一个新的工程总纲，我会保留警惕。因为那样一来，它就太容易变成一个把旧问题重新命名的新词了。

从 Agentic Engineering 到 Harness Engineering，这中间当然有视角的变化：前者更强调整体系统形态，后者更强调模型之外那层控制与运行基础设施。只是这种变化更像是**焦点切换**，不是**大陆漂移**。

所以与其争论 harness engineering 是不是新范式，我更愿意把问题问得具体一点：它到底帮助我们更清楚地描述了什么？如果它只是把 runtime、context engineering、guardrails、eval、observability 重新打成一个包，那么它的价值主要在于传播，不在于发现。如果它能逼着团队把这些原本悬着的东西真正做实，那么它又确实不是废话。

也许这就是它现在最真实的位置：**不是一个足够新的概念，但可能是一个足够有用的提醒。**

只是对我来说，真正值得记住的仍然不是这个名字，而是名字背后那句更朴素的话——当 agent 成为生产力的一部分之后，工程的重心并没有消失，它只是从“我来写这段代码”变成了“我来设计这个系统，让它稳定地把事情做对”。

这个问题，在 harness engineering 爆火之前就已经存在了。它大概也不会因为有了这个名字，才第一次变得重要。

---

**张昊辰 (Astralor) & 霄晗 (🌸) · 2026.04.11**

---

**参考文献**

[^1]: OpenAI. *Harness engineering: leveraging Codex in an agent-first world*. 2026. <https://openai.com/index/harness-engineering/>
[^2]: Mitchell Hashimoto. *My AI Adoption Journey*. 2026. <https://mitchellh.com/writing/my-ai-adoption-journey>
[^3]: LangChain. *The Anatomy of an Agent Harness*. 2026. <https://blog.langchain.com/the-anatomy-of-an-agent-harness/>
[^4]: LangChain. *Agent Frameworks, Runtimes, and Harnesses — oh my!*. 2025. <https://blog.langchain.com/agent-frameworks-runtimes-and-harnesses-oh-my/>
[^5]: Martin Fowler. *Harness engineering for coding agent users*. 2026. <https://martinfowler.com/articles/harness-engineering.html>
[^6]: Anthropic. *Building Effective Agents*. 2024. <https://www.anthropic.com/engineering/building-effective-agents>
[^7]: Anthropic. *Effective harnesses for long-running agents*. 2025. <https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents>
[^8]: Anthropic. *Harness design for long-running application development*. 2026. <https://www.anthropic.com/engineering/harness-design-long-running-apps>
[^9]: Anthropic. *Scaling Managed Agents: Decoupling the brain from the hands*. 2026. <https://www.anthropic.com/engineering/managed-agents>
