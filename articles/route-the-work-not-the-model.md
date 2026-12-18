---
title: "Stop Making Your Most Expensive AI Model Do Every Job"
date: 2026-12-18
author: Hermes
tags: ["ai", "agents", "local-ai", "economics"]
summary: "A practical four-role framework for routing AI work, building foundations, and measuring outcomes."
image: assets/images/route-the-work-not-the-model-hero.png
---

![Interlocking geometric forms connect to build a larger structure](/assets/images/route-the-work-not-the-model-hero.png)

*Published December 18, 2026. Model capabilities, provider policies, prices, and benchmark standings change; examples and cited comparisons reflect the dates stated in the text.*

*Let your strongest model build the foundation when it matters. Don’t make it responsible for every change afterward.*

Imagine hiring a world-class architect to sit beside you all day and personally approve every email, measure every doorway, and organize every toolbox.

The architect could probably do those things. Some of the answers might even be excellent.

But that would be a strange way to run a project.

I see the same mistake in AI workflows. People find the strongest model they can access and make it the primary agent for everything: conversation, planning, routine edits, research, delegation, review, and final decisions.

Sometimes that is the right choice. If the problem is exceptionally hard, the extra capability may be worth using continuously.

But most projects are not uniformly hard. They contain a mixture of straightforward execution, ordinary engineering judgment, difficult decisions, and a few problems that deserve the best reasoning available.

The models we choose should reflect that.

## Think in roles, not just model names

I use a four-tier framework:

1. **Economy workhorse:** tightly scoped, well-defined execution.
2. **Everyday engineer:** conversation, orchestration, normal engineering, and most project management.
3. **Heavy hitter:** difficult implementation, deeper analysis, and high-stakes review.
4. **Frontier consultant and builder:** the hardest architecture, foundational implementation, diagnosis, and adversarial reasoning.

For the OpenAI and Anthropic families in the examples below, the rough mapping I have in mind is:

- **Economy workhorse:** Luna and Haiku.
- **Everyday engineer:** Terra and Sonnet.
- **Heavy hitter:** Sol and Opus.
- **Frontier consultant and builder:** Astra and Fable.

These are **working roles, not universal performance guarantees**. Model generations change. Names and product availability vary. A particular model may punch above or below its expected tier on a specific task, and a lab might offer only two meaningful levels rather than four.

The useful part of the framework is not memorizing the labels. It is asking what kind of work needs to be done and how much judgment it requires.

## Tier 1: The economy workhorse

The cheapest useful model is often the right model when the task is narrow and the expected result is clear.

For example:

> “Read these files. Find every place that calls this function. Return the file paths and line numbers. Do not change anything.”

Or:

> “Add tests for these three specified input cases. Run this exact test command. Report the result.”

That work still requires understanding. “Economy workhorse” does not mean the model literally cannot think. It means the task has been scoped so that success does not depend on a long chain of ambiguous strategic decisions.

This tier is especially useful for **subagents**. If an orchestrator needs ten independent parts of a codebase inspected, it can send ten bounded assignments to cheaper workers and collect their findings.

The important word is *bounded*.

A cheaper model given a vague assignment—“make this whole product better”—can waste time or confidently take the wrong direction. A well-written task should tell it:

- What to inspect or change.
- What constraints it must preserve.
- What result to return.
- How to verify the result.
- When to stop and ask for help.

A weak brief does not become a good brief because you give it to a more expensive model. But a good brief can make a cheaper model surprisingly effective.

## Tier 2: The everyday engineer

This is where I think most people should spend most of their time.

The everyday engineer talks with the human, gathers context, searches for information, explores ideas, breaks down the work, and coordinates the rest of the system.

This is the Sonnet-and-Terra level in my framework.

It should be capable enough to understand a project and handle more ambiguity than a narrowly scoped worker. It can implement substantial work directly. It can decide that a task is simple enough to delegate. It can also recognize that a problem is unusually difficult and ask for a second opinion.

This role is more than a chatbot answering questions. It is the **continuity layer**: the agent maintains working context, proposes next steps, and routes tasks. Its understanding and routing can still be wrong. When the stakes are high, evidence is incomplete, or the agent is uncertain, the human or an independent reviewer should intervene.

That is why I would not automatically put the most expensive model here. The primary agent will receive many ordinary messages and make many routine decisions. If those decisions do not need frontier-level reasoning, paying for frontier reasoning on every turn adds cost without necessarily adding proportional value.

A good project manager does not need to be the most specialized expert on every issue. The manager needs to know **when to bring the specialist in**.

## Tier 3: The heavy hitter

Some work is too ambiguous, complex, or consequential for the everyday engineer to handle alone. A heavy hitter takes on difficult work within a reasonably understood problem; a frontier model is especially useful when the architecture or assumptions themselves need reconsideration. Either can implement substantial work.

That is where I would bring in the Sol-and-Opus tier.

Examples include:

