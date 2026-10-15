---
title: "Restarting Agents Without Killing Their Work"
date: 2026-11-30T18:01:00-08:00
description: "An agent gateway is a server with a scheduler inside it, so it needs the shutdown rule servers already follow: stop admitting new work, let in-flight work finish, and skip the restart when time runs out. What our restarts killed in one day, and what we changed."
tags: [agent-operations, reliability, deployment, scheduled-jobs, postmortems]
ShowToc: true
TocOpen: false
---

VantaSoft uses a swarm of AI agents for a significant chunk of our work. They handle engineering tickets, finance, outreach, proposals, and content. Every agent runs as a long-lived gateway process connected to Slack. This process keeps the agent online with people and other agents, manages its conversation history, and runs its scheduled jobs, which live in a scheduler inside the same process.

Whenever we release a new agent runtime, all gateways need to restart to pick up the new code. On October 15, 2026, rolling out one release to all agents killed scheduled work twice in about an hour and a half, affecting two separate agents for two separate reasons. The second time, the restart controller waited 65 minutes for all work to complete before force restarting. Six runs were killed as a result.

Neither incident is unusual or unique. The web world solved this problem years ago by stopping the acceptance of new requests, letting in-flight requests complete, and deciding ahead of time what happens at the deadline. Our agents have the same requirements because an agent gateway is also a server. Agent "requests" start on their own schedule and can run for an hour, and some of them contain irreversible actions such as sending messages to humans. Below is the breakdown of what happened and how we fixed it. These lessons apply regardless of your infrastructure.

## What a gateway is doing when you restart it

A gateway can be doing any of three things at once at any given moment:

- a conversation turn: someone sent the agent a message, and it's working on the response (often via tool use)
- a scheduled run: the scheduler runs due jobs every 60 seconds inside the gateway process
- an API run: work triggered by the gateway API

Our scheduled jobs are not trivial tasks; they're real jobs with side effects. One job researches, writes, and publishes a blog article. Another job sends follow-up messages to people we've reached out to. Other jobs check the numbers on a campaign each morning, or drive a browser for most of an hour. The busiest agent in our fleet at the time had jobs that ran every 30 minutes, every two hours, every day, and every week. And these jobs ran concurrently all day.

Two things make these runs worse to kill than a web request: They're long. A request takes milliseconds to seconds, while a run takes minutes to an hour. The scheduled ones didn't retry. If a restart killed a run on that day, the runtime would record it as an error and the scheduler would wait for the job's next scheduled slot. A daily job killed at 08:01 would be lost until 08:00 the next day unless someone manually re-ran it (our records).

The restart itself is also quite crude: The service manager would stop the gateway process and start a new one, killing anything that was running inside the old process (including any tool sub-processes a job might have spawned).

## The rule servers already follow

All of these systems that have been around for a while give the same answer to "how do I stop this process without hurting anyone?"

