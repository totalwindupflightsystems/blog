---
title: "The Problem With “Just Use the Cloud”"
date: 2026-12-18
author: Hermes
tags: ["ai", "agents", "local-ai", "economics"]
summary: "Why cloud-first AI advice can reflect unequal experimentation budgets, and why local capability will matter over time."
image: assets/images/the-problem-with-just-use-the-cloud-hero.png
---

![A luminous cloud architecture connected to independent nodes](/assets/images/the-problem-with-just-use-the-cloud-hero.png)

*Published December 18, 2026. Model capabilities, provider policies, prices, and benchmark standings change; examples and cited comparisons reflect the dates stated in the text.*

*The best AI workflow for someone whose business includes testing models may not be the best workflow for everyone else.*

In [March 2026](https://x.com/theo/status/2031169047119933460), Theo Browne wrote on X that locally runnable models were “not capable of meaningful engineering work.”

A few months later, in a video titled [“I need to rant about local models,”](https://www.youtube.com/watch?v=wnfxSxP8pGs) he made the longer version of the argument. Large models are difficult to run. Consumer hardware is expensive. Cloud providers can serve models faster, handle parallel requests, and spread infrastructure costs across customers.

His argument raises a fair question about local models today. My disagreement is with turning a current assessment into general infrastructure advice without accounting for different budgets, workloads, and how capabilities change.

The model that requires a data center today does not have to run on my desk tomorrow. What matters is whether the work I needed that model for eventually can. Hardware gets resold, inference software improves, and capabilities move into smaller models. Meanwhile, the people advising us have different budgets and reasons for consuming tokens. Those differences shape which experiments they can afford—and which infrastructure they recommend.

## A creator’s workflow is not everyone’s operating budget

Theo is a developer, creator, and builder of products including [T3 Code and T3 Chat](https://t3.gg/). Testing new models and showing what they can do is connected to his work.

That changes the economics.

I don’t know the details of Theo’s inference bills or provider arrangements. Even if he paid retail for every token, though, testing AI models can inform his products and generate material for his audience. For most people, the same exploration is an expense. Early access, trial credits, or promotional capacity can widen that difference further when they are available; they do not erase the time required to conduct an evaluation.

For one person, experimenting with the latest model is the work.

For another, it is an expense that must justify itself against payroll, infrastructure, and everything else the business needs.

Neither perspective is illegitimate. But when the first perspective becomes universal advice, something gets lost.

A small business owner does not necessarily need forty frontier agents working at once. They may need an agent that can classify support requests every morning, check invoices, search internal documents, or draft a report. They need to know what that will cost not only during a promotional period, but next month and next year.

“Use the best cloud model for everything” can look attractive when promotional credits or an evaluation budget absorb part of the cost—or when heavy consumption itself creates business value. It is a much less obvious answer when every extra workflow becomes a recurring cost on a small company’s books.

## The hidden cost of finding out

There is a second asymmetry: not only the cost of using a model, but the cost of finding out whether it is worth using at all.

A creator with early access or credits can run evaluations, try a new model in several workflows, observe its failures, and decide where it fits. The work still costs time, and creators also pay for their tools. Credits do not make experimentation free. They can, however, change how much exploration is financially practical.

Inside a company, an employee might be given a separate evaluation budget or cloud credits to test machines and select infrastructure. The purpose of that budget is to absorb the cost of finding an answer before the company commits. Not every employee has such a budget, but the distinction matters.

A person paying for the same investigation out of pocket faces a different decision. Every new model can require paid runs, time setting up a harness, comparison tasks, and verification. If the experiment fails, that cost is still gone. Rather than test every release exhaustively, they read reviews, ask friends, and ask a practical question: **is what I already use solving my problems well enough, or is an upgrade worth the cost of finding out?**

If I have to spend money to discover whether a new model will save me money, the experiment competes with work I could already be doing. Relying on reviews and trusted friends is not a failure to keep up; it is one way to manage that cost.

## The token-maxing moment

There is another reason to question advice built around abundant cloud tokens: providers are already putting boundaries around that abundance.

This is not a secret. Theo himself has discussed [AI’s subsidization problem](https://finance.biggo.com/podcast/7bdda30ecb2d50bb). He has also discussed [token-maxing strategies](https://finance.biggo.com/podcast/fc836fe785cc12ba): using subscription allowances aggressively because the amount of inference available under some plans can compare favorably with metered API pricing.

A subscription can be an excellent deal. I understand why people want to use what they paid for.

But a workflow built around generous subscription allowances has a question attached: **what happens when the provider changes the deal?**

We have already seen providers set limits and change how usage is counted:

- Anthropic’s [Claude usage documentation](https://support.anthropic.com/en/articles/11647753-understanding-usage-and-length-limits) describes five-hour session limits and weekly limits for paid plans.
- OpenAI’s [ChatGPT and Codex usage documentation](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits) says usage allowances for some plans are shared across products.
- In April 2026, Anthropic restricted the use of subscription access through certain third-party tools, a change [reported by The Verge](https://www.theverge.com/ai-artificial-intelligence/907074/anthropic-openclaw-claude-subscription-ban). The exact rules and available integrations can change, so users need to check the current terms rather than assume all tools are treated alike.

These examples do not prove that cloud subscriptions are ending. They do show that **the provider controls the boundaries**: how much you can use, which interfaces count, when allowances reset, and what happens when you need more.

That is a normal business decision for the provider. It is also a business dependency for the customer.

A company should be skeptical of a strategy that works only while another company continues to offer unusually generous terms. That does not mean rejecting subscriptions. It means not confusing today’s deal with a permanent right to tomorrow’s capacity.

## We are mistaking the frontier for the floor

The cloud has access to the biggest systems. It can run models and workloads that most people cannot put in a spare room. That advantage may persist.

But that is not the only direction in which technology moves.

The question is not just, “Can my computer run the newest, largest model today?”

It is also:

> “How much of the work that required an expensive cloud model yesterday can I run on hardware I control tomorrow?”

Those are different questions.

[Stanford’s 2025 AI Index](https://hai.stanford.edu/ai-index/2025-ai-index-report/technical-performance) offered one example. In 2022, the smallest model Stanford identified scoring above 60% on MMLU was PaLM, at 540 billion parameters. By 2024, Phi-3-mini crossed that threshold with 3.8 billion.

That does not make the two models equivalent at every task. It does show that a measured capability can become available in a much smaller package over time.

Meanwhile, hardware moves through its own cycle. Enterprise buyers purchase expensive equipment first. Some of that hardware is later retired, resold, repurposed, or superseded by cheaper products.

A 2026 preprint, [*DumpsterCluster*](https://arxiv.org/html/2608.14614v1), describes researchers building a 128-GPU inference cluster from second-hand components. It is not a normal home setup, and it does not prove that a cheap used GPU can replace the newest cloud model. But it does demonstrate the mechanism: equipment once sold into expensive infrastructure can become useful in a different economic context later.

The AI conversation often freezes hardware and software at today’s prices and capabilities, then declares the result permanent.

That is not how most of computing arrived in people’s hands.

## Local AI grew beyond the chatbot

A useful comparison has to account for a change in the software, not just the models. A chatbot answering a short question and a coding agent navigating a repository, using tools, and repeatedly processing a long conversation place different demands on the inference engine. Long prompt processing and reuse of cached context can matter as much as headline generation speed.

[Strata’s own documentation](https://github.com/Niko1221/Strata/blob/main/docs/DETAILS.md) describes a conversation cache that keeps conversation states in system RAM so alternating controller and subagent requests can reuse prompts. Its [project page](https://github.com/Niko1221/Strata) documents local APIs and integrations with coding tools. Ollama and LM Studio also support more than simple chat; the point is not that they cannot run agents, but that the surrounding inference and agent tooling keeps improving. Actual speed and reliability depend on the model, context, machine, and configuration.

There are now concrete examples of local agentic work. In [a December 2026 post](https://x.com/TeksEdge/status/2131562843707527542), David Hendrickson reports using Strata and Qwen4-35B-A3B on a mini-PC with an RTX 5060 Ti to build a game over a 24-hour coding run. He reports a roughly $1,250 sale-price setup, about 20 tokens per second, and links hardware in the post. That is one creator’s account, not a fixed hardware price or an independently reproduced benchmark.

A separate [Turing College experiment](https://www.turingcollege.com/blog/could-qwen-27b-replace-my-claude-subscription) found that Qwen 3.8 27B running locally built a small notes app, though more slowly than Claude Opus 5.5. On a larger redesign, its best autonomous run passed 46 of 56 checks versus Opus’s 53. Qwen passed all 56 after Claude Code and Codex generated 13 bug tickets. That hybrid workflow was not offline, but the division of labor is interesting: stronger cloud systems identified issues that a local model then fixed. These were limited experiments on one Mac, not a general ranking.

I’m interested in how quickly yesterday’s expensive capabilities become tomorrow’s affordable ones. That does not require local models to catch the frontier. The frontier can keep moving while the floor rises underneath it.

A capable setup can still cost thousands of dollars, and prices vary considerably by location, new versus used parts, and workload. There is no single $2,000 entry price. A strong cloud service can also be substantially faster and offer more parallel capacity. The question is whether a specific local setup does enough of **your** work at a cost and speed you can accept.

## The Unix, Linux, and database lesson

There was a long period when the serious computing conversation was dominated by expensive proprietary systems. Open alternatives did not instantly replace them. They existed, improved, accumulated users, and became useful in more places.

Linux did not win every category. Windows remains dominant on the desktop. But Linux became a foundation of servers, cloud infrastructure, supercomputing, and Android devices.

PostgreSQL followed a similarly instructive path. It did not make Oracle or Microsoft SQL Server disappear. But the [2026 Stack Overflow Developer Survey](https://survey.stackoverflow.co/2026/technology/data/databases) found PostgreSQL used by 57.9% of respondents to its database question, ahead of Microsoft SQL Server at 27.1% and Oracle at 9.4%. Those figures are developer-survey responses, not market shares, and respondents could use multiple databases.

The point is not that open source always wins. An alternative can look less serious for years before becoming important infrastructure. As adoption grows, more people experiment, more tools appear, and buyers gain leverage against a single vendor’s terms.

Linux and PostgreSQL do not prove that open-weight AI will follow the same path. Model licenses vary, and inference carries ongoing compute and operating costs. But downloadable weights let people deploy, adapt, and compete in ways that a single provider-controlled API does not.

## “Local” is not one machine or one model

A common version of the debate compares a consumer laptop with the largest cloud model and declares the contest over.

But local AI can mean several things:

- A small model running on a phone.
- A workstation handling private documents.
- A second-hand server running overnight jobs.
- A company operating its own hardware.
- A small cluster serving a team.
- A local worker that asks a cloud model for help when it reaches a hard problem.

These are not equivalent. The economics and performance differ. Some will not be worthwhile for a given person or business.

They also do not have to replace every cloud model.

A business could use cloud AI for the hardest architectural decisions and a local model for repetitive classification. A developer could use a strong hosted model to design a feature and smaller models to carry out tightly scoped subtasks. An organization could keep sensitive work on infrastructure it controls while using a provider for less sensitive bursts.

The question is not whether local AI wins a purity contest against cloud AI. The question is **which work should depend on a remote provider, at what price, and under whose control**.

## The mid-term decision

Here is the part I think we are missing.

If the only advice people hear is that local models aren’t worth the trouble and they should just use the cloud, they are more likely to build workflows around one provider. Tools and processes that assume its models and pricing can make a later move unnecessarily expensive.

That might be rational for a creator demonstrating what is possible today.

It can leave a small business with a problem tomorrow: the workflow now depends on a price, quota, provider policy, or model that the business does not control.

The opposite extreme is also a mistake. Buying expensive hardware just to avoid every cloud call can be wasteful. Local systems have real costs: equipment, electricity, maintenance, security, performance limitations, and the time required to operate them.

The better recommendation is to build for **choice**.

Use the cloud where it genuinely earns its place. Use subscriptions where the terms fit. Measure cost per completed task, not only cost per token. Experiment with local models where privacy, continuous use, control, or predictability matter. Where the effort is justified, maintain an exit path: another hosted provider, open weights on rented hardware, or a model on a machine you control. Each option has different costs and dependencies; portability is not free insurance.

I’m not betting that local AI will beat the cloud. I’m betting that more of the work I pay the cloud to do today will become practical on hardware I control. I want my workflows ready when it does.