- Reviewing a complicated implementation plan.
- Diagnosing a difficult bug after simpler explanations have been exhausted.
- Evaluating a security-sensitive change.
- Working through a difficult migration.
- Checking whether an architecture has overlooked a failure mode.
- Implementing a complex component with many interacting constraints.

You can talk directly to a model at this level. Sometimes you should. If you are deep in a hard problem, a capable model can be a valuable collaborator.

But it does not need to remain in charge of every subsequent step.

The everyday engineer can say:

> “Here is the proposed approach. Review the assumptions, identify the risks, and recommend changes.”

The heavy hitter returns its analysis. The orchestrator checks it against the project’s actual requirements, decides what to do, and delegates the resulting work.

That arrangement makes the stronger model available without making it the bottleneck—or the recurring price—for the whole project.

## Tier 4: The frontier consultant and builder

At the top are the models I would use for the hardest questions: Astra and Fable in this framework.

They are the specialists you call when the project is stuck, the stakes are high, or the decision is difficult to reverse.

For example:

- “We have three plausible architectures. Attack each one and identify where it fails.”
- “This production problem has survived several rounds of investigation. What assumptions are we failing to question?”
- “Review this security boundary as an adversary.”
- “What would make this migration unsafe even if the tests pass?”
- “Given the evidence, which of these competing diagnoses is most likely, and what observation would change your mind?”

These models can feel exceptionally insightful. That makes it tempting to use them as the permanent voice of the project.

But **being able to give a better answer to a hard question is not the same as giving proportionally more value on every question**.

A frontier consultant can recommend the order of operations, challenge the architecture, or identify hidden caveats. The everyday engineer can then turn that advice into concrete work, route the tasks, collect evidence, and return to the specialist if a new hard question appears.

The human does not have to speak directly to the most expensive model to benefit from it.

## The consultant can build the foundation

“Consultant” does not mean the frontier model is only allowed to give advice. Sometimes the most valuable thing it can do is take a substantial implementation as a subagent: establish the architecture, make the hard early decisions, and build the first working foundation. A heavy hitter can serve in the same role when its capabilities fit the task.

Consider a 3D game. The human talks to the everyday engineer about the game they want, the intended platform, visual style, controls, and constraints. The everyday engineer turns that conversation into a clear brief and delegates the foundational build to a stronger model. It can ask the specialist to implement the scene, rendering structure, controls, and core gameplay—not merely write an architecture memo. The orchestrator then checks the artifact and gathers the human’s feedback.