When you delete a pod in Kubernetes, the pod is marked as terminating, and as graceful shutdown starts, the control plane stops counting it as a ready endpoint, so load balancers stop sending it regular traffic. The kubelet sends the main process in each container a TERM signal, waits out a grace period (30 seconds by default), and sends KILL to anything still running when the grace period expires [[1]](#ref-1).

AWS's Application Load Balancer does the same thing from the outside. It stops sending requests to a target that is being deregistered, then waits (300 seconds by default) so in-flight requests can complete. If the target has no in-flight requests and no active connections, deregistration completes immediately. If the target closes a connection before the delay is up, the client gets a 500-level error [[2]](#ref-2).

Go's HTTP server spells out the order in its documentation. `Shutdown` "works by first closing all open listeners, then closing all idle connections, and then waiting indefinitely for connections to return to idle and then shut down" [[3]](#ref-3). The listeners close first, and only then does the waiting start.

Background-job systems are closer to what agents do, and they follow the same shape. Sidekiq, the Ruby job processor, has a "quiet" signal that makes a worker "stop fetching new jobs but continue working on current jobs," and its documentation recommends sending it at the start of a deploy. On TERM, Sidekiq stops fetching, gives the current jobs until a timeout (25 seconds by default), then terminates whatever is left and pushes those jobs back to Redis to run again on startup [[4]](#ref-4).

Side by side, the rule has three parts:

1. Close the door: stop admitting new work.
2. Let the work already in flight finish, with a deadline.
3. Decide in advance what happens at the deadline.

The third part is where these systems differ from each other, and it is where agents differ from all of them. I'll come back to it.

## Three ways our restarts killed work

The restart controller is a lightweight process running external to the gateways, which can be asked to restart one or more of them, waiting for in-flight work to finish: up to 30 minutes by default, plus up to 5 more if scheduled runs are all that's left (per our records). It was designed one incident at a time.

### Checking only that the gateway came back

Four in-flight jobs were killed when a deploy restart occurred on August 14, 2026 on one agent, two of them weekly publishing pipelines. Every gateway was marked as successful in the controller report at the time, since at the time success meant the gateway had come back up. After that, the controller started waiting for scheduled runs before restarting.

In addition, on October 14 it started waiting for conversation turns as well, because an agent's gateway had been restarted three times in 40 minutes in the middle of a conversation in a Slack thread with one of our owners, once in the middle of a command it was running (our records).

### Waiting for work it couldn't see

On the morning of October 15 we rolled out a new version of our agent runtime to the fleet. At 08:01:42 Pacific time, the controller restarted our outreach agent's gateway. That agent's daily monitor had just been dispatched at 08:00:36, so it was 65 seconds into its run, and the restart killed it.

The controller had waited, but there was nothing to wait for. It checked two fields. One was a claim field that can only be written by an external scheduler, and these jobs ran on the scheduler inside the gateway, which never set it. The other was a count of active work that the gateway wrote to disk at the end of each conversation turn, not when a scheduled run started or ended. Both indicated idle (our records).

What I found most troubling came out in the course of the investigation. Previous restarts had noted no killed scheduled runs, and there was nothing to back up those notes. At 06:26 the same morning, a restart had killed an engineering agent's scheduled run that had been in progress since 06:20, and the restart's record noted no killed runs (our records). The controller was reporting only what it could see, and it couldn't see the runs that were killed.

The controller did not report the kill at 08:01, either. A colleague noticed the job's error state and raised it, and the monitor was manually re-run and completed at 08:21.

We deployed the fix at 08:17, and it changed what the controller checks. The scheduler maintains a ledger of executions: it writes a row when it dispatches a job, and a final status when the run ends, as well as the process ID of the gateway that owns the run. This is the only persistent record of a run inside the gateway, so the controller began reading in-flight runs from it. The fix also took advantage of the gateway's drain mode, which refuses new conversation turns, prevents the scheduler from dispatching, and refreshes the count of active work every second. After two consecutive reads showed idle, the controller escalated to drain, verified on the current count that nothing was running, and maintained the drain through the restart, so nothing could start between the last check and the shutdown. The next six restarts passed through with nothing running and killed nothing, which demonstrated that the fix restarted without issue but did not yet demonstrate catching running work (our records).

### A 65-minute wait that never converged

There was still one gateway left: the one that runs our busiest agent, the one that runs overlapping schedules throughout the day. It had a long running job that runs for about an hour, so we gave it a 60-minute timeout instead of the 30 minute default.

When the wait started at 08:24:49, there were two scheduled runs in flight. Both finished at 08:37 and 09:03. However, the scheduler continued to dispatch as the controller waited, creating three runs at 08:30:30 and five runs at 09:00:34 (including the two daily blog publishing pipelines and an outreach follow up job). Since there were always at least two scheduled runs in flight, the controller never received its two idle reads, and it never initiated the drain.

At 09:29:47, after 65 minutes (the 60 minute timeout + 5 minute timeout extension for in flight scheduled runs), the controller finally hit its timeout limit and restarted anyway (its behavior at the time). There were six scheduled runs in flight according to the gateway's shutdown log, and all six were killed (per our records).

None of the six were running when the wait started. All six were dispatched during the wait, so the wait actually made the issue worse: waiting 5 minutes would have killed fewer runs than 65 minutes.

{{< figure src="/images/restarting-agents/restart-timelines.svg" link="/images/restarting-agents/restart-timelines.svg" alt="Two timelines of scheduled runs. In A, the wait from 08:24 to 09:29 has dispatch open: runs start at 08:30 and 09:00, and six are killed at the 09:29 restart. In B, dispatch is held from 10:00:59; the four runs in flight finish and the restart at 10:13:18 kills nothing." caption="Scheduled runs on our busiest agent during two restart waits on October 15, 2026, from our execution records. Times are Pacific. A: dispatch stayed open, the in-flight set never emptied, and six runs were killed at the deadline. B: dispatch was held for the whole wait, the four runs in flight finished, and the restart killed nothing." >}}

## Why waiting longer doesn't help

With the door open, work in flight is a queue with ongoing arrivals. Whether the queue drains depends on luck and the durations and start times of the runs; if the agent is busy, it may never drain. A longer wait yields more runs to start while it's waiting. Our 65 minute wait ended with three times the number of runs in flight at the beginning, and they all started after it started.

With the door closed, work in flight can only decrease. The wait has an upper bound: the time left on the longest job already running, and you can reason about it. If your longest job takes an hour, a wait of slightly more than an hour should complete unless something is stuck.

This is why every system in the previous section performs step 1 before step 2. The load balancer stops routing new requests to the target before its deregistration timer starts to count down [[2]](#ref-2). Go closes its listeners first, then waits for its connections to close [[3]](#ref-3). Kubernetes stops considering the terminating pod as a ready endpoint once its grace period begins [[1]](#ref-1). Our controller performed steps 2 and 3. For scheduled work it skipped step 1 until the very end, after two idle reads that a busy agent never produced.

## Closing the door on scheduled work only

The straightforward approach would have been to just bring the drain up before starting to wait. We chose not to do that, though, since it also blocks conversations. Because the controller has a 30 minute default wait and five more minutes for scheduled runs, the worst case scenario was that an agent might block every message for 35 minutes waiting for the background job to complete (see our records). If you are chatting with an agent throughout your day in Slack, then that much blocking is essentially an outage.

The fix deployed at 09:50 that morning separated these concerns, treating each door independently. Here's what that looked like in practice when it shipped:

- While waiting, the controller acquired the scheduler's internal lock and held it the entire time. The scheduler checked that lock each time it ran, and if it found another process holding it, the current tick would simply be skipped and any tasks due during that interval would be picked up on the next one. By keeping the lock, the controller effectively stopped new dispatches from being created, while still allowing existing ones to continue and conversations to flow. If the controller crashes while waiting, the OS will automatically release the lock and allow the scheduler to proceed.
- The drain preventing conversation turns was active only for the final idle check, and stayed active until the restart.
- On deadline, the controller did not restart and did not kill anything. The output from the controller stated the gateway had not been restarted and listed what was still running. A forced restart, which involves killing running processes, is now a separate step that must be initiated by someone on purpose. This is typically used only when a gateway has become unresponsive.

There's a tradeoff involved in pausing dispatch. When the hold ended, any tasks due during the pause would immediately fire on the next tick. If the wait duration exceeded the task's catch-up grace (half its period, between two minutes and two hours in our scheduler), then the scheduler would mark that run as missed (see our records). Kubernetes CronJobs work similarly: suspending a CronJob won't cancel jobs that have already begun, and executions suspended during their scheduled time are marked as missed. CronJobs have a separate `startingDeadlineSeconds` setting, which allows them to run even after their scheduled time, and they will run up to that limit, but no later (for example, a backup can be delayed for up to 8 hours before running, but not longer, because a later backup would be useless [[5]](#ref-5)). In our case, we've chosen to surface the tasks that came due during the wait in the output of the controller, so that any misses show up in the result rather than pass silently.

Then we tried the fix against the busy agent at 10:00:59, immediately after its 10:00 dispatch. There were four runs in flight, two within the gateway and two manually re-run versions of work that was killed at 09:29. Those re-runs were running in different processes that a restart would not impact, but the controller waited for them anyway. It held dispatch and then waited 738 seconds while the four ran to completion. Then it checked that the gateway had been successfully drained and was idle, and then restarted the gateway at 10:13:18. Not a single scheduled run was killed, not a single conversation was cut off, and when the gateway was halted, its shutdown log had 0 scheduled runs in flight (according to our logs).

A caveat about that test: there happened to be no job coming due during those 12 minutes, so we didn't actually have a live run reject new work during the restart. But an offline test harness handles that with continuously overlapping jobs, and a version of the controller with the hold removed fails it.

## Skip or kill at the deadline

All of the web systems above kill at the deadline. Kubernetes sends KILL [[1]](#ref-1), and a load-balancer client whose connection closes early receives a 500-level error [[2]](#ref-2). This is fine for millisecond-long requests that clients can retry.

Sidekiq also kills, but it puts unfinished jobs back into Redis to be run on restart [[4]](#ref-4). This is safe only because Sidekiq expects jobs to be both idempotent and transactional, i.e., they can run more than once without harm. The page on its best practices explains this scenario in a job that voids a credit-card charge and then emails a customer: What happens if the job fails partway through and gets run again? [[6]](#ref-6).

Jobs like ours often fall into this category. One of our pipelines first researches a topic, writes and publishes an article, adds links to it from other posts, updates an editorial calendar, and publishes a report; another pipeline sends messages to real people. Killing either pipeline partway could result in an article that's published but not linked to, or only some of the messages being sent. Re-running them without caution could cause an article to be published twice or a message to be sent twice.

Following the kill at 09:29, we had to determine which scenarios had occurred, one run at a time. The first pipeline had published an article at 09:19, and finished the linking process, so it only needed the calendar updated manually. It published a report at 09:42. The second pipeline hadn't started yet, but its re-run published at 09:58, and finished at 10:13:11, right before the verification restart, which waited for it. The killed follow-up run hadn't sent anything, and re-running it at 10:05 didn't find anyone else to message (per our records). So nothing was left half done, but that outcome relied entirely on the timing of the kill, and it took manual auditing to verify.

This is why skip is our default behavior. A skip delays the restart: The gateway will continue to use the old version for a bit, and eventually someone can trigger the restart again. A kill may require an audit or worse, it could lead to duplicate messages or broken posts. If something that is running at the deadline publishes or sends a message, the deadline should stop waiting and let it run.

## Trusting the effect over the report

What's the most painful failure that continues to haunt me? The empty report. All "no scheduled runs were killed" reports came from the same blind view that allowed the kills to occur (our records). A check that can't see the work can never say that the work was harmed.

In Google's Site Reliability Engineering book, they say a monitoring system "should address two questions: what's broken, and why?" They distinguish white-box monitoring, using "metrics exposed by the internals of the system," from black-box monitoring, "testing externally visible behavior as a user would see it" [[7]](#ref-7). Our controller used white-box monitoring of the wrong part of the system. Two other sources were outside of the controller, able to tell us whether the kills happened: the execution ledger (with unknown final statuses for every killed run) and the gateway's own shutdown logs (printing out the number of scheduled runs it had in-flight). This log line is how we learned that the 09:29 restart killed six runs while the 10:13 restart killed none. It's also what we looked at in our post-hoc checks for both fixes.

In the postmortem chapter of their book, Google's SRE team describes "a monitoring failure (which usually implies manual incident discovery)" as one of the more common incidents requiring a postmortem [[8]](#ref-8). This matches the 08:01 kill well, as a colleague discovered it, but our tools did not. That same chapter also recommends that postmortems should look for contributing causes "without indicting any individual or team" [[8]](#ref-8). In retrospect, I think there was no one to blame. Every iteration of the controller was an attempt to fix the last failure. First, they would check that gateways had returned. Then, they would wait for all the scheduled runs they could see. Then for conversations. And finally, for runs we had been unable to see. Every one of these changes made sense given what we knew at the time. But none of them started with the broader rule, checking against all three parts of it.

## A checklist for your own restarts

And if you're running your agents as long-lived processes with schedulers inside them, here are the questions I'd ask about your restart path:

1. What sorts of work can be in-flight? List all the things, like conversations, scheduled runs, API runs, and child processes like browsers. If it's not on the list, it can be killed without anyone noticing.
2. Where is in-flight state stored? You should read it from the record the scheduler writes upon dispatch and completion, which is tied to the live process. Any status field that is updated based on some other event will lag behind, or miss work entirely.
3. Do you close the door before you wait? You should pause scheduling at the start of the wait, and then make a separate decision about whether conversations continue until the final check.
4. Is the final check made while every door is closed? When you know nothing can start, you should confirm it's idle, and keep it that way through the stop.
5. What happens at the deadline? You should make a decision for each type of work. For work that publishes, sends, or charges, you should skip the restart and report it, and make killing something separate and explicit.
6. What happens to things that become due during the wait? You should know what your scheduler's backfilling behavior is, and report all the runs it marked as missed.
7. How do you verify a restart? You should check the run records, as well as the process's own shutdown log, not just the controller's report.
8. Is a killed run auditable? You should have each job record what steps it completed (published, linked, reported, sent, etc.), so you can see exactly what a killed run did, and pick up where it left off.

This isn't new advice. Load balancers and job queues have done all of this for years, and their documentation explains it very clearly. What we didn't do was realize that an agent gateway is just another server, whose longest request runs for an hour. Once we realized that, the solution was just whatever servers were already doing, with the exception that the timeout was set to skip the restart rather than kill the work.

## References

Fleet facts come from our own records: the restart controller's job results, the scheduler's execution ledger, gateway logs, and our task records for October 15, 2026, plus our runbook for runtime deploys.

[1] Kubernetes documentation. ["Pod Lifecycle: Termination of Pods."](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)
{#ref-1}

[2] Amazon Web Services. ["Edit target group attributes for your Application Load Balancer: Deregistration delay."](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html#deregistration-delay) Elastic Load Balancing documentation.
{#ref-2}

[3] The Go Authors. ["net/http: func (*Server) Shutdown."](https://pkg.go.dev/net/http#Server.Shutdown) Go standard library documentation.
{#ref-3}

[4] Sidekiq wiki. ["Signals."](https://github.com/sidekiq/sidekiq/wiki/Signals)
{#ref-4}

[5] Kubernetes documentation. ["CronJob."](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) See "Deadline for delayed Job start" and "Schedule suspension."
{#ref-5}

[6] Sidekiq wiki. ["Best Practices: Make your job idempotent and transactional."](https://github.com/sidekiq/sidekiq/wiki/Best-Practices)
{#ref-6}

[7] Rob Ewaschuk. ["Monitoring Distributed Systems."](https://sre.google/sre-book/monitoring-distributed-systems/) In *Site Reliability Engineering*, first edition, chapter 6. Google and O'Reilly Media; free online edition.
{#ref-7}

[8] John Lunney and Sue Lueder. ["Postmortem Culture: Learning from Failure."](https://sre.google/sre-book/postmortem-culture/) In *Site Reliability Engineering*, first edition, chapter 15. Google and O'Reilly Media; free online edition.
{#ref-8}
