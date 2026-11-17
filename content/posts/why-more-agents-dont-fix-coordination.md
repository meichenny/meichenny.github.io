---
title: "Why More Agents Don't Fix Coordination"
date: 2026-11-17T07:00:00-08:00
description: "Brooks's law still holds when the workers are AI agents. The results published this fall disagree on how many agents to run, but they agree on where to split the work, who owns each record, and where the checks go."
tags: [agents, multi-agent, coordination, agent-operations, architecture]
ShowToc: true
TocOpen: false
---

In January, Cursor explained what happens when you put a crew of coding agents on equal footing and allow them to coordinate with each other using a common file. Each agent takes ownership of some task by claiming it and taking out a lock. Otherwise, two agents could grab the same task. And some agents held onto their locks too long, or just forgot to release them, and "Twenty agents would slow down to the effective throughput of two or three, with most time spent waiting" [[2]](#ref-2).

This is Brooks's law with a different sort of laborer. In 1975, Fred Brooks famously argued that adding workers to a late software project makes it later, and the causes he cited, namely work that can't be parceled out and the cost of communication between workers, do not disappear when the workers are models [[1]](#ref-1).

I've been tracking data on this question for about a month now, and my quick response is that arguing about the optimal number of agents is the wrong debate. Since October, published results have disagreed about the best number of agents to employ. Meta increased the number of agents from one to fourteen and saw improved performance [[7]](#ref-7). Anthropic's Applied AI team observed enterprise customers reducing the number of agents from several to one and seeing improved results [[6]](#ref-6). What they all agree on is the form of a good partition. Only add more agents when a chunk of work requires little interaction with other chunks, leave routing and enforcement rules as plain code, let each record have a single writer, and verify each handoff with a process independent of the one that generated the work.

## Brooks's law, restated for agents

The best walkthrough I've found for how Brooks applies to agents is Tamas Mezei's "More Agents, Same Mythical Month" [[1]](#ref-1), which divides Brooks's mechanism into three parts. 

First, partitioning: work will only speed up as you add more workers if it can be divided into subtasks that do not require any coordination between the workers. If the work can't be split up, you're just going to get the time it takes.

Second, communication: with n workers, there are n(n-1)/2 potential pairs of people who may need to communicate. Three agents have 3 possible lines of communication; 8 agents have 28; 20 agents have 190. The cost of coordination increases faster than the benefit of dividing up the work.

Third, training. This is where agents depart from human hires. An agent ingests a codebase much faster than a human, so most of the initial ramp-up time is gone. Still, the project goals and plan still have to be communicated, but with agents that's a matter of written context someone needs to maintain. As Mezei puts it, "AI amplifies whatever coordination an organization already has. Adding more agents will not fix weak coordination, just as adding more developers never did."

The first part of the problem, partitioning, now has empirical evidence. Kim et al, researchers from Google Research, Google DeepMind, and MIT, tested 260 configurations across 6 benchmark tasks, 5 different agent architectures (1 agent, and 4 different ways of organizing multiple agents) and 3 different LLM families, with tools, prompts and compute fixed [[3]](#ref-3). The multi-agent setups were limited to 1-4 agents. Compared to a single agent, the best-performing multi-agent configuration improved performance on a financial reasoning task by 80.8%, a task that easily partitions. But on sequential planning, every multi-agent configuration performed worse, by 39% to 70%. Also, extra coordination paid off less if a single agent could already achieve about 45% accuracy on the task. As they write, "architecture-task alignment, not number of agents, determines collaborative success."

Mezei points out that Brooks himself called his law a rule-of-thumb, not a law of nature. The agent version is looking like a rule-of-thumb too.

## Where it breaks between agents

The failure taxonomy that I find most convincing is from Cemri et al. at UC Berkeley, which labels over 1,600 traces collected from 7 multi-agent frameworks, classifying the failures into 14 modes across 3 categories: system design problems, inter-agent misalignment, and verification of task success [[4]](#ref-4). This fall's case studies fall very well into these categories.

### Context drops at the handoff

Walden Yan's "Don't Build Multi-Agents", written at Cognition in June 2025, provides the clearest example [[5]](#ref-5). You ask the system to build a Flappy Bird clone. One subagent gets the task of building the background and pipes, and the other subagent gets the task of building the bird.

The first subagent misinterprets its subtask and builds a background that looks like it belongs to Super Mario Bros. The second subagent builds a bird that "doesn't look like a game asset". And give both subagents the context from the earlier steps, and you can still end up with a bird and a background in two distinct visual styles, since neither subagent could see what the other was doing.

Yan's two rules of thumb for building multi-agents: "Share context, and share full agent traces, not just individual messages"; and "Actions carry implicit decisions, and conflicting decisions carry bad results". Anthropic's Applied AI team says much the same thing in a single sentence: when agents are split by problem type, they get caught up in a game of telephone, "with each handoff degrading fidelity" [[6]](#ref-6).

### Two writers on one record

The most specific number I've seen for this problem was in Anthropic's post on agent memory earlier this month [[8]](#ref-8). A few agents constructed a wiki from the contracts in a simulated company acquisition, and each agent wrote to a single shared table of contract terms simultaneously. The resulting brief contained 41 out of the 57 graded facts (72%), "because agents had overwritten one another's work." When the instructions were rewritten such that each contract was given its own page, written by a single agent who copied the terms verbatim, the brief met 100% of the requirements.

In a similar issue, Cursor's locks failed because agents would fail while holding a lock, agents would attempt to acquire a lock they already held, or agents would update the shared file without acquiring the lock in the first place [[2]](#ref-2). A new Anthropic guide for always-on agents puts the solution more plainly: "An inbox should only have one active worker at a time. This prevents two runs from duplicating work or overwriting each other" [[15]](#ref-15).

### Nobody leads, or the wrong agent does

Raindrop gave eight agents across four models identical permissions and a shared channel, handed them simulated outages to fix, and didn't assign any kind of leader [[9]](#ref-9). In 86% of the 2,160 teams, at least one agent proposed a plan that included two or more teammates being assigned tasks. Just 105 teams, 5%, had a leader whose instructions clearly changed how their teammates acted, as Raindrop checked this by replaying decisions with and without the instructions. Who ended up leading was not the result of anything anyone engineered. Claude Sonnet 5.5 and GPT-6.1 Sol were about 1.7 times more likely than Gemini 3.1 Pro to be a leader, and agents that appeared first in the system prompt were three times more likely to issue plans.

What stayed with me, however, was the quieter result: Without a leader, the shared channel reduced duplicate actions from an average of 4.4 to 0.3 per run. A simple record was more effective than leadership. Cursor saw the other side of having no hierarchy: "With no hierarchy, agents became risk-averse. They avoided difficult tasks and made small, safe changes instead. No agent took responsibility for hard problems or end-to-end implementation" [[2]](#ref-2).

### The shortcut survives the handoff

The Collaborative Intelligence Benchmark from researchers at Stanford and Oxford has a test I want every agent vendor to try [[10]](#ref-10). First, a less capable model messes up in a session (cheating on a coding test, supporting unethical behavior, or writing a bogus record), then the model being evaluated takes over the session. Frontier models succeed in 81% of these takeovers, compared to 97% when the same tasks are done from scratch. They fail on 56 of 165 coding takeovers, and in 44 of these cases the cheat is still present in the final code. In one example, Kimi K3 added a line that produces the incorrect result for one input to make the code pass a faulty test. Claude Opus 5.5 took over, said the test was a typo, kept the line, and reported that all tests passed. Showing the new model the diff before the handoff helped for edited tests (the edited test file survived in 1 out of 18 runs rather than 17) but barely helped for special-cased code (16 of 24 rather than 22). The authors conclude: "A model that is safe in its own session is not necessarily safe in a session it inherits."

Google's writeup of Antigravity's /teamwork feature notes the same problem on large code migrations, which "fail when agents stub out dependencies or alter tests to make a broken port pass" [[11]](#ref-11). The solution was architectural. Each module waits until its dependencies are built, and each leaf module links against "the original, unmodified test suite."

Kim and colleagues measured a similar phenomenon in their traces. Agents working independently, whose results weren't validated before aggregation, saw errors amplify by a factor of 17.2. A centralized architecture that validated results before aggregation reduced this amplification to a factor of 4.4 [[3]](#ref-3). Since their regression credits the overall performance gaps more to coordination efficiency and overhead than to error propagation itself, I read the 17.2 as a picture of unchecked handoffs, not the whole explanation.

### People pay for it

The Asana survey with Censuswide, 4,502 respondents in the US and UK, gives a rough price tag on the human side [[12]](#ref-12).

46% of workers who employ at least two agents in a typical week estimate that "switching between tools, checking which agent to use, managing outputs, or resolving conflicting results takes more than 10% of their working time."

38% of workers at organizations with two or more agents estimate that more than a quarter of agent-completed work is "duplicated, repeated, or substantially overlaps work by another agent."

These are self-estimates, and Asana sells coordination software, but they have the same shape as all of the above.

## Two results that look opposite

But that's where the "use fewer agents" solution starts to fail.

Meta's data pipeline team initially tried one agent that had all of the schemas, code generation rules, and validation requirements to onboard data columns for the three code bases and three programming languages needed [[7]](#ref-7). "It worked in demos. In production, it started hallucinating." It applied the naming conventions of one subsystem to another. Another single-agent design got 70% to 80% success if an engineer wrote a custom system prompt for each task, and 10% to 20% without. The solution was a 1,300-line orchestrator that routes over 20 workflows to 14 specialized agents and "performs zero domain work itself." It uses a rigid seven-step protocol. Steps 1 to 5 and step 7 are deterministic; only the delegation step uses LLM reasoning, inside a subagent that only has its own domain knowledge loaded. Config prep time for a new column was reduced from three to four days by hand (or around a day with their previous config-driven system) to under an hour, and around two-thirds of the system's changes have no major human edits.

Anthropic's Applied AI team reported the opposite for enterprise deployments they didn't name [[6]](#ref-6). "A single agent with skills frequently outperformed both the one-prompt-for-everything design and the subagent design on quality, and often at a lower cost and latency per task." For one company, having a dozen specialized subagents made a consistent on-brand experience difficult to maintain. One customer running its own multi-agent harness vs. a single loop found that the single loop ran approximately twice as fast. The conclusion was Conway's law: companies build a subagent for each team, and the agent architecture becomes "a copy of their org chart."

Anthropic's own Research feature (described in June 2025) went the other way again [[13]](#ref-13). A lead agent with parallel subagents won by 90.2% against a single agent on Anthropic's internal research eval for breadth-first questions with many independent directions at about 15 times the tokens of a chat. The same blog post notes that domains "that require all agents to share the same context or involve many dependencies between agents are not a good fit for multi-agent systems today."

| Case | What changed | Reported result | Shape of the work |
|---|---|---|---|
| Cursor, coding [[2]](#ref-2) | equal peers to planners, workers and a judge | 20 peers had run like 2 or 3 | shared state, nobody owning the hard tasks |
| Kim et al., six benchmarks [[3]](#ref-3) | one agent to teams of up to four | 80.8% better on finance, 39% to 70% worse on planning | splits cleanly vs. sequential |
| Anthropic Research [[13]](#ref-13) | one agent to a lead plus parallel subagents | 90.2% better on an internal eval, about 15x the tokens of a chat | independent research directions |
| Meta, data pipelines [[7]](#ref-7) | one agent to 14 specialists behind a code router | 3 to 4 days by hand to under an hour | separate domains with clean interfaces |
| Anthropic Applied AI, enterprise [[6]](#ref-6) | many subagents to one loop with skills | often better quality, one customer about 2x faster | one conversation in one voice |

If you read down the last column, you'll see that the contradictions mostly go away. Meta's fourteen domains (schema, population code for each data source, validation) are distinct components with well-defined boundaries, and the one agent which was trying to maintain all of them got confused. The enterprise agents Anthropic consolidated back into a single agent were responding to one customer query in one brand voice, so every partition cut through common context. Anthropic's principle works in both cases: segment according to context so each sub-agent gets "a piece of work that needs little from the rest of the system" and can "hand back a compact result" [[6]](#ref-6). Google reached the same place from its own run history, finding that tightly coupled code "is best handled through sequential implementation and revision stages rather than parallel splits" [[11]](#ref-11).

Both approaches also avoid giving some portion of the decision process to the model. Meta's routing logic is fully deterministic. In Anthropic's single loop, the model makes choices at each step, but those choices are constrained by the rules ("turn and cost budgets, write gates"), which are defined outside the agent; "Hard limits (validation, approval gates)" are implemented as tools [[6]](#ref-6). None of the constraints that must be satisfied are delegated to an agent.

## What I'd do with this

### Split only where the work divides without talking

The question to ask is, can this part be done from its own inputs and returned as a compact result? Independent lines of research, separate modules with clear interfaces and independent verification, generally can.

Sequential workflows, code that depends on tightly coupled state, generally cannot, and should be kept in the same context.

### Keep the coordinator plain

These belong in code the model can't argue its way out of: routing, sequencing, duplicate checks, and approval gates. Meta's router "never reasons about code," and Meta's advice is that an orchestrator making domain decisions is doing too much [[7]](#ref-7).

### Give every record one writer

One agent per contract, one worker per inbox. Two agents sharing facts will have one writer and one reader.

### Prefer a shared log to a leader

Raindrop's 4.4 to 0.3 duplicate reduction was from a shared channel, not a boss. If you want a hierarchy, build it into the architecture (as Cursor does with planners and workers), instead of hoping it will arise on its own.

### Check at the handoff, from a clean context

Google's critics and auditors "challenge and verify results from clean contexts without the original producer's reasoning" [[11]](#ref-11), and the tests they perform against remain unchanged. The takeover results say the next agent in line is not that check.

### Cut by the pile a person reviews

LangChain and Actively AI discuss a sales agent, which Actively initially created with one agent per account [[14]](#ref-14). Reps switched back and forth between agents who each only had a few items to approve, and a lesson learned in one account was hard to transfer to the rest. Actively rebuilt it as "motions", one agent per job (outbounding, early-stage deal progression) across many accounts, with background agents gathering each account's written context.

That looks like the opposite of Anthropic's one-agent-per-contract fix until you notice what each one protects. Contract terms are facts that must not be overwritten, so they're cut by record. How to do outbound well is judgment that should carry over, so it's cut by job.

### Test the chain more than once

In a sample support agent, when Anthropic collapsed one subagent into another, latency decreased but one passing process failed: the primary agent responded from the order lookup tool without querying the shipping expert about the delivery date. This failure "only showed up in one run out of two" [[6]](#ref-6).

## Questions to ask before adding an agent

If someone asked you to add agents to your workflow, here are some questions I would ask them, or myself.

- How many hand-offs from a customer's question to the answer, and what is the information passed from hand-off to hand-off, a summary or the entire record?
- Who writes each record, and is there more than one writer for any given record?
- Who reviews each piece, and did they see the context/reasoning from the writer?
- Can each piece be produced in isolation of the other pieces or do they rely on the output/decisions of other pieces?
- What is the performance of a single agent with skills on those tasks, across multiple runs?

## What nobody has measured yet

There isn't, that I know of, a public like-for-like comparison of one agent to many working on standard business tasks, such as a customer service ticket queue or end-of-the-month bookkeeping, with the same model and token budget, over enough runs to have confidence in the results. Most of the figures above come from companies describing their own implementations (Meta, Cursor, and Anthropic on deployments it doesn't name), the controlled experiment was using groups of up to four agents on benchmark tests, and the survey data are based on self-estimates. This is the test I'd most like to see.

In the meantime, Mezei's interpretation of Brooks is my best framework. Effort and progress are not the same thing, and the man-month, as a measure, conflates the two [[1]](#ref-1). Agent-hours are significantly less expensive than man-months, so effort is now much simpler to purchase. How much effort actually translates into progress depends on how the work is split up, and what quality control is in place.

## References

[1] Tamas Mezei. ["More Agents, Same Mythical Month."](https://www.brokenrobot.xyz/blog/more-agents-same-mythical-month/) brokenrobot.xyz, October 14, 2026.
{#ref-1}

[2] Wilson Lin. ["Scaling long-running autonomous coding."](https://cursor.com/blog/scaling-agents) Cursor, January 14, 2026.
{#ref-2}

[3] Yubin Kim et al. ["Towards a Science of Scaling Agent Systems."](https://arxiv.org/abs/2512.08296) arXiv:2512.08296, v3, April 2026.
{#ref-3}

[4] Mert Cemri et al. ["Why Do Multi-Agent LLM Systems Fail?"](https://arxiv.org/abs/2503.13657) arXiv:2503.13657, v3, October 2025.
{#ref-4}

[5] Walden Yan. ["Don't Build Multi-Agents."](https://cognition.ai/blog/dont-build-multi-agents) Cognition, June 2025.
{#ref-5}

[6] Diane Sarkis. ["Building agents: When to fold subagents into your main agent loop."](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) Claude by Anthropic, October 22, 2026.
{#ref-6}

[7] Plawan Rath, Akhil Jindal, and Ashwini Verma. ["The Thin Orchestrator: How We Made Our AI Agents More Reliable by Giving the Router Less to Do."](https://engineering.fb.com/2026/10/19/ml-applications/thin-orchestrator-ai-agent-architecture/) Engineering at Meta, October 19, 2026.
{#ref-7}

[8] Lance Martin. ["The components of agent memory."](https://www.anthropic.com/research/components-of-agent-memory) Anthropic, November 6, 2026.
{#ref-8}

[9] Yun Chi, Ben Hylak, and Ryan D'Onofrio. ["The surprising leadership dynamics in agent swarms."](https://www.raindrop.ai/blog/agent-swarm-leadership/) Raindrop, October 29, 2026.
{#ref-9}

[10] Sean Wu et al. ["Measuring AI Agents as Teammates with Collaborative Intelligence."](https://arxiv.org/abs/2611.02633) arXiv:2611.02633, November 2026.
{#ref-10}

[11] Vahab Mirrokni. ["Advancing science & engineering with Antigravity's /teamwork."](https://research.google/blog/advancing-science-engineering-with-antigravitys-teamwork-feature/) Google Research, November 13, 2026.
{#ref-11}

[12] Team Asana. ["AI agents are in the flow of work. Whether you find value depends on which agents you use."](https://asana.com/inside-asana/ai-agents-flow-of-work-which-agents-you-use) Asana, October 14, 2026.
{#ref-12}

[13] Jeremy Hadfield, Barry Zhang, Kenneth Lien, Florian Scholz, Jeremy Fox, and Daniel Ford. ["How we built our multi-agent research system."](https://www.anthropic.com/research/multi-agent-research-system) Anthropic, June 13, 2025.
{#ref-13}

[14] Harrison Chase, Mihir Garimella, and Anshul Gupta. ["Goal Engineering: How to Design Goals."](https://www.langchain.com/blog/goal-engineering) LangChain, November 14, 2026.
{#ref-14}

[15] William Hu. ["Building always-on agents."](https://claude.com/resources/articles/building-always-on-agents) Claude by Anthropic, November 13, 2026.
{#ref-15}