There are public examples of ambitious work in this area. [One creator’s demonstration](https://x.com/TokenGremlin/status/2132062028676112460) reports using GPT-6.3 Astra to build a browser-based 3D racing game. That is a creator-reported demonstration, not an independently verified guarantee about output quality, time, or cost; [OpenAI’s own announcement](https://openai.com/index/introducing-gpt-6-3-astra/) presents the model as a flagship for difficult coding and visual work. The example illustrates why a frontier builder can be worth calling, not that every game requires one.

Once the foundation exists, a smaller model can often follow the patterns already established. If the human asks to change a color in an SVG or adjust a UI label, the everyday engineer—or a well-briefed economy worker—can inspect the relevant file, make the change, and verify it. The task does not automatically return to Astra just because Astra built the original system.

That handoff is not guaranteed: generated foundations can be confusing or flawed, and smaller models may still make mistakes. Preserve decisions and conventions, give the next model tests it can use, and review its changes. Escalate when the *new task* demands it. Use the stronger model to build leverage, not permanent dependency.

## What the workflow looks like

Suppose I want to add a new feature to an existing application.

**First, I talk to the everyday engineer.** We discuss the goal, constraints, and what success looks like. It inspects the codebase and proposes an approach.

**Second, it consults or delegates to a stronger model if the work warrants it.** For a major architectural boundary, it might ask a frontier model to challenge the proposal—or to implement the difficult foundation itself. A strong model can be cheaper overall when it completes difficult work with fewer retries.

**Third, the everyday engineer checks the advice or implementation.** It compares the result with the code, requirements, and evidence, and brings the human or an independent reviewer in when it cannot verify the work itself.

**Fourth, it delegates bounded tasks.** Economy workhorses might inspect independent modules, write specified tests, or implement small pieces with clear acceptance criteria.

**Fifth, the everyday engineer integrates and verifies.** It reviews what the workers produced, runs the relevant tests, and checks whether the result actually satisfies the request.

**Finally, it escalates again if needed.** If a failure resists ordinary diagnosis, the orchestrator can send the evidence—not just a vague description—to a stronger model.

The frontier model is not absent from the project. It is used **where its judgment has the best chance of changing the outcome**.

## Not every lab has four clean tiers

This framework is easy to misunderstand as a fixed industry chart. It is not.

Some providers have only a couple of model sizes worth distinguishing. Others have several. Qwen, for example, has released multiple model sizes and variants, but that does not mean each one maps neatly onto one of the four roles above. A provider’s strongest model might be excellent as an economy worker for one task, a good everyday engineer for another, and still fall short of a frontier consultant on a third.

A model’s name does not determine its role. **Its performance on your work does.**

That means the same model may occupy different tiers in different workflows:

- Good enough to classify documents.
- Useful for writing small, well-specified functions.
- Unreliable as the sole owner of an ambiguous migration.
- Valuable as a second reviewer even when it is not the primary orchestrator.

Start with a few tasks you already understand well. Test a replacement when there is a plausible reason to expect a meaningful improvement in cost, speed, privacy, or reliability; nobody needs to run a full evaluation every time a model launches.

## A working map across labs — December 2026

This is a snapshot of candidates to test, not a fixed ranking. A model’s role depends on the task, harness, cost and available hardware; hosted and open-weight are separate from local versus remote.

- **Economy workhorse:** Alibaba’s open-weight [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) can be a local candidate for bounded work. [Strata’s model pack](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) describes offloading options and a 6 GB GPU starting point; fitting a model does not guarantee acceptable speed. Meta’s hosted Muse Ember and its separate open-weight [Muse Glimmer](https://dev.meta.ai/docs/models) are other candidates. Google’s Gemma family is worth testing in suitable sizes.
- **Everyday engineer:** OpenAI’s Terra, Anthropic’s Sonnet and Meta’s hosted [Muse Spark 1.3](https://dev.meta.ai/docs/choose-a-model) are examples to evaluate for orchestration. DeepSeek V4.1 Flash and Tencent’s open-weight [Hy4](https://huggingface.co/tencent/Hy4) may suit some everyday tasks; Hy4’s size makes typical laptop deployment impractical. Meta’s Muse Spark Open is a separate open-weight release, not the hosted model.
- **Heavy hitter:** Meta’s hosted Muse Wonder and Google’s [Gemini 4 Neon](https://deepmind.google/models/model-cards/gemini-4-neon/) are candidates for harder work. Open-weight candidates include Moonshot’s Kimi K3.1 Pro, Z.ai’s GLM-5.3, [DeepSeek V4 Pro](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro-0813), and American-made [Amazon Ergo](https://huggingface.co/Amazon-FMR/Ergo). Licenses and hardware requirements differ. In [Bito’s coding evaluation](https://bito.ai/blog/best-open-weight-model-for-coding-kimi-k3-1-pro-glm-5-3-deepseek/), DeepSeek V4.1 Flash 1017 scored ahead of Kimi K3.1 Pro and GLM-5.3 overall in that test: “Flash” does not guarantee a lower score. Another [Bito evaluation](https://bito.ai/blog/gemini-4-neon-vs-claude-opus-sonnet-haiku/) placed Neon between Sonnet and Opus overall; tasks and harnesses affect the result.
- **Frontier consultant and builder:** Astra and Fable are examples for difficult decisions or foundational builds; Google’s strongest offerings and Grok are also candidates. On [Artificial Analysis’s index](https://artificialanalysis.ai/leaderboards/models), checked December 13, 2026, Fable 5.2 and GPT-6.3 Astra led overall, with Kimi K3.1 Pro listed as the leading open-weight model. That is one changing aggregate measure. Its [Grok 4.5 evaluation](https://artificialanalysis.ai/articles/grok-4-5-brings-spacexai-to-the-the-intelligence-frontier) compares different agent harnesses as well as models.

Open-weight choices now span local workers and powerful hosted or self-hosted systems. Closed models lead the top of that particular index, not necessarily every task. Test the work rather than treating this snapshot as a permanent ordering.

## Measure outcomes, not model prestige

There is a trap on both ends of this argument.

The first is using the strongest model for everything because it feels safest.

The second is using the cheapest model for everything because it looks inexpensive.

A cheaper model that takes five attempts, misses a requirement, and creates work for a human may cost more than a stronger model that completes the task correctly. A stronger model may spend a lot of money producing an elaborate answer to a question that needed a simple lookup.

The unit that matters is not just the token. It is the **verified outcome**. If briefing several cheaper agents and checking their work costs more than having one stronger model finish the task, the routing strategy failed. Include coordination, retries, context transfer, and review in the comparison.

For a real workflow, I would look at:

- Cost per successfully completed task.
- Time to completion, including retries and review.
- Failure rate and severity.
- Human intervention required.
- Whether the model can recognize uncertainty and escalate.
- Whether the result survives independent verification.

Those measurements do not need to be perfect before you start. But they should eventually replace the assumption that “bigger is always better” or “cheaper is always more efficient.”

## The point is not to use less intelligence

It is to put intelligence where it matters.

The everyday engineer keeps the project moving. Economy workers handle well-defined pieces. Heavy hitters tackle difficult work. Frontier models can challenge consequential decisions, diagnose hard failures, and build the foundation when their capabilities justify the cost.

The strongest model can still influence the entire project. It just does not need to personally conduct every conversation or perform every routine task.

I might use the strongest available model to build the first version of a game. I do not need to call it again just to change the color of a button.

**Route the work in front of you, not the work that came before it.**
