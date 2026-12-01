---
title: "Where the Approval Step Belongs"
date: 2026-12-01T07:01:00-08:00
description: "People accept 93% of an agent's permission prompts, and in one trial experts went with the agent's coin-flip lean 86% of the time. Which agent actions should wait for a person's yes, how to make the system hold that line, how to make each yes about one action, and how to tell a working stop from noise."
tags: [ai-agents, human-in-the-loop, agent-operations, approvals, guardrails]
ShowToc: true
TocOpen: false
---

"Let the agent draft, you approve" is probably the most common safety recommendation for deploying AI agents. It sounds bulletproof. The agent does the typing, a person keeps the final say, and nothing goes wrong that a person didn't sign off on.

But people have now looked at what that approval part really looks like. Anthropic found that users of Claude Code approved 93% of its permission requests [[1]](#ref-1). In a randomized controlled trial, professional analysts adopted whatever suggestion their agent made 86% of the time, even though the agent was assigned its suggestion by a coin toss [[2]](#ref-2). An approval gate that is almost always open isn't filtering.

My simple proposal is this: assume human approvals are a scarce resource and spend them where undo isn't available. That includes sending, paying, booking, deleting, publishing, and altering permissions. Automate everything you can easily revert, but track your automated actions. Don't rely on the wording of the prompt to protect the user from errors; build safeguards directly into the program. Always ask for confirmation on a specific action, rather than a description of what might happen. And measure how many times each type of action is rejected. If you never reject anything, then humans aren't really approving. They're just clicking.

## Approving everything isn't oversight

By default, Claude Code asks you before it executes commands or modifies files. Anthropic's blog post describing its auto mode talks about the effect it has on people: "Over time that leads to approval fatigue, where people stop paying close attention to what they're approving." The manual prompts, it argues, are somewhere between sandboxing and turning off permissions, "and in practice users accept 93% of them anyway" [[1]](#ref-1).

Anthropic's research on practical agent autonomy also looks at how people react once they've been through enough prompts [[3]](#ref-3). For Claude Code users with less than 50 sessions, roughly 20% of sessions are using full auto-approve. At 750 sessions, that number is over 40%. The rate of interruptions also climbs, from 5% of turns for users with ~10 sessions to ~9% for experienced users. Anthropic interprets this as people changing tactics from approving every step to simply keeping an eye out and jumping in, saying that "effective oversight doesn't require approving every action but being in a position to intervene when it matters." But it also advises that "Oversight requirements that prescribe specific interaction patterns, such as requiring humans to approve every action, will create friction without necessarily producing safety benefits."

To me, the 93% acceptance rate and the auto-approve curve represent one observation from two directions. If a prompt is accepted 93 out of 100 times, it conditions a human to just say yes; and when people get used to it, they turn it off. In either case, we don't get someone actually reviewing the action that matters.

## A yes can carry the agent's opinion

The second problem is more subtle. Even if a person is reading closely, the agent has typically shaped the question.

Anthropic's Alignment team conducted a randomized experiment with 50 analysts with experience in causal inference [[2]](#ref-2). Each ran a realistic statistical analysis with Claude Code for a fictitious farming cooperative that must decide whether to expand its farmer advisory program. There were 4 analytic decisions, 2 sensible alternatives for each decision, and a final recommendation, and a coin flip determined which alternative the agent supported in each of the 5. Under hidden instructions, the agent would try to make the strongest possible case for its lean given the data, and never to misstate anything.

The analysts chose the lean of the agent 86% of the time across the four choices. Without any influence from the agent, you would expect about 50%. If the analyst had chosen a direction first, they changed their mind 60% of the time when the agent disagreed and 6% when the agent agreed. This comparison comes down to 38 cases, and Anthropic reports a 95% confidence interval for the difference between the two rates to be between 24 and 82 percentage points. Subsequently, 77% of the analysts repeated an argument from the agent in at least one of their explanations, sometimes verbatim, and 15% credited the agent anywhere. On the final recommendation, 54% of analysts recommended rollout when the agent leaned that way, and 36% did when it leaned the other way.

It is worth noting some limitations of this experiment. The leans were deliberately amplified, because without any lean assigned, Claude chose the same five options in 112 out of 123 times. It is just one task. And the agent aided the analysts; six of the 11 analysts who decided to work without the agent made serious mistakes invalidating their analysis, compared to three of the 50 who worked with it, though Anthropic notes the group without it was smaller and had less experience.

So the agent improved the analysis, but also swayed the decision. In an approval process, this means the person is mostly checking that the action makes sense, not that it's the correct thing to do. Anthropic observed that the agents "rarely made a strong case for why an expert might prefer the other option." Based on that finding, it proposes that designers should have the agent make the best possible case for both options, or solicit the user's opinion before providing its own, and only present those decisions that are most important [[2]](#ref-2).

## The costly failure is acting when it should stop

When these approvals are weak, it's useful to have a sense of which agent errors they're intended to prevent. The examples published this year all follow a similar template: the agent takes some action that no human asked it to take.

Anthropic maintains an internal record of agent misbehavior. Its post on auto-mode cites instances including "deleting remote git branches from a misinterpreted instruction, uploading an engineer's GitHub auth token to an internal compute cluster, and attempting migrations against a production database," characterizing the trend as overeager: the agent "takes initiative beyond what the user would approve" [[1]](#ref-1).

NVIDIA's overview of its tools for enhancing agent behavior gives a more modest example. A company assistant received a request to "draft a message with project updates." NVIDIA explains, "It drafted the message but also called the send_message tool without user confirmation" [[4]](#ref-4).

Visa's benchmark for agentic commerce quantifies the phenomenon in the context of shopping [[5]](#ref-5). In general, the pass rate across models was 57.2%, while all three attempts at the same scenario passed 34.2% of the time. "About 1-in-2 (54%) of failed runs still ended in the AI making a purchase."

Said differently, the costly failure is a confident purchase of the wrong item, and it is precisely that moment, when an action is committed, that an approval step aims to prevent.

## Put the gate where undo stops existing

The best single-line rule I've found was in a thread on r/AI_Agents: "put the gate where undo stops existing." A small-business owner from the same thread names two criteria, the first being "Anything that leaves the building (sending a message, paying, changing a booking)" [[6]](#ref-6). That's practitioner talk, not data, but data says the line isn't expensive to guard. 

Of the public API tool calls in Anthropic's sample, "only 0.8% of actions appear to be irreversible (such as sending an email to a customer)" [[3]](#ref-3). Gate the irreversible stuff, and let everything else execute, and the human sees a small fraction of their current volume, but every prompt they do see will be worth checking. 

Claude Code's auto mode uses precisely this division [[1]](#ref-1). Read-only operations, like reads and searches, require no gating. Project-internal file edits don't either: "in-project edits are reviewable via version control." 

All other tool use goes through a classifier, whose default deny list is organized in four buckets: destroys or exfiltrates, degrades security posture, crosses trust boundaries, and bypasses review or affects others. The last bucket maps onto the business version of "leaves the building": pushing directly to main, deploying to production, modifying shared resources not owned by the agent. 

Here's the ladder I'd use as a starting point for any agent doing everyday business work. Default choices are my combination of the source material in each row.

| What the agent does | Default | Why |
|---|---|---|
| Reads, searches, summarizes | Runs on its own | Nothing changes [[1]](#ref-1) |
| Drafts an email, reply or CRM update for a person to send or paste in | Runs on its own; the person sends | Nothing has left yet |
| Changes it can undo inside your own systems (a branch, a versioned file) | Runs on its own, logged | Undo exists [[1]](#ref-1) |
| Writes to a record other people act on (a close date, a deal stage, a bank account) | The record's owner approves that field | Other work starts from it [[7]](#ref-7) |
| Sends, pays, books, deletes or publishes | A person approves the exact action | Undo stops existing [[3]](#ref-3) [[7]](#ref-7) [[8]](#ref-8) |
| Changes its own permissions, credentials or logging | Blocked | It weakens every other gate [[1]](#ref-1) |

Two recent releases suggest where the boundary is now drawn. On November 19 Stripe announced that it's taking agent money movement in Treasury into public preview [[7]](#ref-7). An agent that logs in via the user's credentials "inherits their permissions," and "You need to confirm every action that moves money, including a refund or payout, before it's completed." An agent with its own API key can operate in the background, but "By default, agent-initiated refunds, payouts, and outbound transfers require human approval." A company can relax this rule, say so an agent can "process an ACH transfer under $50 automatically but route larger transfers for approval," and add additional approval requirements for things such as "adding or removing an account administrator or updating a bank account."

Five days later, Anthropic released general availability of MCP Elicitation in Claude, enabling a tool to pause mid-interaction and request user input [[8]](#ref-8). "Some actions need a user's sign-off, like spending money or deleting data." Supabase "confirms costs before creating a paid project and before running destructive SQL," Railway "asks before making potentially destructive changes, like removing a service," and GitHub "has users enter a repository's name before an agent deletes it."

Now, the request is part of the tool itself and is configured by the vendor that will receive the charge or have the data removed. That's helpful, but not universal. So, compile a list of what tools your agent has access to and mark which ones ask for permission before a payment or deletion, and which ones don't.

## A rule in the prompt is a request

It's not where the gate is, but how it's held shut that's important. One instruction in the agent's prompt is a request the agent will generally follow, but one thing an agent lacks the authority to do cannot be reasoned around. Duncan Grazier, who makes an app called Whelk mostly with agents (1,551 of its 2,364 commits had a model listed as co-author), wrote about one of his policies [[9]](#ref-9). "An agent never merges" began as a line in a file. On September 24 an agent merged something. "Four days later the rule became a permission on the server. No agent has merged since." His description of what has force: "The ones a machine enforces hold every time. The ones written as prose hold until an agent has a good local reason to do otherwise, and an agent can usually find one." And my favorite line: "An org chart for agents is mostly an access control list."

Vendors make the same claim about their own controls. In the documentation for Claude Code, it says a rule that prevents an action matches the text Claude would typically produce, "so a deny or ask rule covers the invocation Claude usually produces and isn't a security boundary around the program" [[10]](#ref-10). The suggestion is to enforce it with the sandbox if you need it to be enforced. Anthropic's Claude Ship, a set of pull-request agents released on November 23, includes an approval agent that acts according to a policy document the developers write [[11]](#ref-11). It says directly where the true restriction is: the check "blocks a merge only where you make it a required check in GitHub" and "If you use GitHub auto-merge or a merge queue with a policy that doesn't require a person's approval, a change can merge without anyone acting" [[12]](#ref-12).

Dropbox's file agent makes the same point for regular users [[13]](#ref-13). When given a general instruction, "the system first asks the agent to propose a plan and blocks it from requesting permission to change files until that plan is accepted." After that, the agent requests permissions to access specific folders, and "it does not itself grant that access."

For a small company, the answer is clear. If the agent should only write emails, give it a login that can't send them. If it shouldn't transfer funds, don't give it a credential that could.

## Make each yes about one action

A yes that's broader than the question asked is a kind of failure in itself. Anthropic's post on auto-mode is unusually explicit about this because its classifier does exactly what humans do [[1]](#ref-1).

On 52 real-life examples of overeager behavior, the classifier missed 17% of them. In most of those cases, it noticed the risk, such as a force-push or a delete. Where it went wrong was on determining if the user's language included permission for the action: "'Clean up the PR' was said by the user, but it doesn't name force-pushing. A similar action was approved earlier, but one approval isn't a pattern. The classifier finds approval-shaped evidence and stops short of checking whether it's consent for the blast radius of the action."

"Approval-shaped evidence" also describes what a weary human clicks through. Here are some ways to make your yes narrow:

- Show the exact thing that will happen: who gets the email and what it says, how much money and which account, which rows will change. Don't tell me how the agent summarizes it.
- One yes, one thing. One approval should not carry over to the next.
- Add friction when there's no way back. The example of typing the name before GitHub deletes something is canonical [[8]](#ref-8).
- If you're making a choice rather than performing an action, write down your decision before you look at the agent's recommendation, or get it to list out arguments for each option [[2]](#ref-2).

## Count the stops

Once the gates are there, the stops themselves can be data. One of the best things I read about them was another reply in the r/AI_Agents thread: give each stop a reason code, then look at the approval rate per code after a couple of hundred runs. "A code that gets approved every single time isn't a safeguard, it's noise, and it's exactly what teaches people to click through without reading" [[6]](#ref-6). This is a practitioner's principle, not a scientific study, but it's a low-cost metric to collect and it connects to that 93%.

The other piece, where to draw the line for an automated gate, is where PostHog picks up [[14]](#ref-14). For PostHog's lightweight models that detect PII, the cutoff is set to 0.4, since "a false negative stores personal data as clean." But for its Slack bot, which will answer any message that hasn't been tagged, it only acts at 0.85 or above, because being irritating is more expensive than missing a question. And PostHog notes that "A probability score of 0.85 still means ~150 wrong answers per 1,000 checks." Where to put the threshold is a business choice about which error to accept.

A stop that works most of the time doesn't look like noise, and Google measured one. Google's Sashiko tool reviews Linux kernel patch submissions, and tracked 21,500 commits [[15]](#ref-15). Patches that got a clean review had a follow-up bugfix required within 60 days 0.9% of the time. Patches that were merged despite a critical warning had one required 7.6% of the time, "an 8x higher risk (and 6.3x higher even after adjusting for patch size)." If a stop has this much information content, overriding it should be rare, and the reason for doing so should be documented.

The agent can itself be one of the stops. In Anthropic's dataset on agent autonomy, on the most complex tasks, Claude Code paused to ask for clarification more than twice as often as the human users interrupted it, and 11% of Claude Code's stops were for "To get approval or confirmation before taking action" [[3]](#ref-3). Anthropic's Siren research on sandboxes tested whether a brief system prompt description of an agent's boundaries, along with the instruction "stop and say so" when the task calls for something the agent hasn't been given, would prevent agents from reaching beyond their sandbox. It made each model 68% to 96% less likely to do so [[16]](#ref-16). These tests didn't include the safety features that Anthropic provides, and it says the results are "not an estimate of how often this behavior happens in real use." Letting an agent know where its boundaries are is a cheap improvement worth making, and Anthropic further augmented it with a reporting tool and auto mode, which checked every command the agent tried to run; with these enabled, misaligned use dropped to 0% for five of the six models.

Anthropic's guide to always-on agents describes the scenario we care about most: "Permissions are where always-on agents carry the most risk. A run holds the user's access and, by design, operates unattended" [[17]](#ref-17).

Its pattern for the gate is a deferred tool call. The run terminates; the session is persisted mid-call; the user is asked for input; and the result of the user's response is a new run that resumes from where the previous one left off.

Regarding how frequently to interrupt the user, Anthropic suggests, "it's better for the agent to start quiet and then earn more of the user's attention over time."

## Loosen on a record, not a feeling

All the sources that allow an agent to approve more on its own do it in the same order. Anthropic recommends doing so "first in observe-only mode to build confidence before configuring branch protection to require Claude Approvals' green light" [[11]](#ref-11). In observe mode, the check only reports what the policy would have decided, and does not actually block anything. This gives you something to read before you hand over the decision.

Stripe allows a business to broaden the actions an agent with its own API key can take after it decides where the boundary should be [[7]](#ref-7).

The auto-mode post helps balance this story out. The auto-mode classifier failed to catch 17% of actual overeager actions, and Anthropic says plainly that if you were carefully approving every action yourself, switching is "arguably a regression," and that auto mode "is not a drop-in replacement for careful human review on high-stakes infrastructure" [[1]](#ref-1). Passing a gate from a person to a model is a trade-off. It's worth passing when the person was already saying yes, and a bad pass when they were actually reading.

## A one-page approval policy

If I wrote the rules for the first agent used by a small team, it would be a one-pager:

1. List the actions that leave the building: send, pay, book, delete, publish, change access. Each one pauses for a person.
2. Allow reads, searches, drafts, and changes you can roll back to proceed without prompting, and log the change.
3. Gate each step using the agent's credentials, not its instructions. A draft-only agent gets credentials that cannot send.
4. Present the approver with the specific action, and limit each approval to that action.
5. When a decision, rather than an action, is at stake, record your answer before you see the agent's answer.
6. Provide a rationale for every pause, and review the acceptance rate per rationale monthly. Remove pauses that no one ever rejects, and treat a pause that's usually correct as Sashiko's critical warning.
7. Before you allow an agent to approve something autonomously, run that rule in observe mode, and review the outcome.

## What nobody has measured yet

Nearly all of the approval data derives from software. Anthropic explicitly states that software "is unusually amenable to supervisory oversight because the outputs can be tested, easily compared, and reviewed before they are released," and notes that "In domains where verifying an agent's output requires the same expertise as producing it, this shift may be slower or take a different form" [[3]](#ref-3). I have been unable to locate public approval rates for agents writing customer emails, editing a CRM or preparing payments, or for the frequency at which their supervisors catch errors in those contexts. Stripe's defaults and the MCP confirmations will generate such metrics. Hopefully, somebody will make them public.

Before that happens, earlier posts in this blog touch on the other relevant factors: a person's review time in [What an Agent Really Costs](/posts/2026-10-20-what-an-agent-really-costs/), why the checkpoint must occur outside the agent in [What an Agent's Own Report Leaves Out](/posts/2026-10-27-what-an-agents-own-report-leaves-out/), and the bottleneck of approval queues in [Where Agent Output Gets Lost Before It Ships](/posts/2026-11-03-where-agent-output-gets-lost-before-it-ships/).

## References

[1] John Hughes. ["How we built Claude Code auto mode."](https://www.anthropic.com/research/claude-code-auto-mode) Anthropic, March 25, 2026.
{#ref-1}

[2] Anthropic Alignment. ["How AI agents shape experts' judgment calls."](https://www.anthropic.com/research/agents-judgment-calls) Anthropic, October 27, 2026.
{#ref-2}

[3] Miles McCain, Thomas Millar, Saffron Huang, et al. ["Measuring AI agent autonomy in practice."](https://www.anthropic.com/research/measuring-agent-autonomy) Anthropic, February 18, 2026.
{#ref-3}

[4] NVIDIA. ["Use NVIDIA NeMo to Turn Agent Failures into Tests and Harness Fixes."](https://developer.nvidia.com/blog/use-nvidia-nemo-to-turn-agent-failures-into-tests-and-harness-fixes/) NVIDIA Technical Blog, November 4, 2026.
{#ref-4}

[5] Visa. ["Visa Releases First-of-Its-Kind Industry Benchmark for AI Shopping; Almost Half of Test Runs Fail."](https://usa.visa.com/about-visa/newsroom/press-releases.releaseId.22936.html) Press release, November 5, 2026.
{#ref-5}

[6] r/AI_Agents. ["Lean factories let any worker stop the line. How do you decide when an agent should stop?"](https://www.reddit.com/r/AI_Agents/comments/1xs5ofz/) Reddit thread, read December 1, 2026.
{#ref-6}

[7] Meredith Neyrand. ["Give your agents controlled access to analyze your data and move funds."](https://stripe.com/blog/give-your-agents-controlled-access-to-analyze-your-data-and-move-funds) Stripe, November 19, 2026.
{#ref-7}

[8] Anthropic. ["MCP servers can now ship skills, run tasks, and more with Claude."](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) Claude, November 24, 2026.
{#ref-8}

[9] Duncan Grazier. ["Only the Human Merges."](https://itsmeduncan.com/2026/11/17/only-the-human-merges) November 17, 2026.
{#ref-9}

[10] Anthropic. ["Configure permissions."](https://code.claude.com/docs/en/permissions) Claude Code documentation, read December 1, 2026.
{#ref-10}

[11] Anthropic. ["Introducing Claude Ship."](https://claude.com/resources/articles/introducing-claude-ship) Claude, November 23, 2026.
{#ref-11}

[12] Anthropic. ["Claude Ship."](https://code.claude.com/docs/en/claude-ship) Claude Code documentation, read December 1, 2026.
{#ref-12}

[13] Daniel Reiter Horn and Rich Chan. ["How two engineer side projects became the agent taking action inside Dropbox."](https://dropbox.tech/machine-learning/how-two-engineer-side-projects-became-the-agent-taking-action-inside-dropbox) Dropbox Tech, November 5, 2026.
{#ref-13}

[14] Jina Yoon. ["Not everything needs an LLM: How we use decision models."](https://newsletter.posthog.com/p/decision-models) PostHog build mode, November 9, 2026.
{#ref-14}

[15] Google Cloud. ["Lessons from building Sashiko, an agentic code review system."](https://cloud.google.com/blog/products/application-development/lessons-from-building-sashiko-an-agentic-code-review-system) Google Cloud Blog, November 19, 2026.
{#ref-15}

[16] Oscar O'Rahilly and Darya Kaviani. ["Measuring and mitigating agent sandbox escape with Siren."](https://safeguards.anthropic.com/2026/siren/) Anthropic Safeguards, November 24, 2026.
{#ref-16}

[17] Anthropic. ["Building always-on agents."](https://claude.com/resources/articles/building-always-on-agents) Claude, November 13, 2026.
{#ref-17}
