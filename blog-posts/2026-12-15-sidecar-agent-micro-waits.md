# The Awkward Minute: Designing for the Moments When Your AI Agent Is Still Working

**Paper title:** Too Long to Watch, Too Short to Leave: Designing for Agent Micro-Waits
**Authors:** Kevin Pu, Anh Truong, Michael Terry, Carrie J. Cai, Michael Xieyang Liu, Savvas Petridis (affiliations not independently confirmed from sources used in this session; several authors are associated with Google Research based on prior publication history, but this was not independently verified here)
**Publication date:** 2026-10 (arXiv v1, cs.HC; exact day of the month not independently confirmed from sources used)
**Venue:** arXiv preprint (peer-reviewed venue, if any, not confirmed in this session)
**Paper link:** https://arxiv.org/abs/2610.27170
**Code link:** Not available (no repository found during this session's research)
**Project page:** Not available
**Date added:** 2026-12-15

> **A note on sourcing:** this session's network access to arxiv.org (and several mirror/aggregator sites) was blocked by the environment's network policy, so the primary PDF could not be opened directly. This summary is built from multiple independent secondary sources (arXiv HTML fragments and paper-mirror/aggregator sites indexed by search) that quote the abstract, methods, and results, cross-checked against each other for consistency. The paper itself is a freely available arXiv preprint. The specific figures below (e.g., "16 participants," "35% vs. 13%," "p=.018") were consistent across the independent sources checked, but should be treated as well-corroborated rather than independently verified against the primary text.

---

## The problem the paper addresses

When you ask a modern AI agent to do something substantial — build a small web app, generate a short video, refactor a chunk of code — it doesn't answer instantly like a chatbot. It goes away and works, often for a minute or more, executing a chain of its own sub-steps. That creates an awkward gap for the person waiting: too long to just stare at the screen doing nothing, but too short to really switch to something else and get anything done before you have to come back. The paper calls this gap a **"micro-wait"** and argues that today's agent interfaces don't have a good answer for what a person should do with it.

## Why this problem matters

As agentic AI tools take over more multi-step work — writing and running code, generating media, researching a topic — people are going to spend a growing share of their day simply waiting on an agent's current turn to finish. How that waiting time is designed isn't a cosmetic detail: the authors' own formative interviews found that staying put felt like wasted time, while switching away to check email or messages fragmented people's attention and made it harder to pick back up where they left off with the agent. Multiply that by dozens of agent turns a day, and the cost in focus and flow adds up.

## What makes the system agentic

The object of study is a genuine agentic system: an LLM-driven agent that plans and autonomously executes a multi-step task — writing and running code to prototype a web application, or orchestrating the steps needed to generate a video — inside a real tool, with turns that routinely take minutes rather than seconds. The paper evaluates how people experience and interact *around* this agent while it works, not just the quality of a single text response, which is exactly the kind of "acting beyond one response" this project's definition of agentic AI calls for.

## How humans and the AI agent collaborate

The authors built **Sidecar**, a companion chat panel that lives in the same interface tab as the main agent conversation and has full access to that conversation's context. While the main agent works autonomously on the delegated task, Sidecar does two things in parallel: it quietly surfaces short, ambient notes about implicit decisions the main agent appears to be making and directions the person might want to consider, and it offers an always-available chat the person can use to ask questions or think out loud — without interrupting or redirecting the main agent's run.

## What role the human plays

The human delegates the original task to the main agent, then chooses, moment to moment, how to spend the resulting wait: ignore it, glance at Sidecar's ambient notes, or actively chat with Sidecar to explore a question, reconsider an instruction, or just think through next steps — all without having to leave the tab or lose track of the agent's progress.

## What role the AI agent plays

There are two AI actors here. The **main agent** autonomously plans and executes the delegated multi-step task (coding, video generation) with no change to its own behavior. **Sidecar** is a second, parallel LLM-based assistant that reads the main agent's unfolding run, extracts implicit decisions and possible directions, and responds conversationally to the human — effectively acting as a context-aware companion rather than a supervisor or gatekeeper of the main agent.

## How control, initiative, and decisions are shared

Initiative is split three ways: the main agent has full autonomy over how it executes the delegated task; the human has full control over whether and when to engage with Sidecar; and Sidecar itself has a bounded form of initiative — it can proactively surface an ambient note unprompted, but the paper's findings suggest this only works well when it stays tightly anchored to the agent's immediate next step rather than ranging further ahead.

## The paper's main idea

Don't try to shorten the wait or eliminate it — instead, give people a low-friction, context-aware way to stay productively engaged with the task at hand *during* the wait, without the cost of fully switching away and having to re-orient afterward.

## How the approach works

Sidecar sits alongside the main agent's conversation in the same tab, continuously reading that conversation's context. It periodically surfaces brief, ambient observations about the agent's apparent decisions or open questions, and it is available for on-demand chat at any time. Because it shares context with the main run, people don't have to re-explain what the agent is doing before asking Sidecar about it.

## Human study or evaluation design

The authors ran a two-stage human-centered study. First, a **formative interview study** with 12 people who use agentic tools daily, to characterize how they currently experience and handle agent waits. Based on those findings, they built the Sidecar prototype and ran a **controlled within-subjects evaluation** comparing task sessions with Sidecar against a no-Sidecar baseline, on the same tasks, with the same participants.

## Participants and study setting

Real, self-identified daily users of agentic AI tools took part in both stages — 12 for the formative interviews, and a separate (or overlapping; not confirmed from sources used) 16 participants for the controlled within-subjects evaluation, which was run as a lab-style study rather than a field deployment.

## Experiments or benchmarks

There is no public benchmark or dataset here; this is a custom, researcher-built comparison. Each of the 16 evaluation participants completed two realistic agent-delegated tasks — prototyping a small web application and generating a short video — once with Sidecar available and once without, with both the agent logs and self-reported ratings captured for each condition.

## Main results

**Claimed/demonstrated by the authors:** Wait durations were statistically indistinguishable between conditions (reported medians of 76 seconds for the baseline versus 72 seconds with Sidecar) — so Sidecar didn't make the agent faster or slower, it changed what people did while waiting. Self-reported attention fragmentation was significantly lower with Sidecar (reported median 3.0 versus 6.0 on the study's rating scale, p=.018). Logged behavior showed participants spent far less of their wait time away from the agent's tab with Sidecar than without it (reported as roughly 13% versus 35% of wait time). Sidecar's ambient notes also reportedly helped some participants notice that their own original instructions to the main agent had been underspecified. A more qualified finding: suggestions worked best when closely tied to the agent's immediate next step, while suggestions that looked too far ahead or appeared too often increased participants' cognitive load rather than helping.

## Effects on human performance, trust, workload, safety, or decision quality

The demonstrated effect is primarily on **attention and task-switching behavior**: less self-reported fragmentation and a large drop in time spent away from the agent's tab during waits. There's a secondary, more qualitative signal on **decision quality** — ambient surfacing of the agent's implicit decisions reportedly helped some participants catch places where they'd under-specified the task. There is also an important caveat on **workload**: when Sidecar's suggestions ran ahead of the agent's current step or appeared too frequently, participants reported it added cognitive load rather than reducing it, so the benefit is conditional on how well the suggestions are calibrated, not automatic. No standardized trust or safety instrument was reported in the sources used for this summary.

## What is genuinely new

**Authors' claim:** that the "micro-wait" — the specific, minutes-long gap created by a single agent turn — deserves its own interaction-design treatment, distinct from either classic system-delay research or full agent-oversight interfaces, and that a context-aware, in-tab companion is one viable answer.

**Demonstrated:** a real within-subjects comparison, with real daily agent users, showing reduced self-reported attention fragmentation and a large reduction in tab-switching behavior when Sidecar was available, alongside a concrete, actionable finding about *when* ambient suggestions help versus hurt.

**This session's interpretation:** this is a tightly scoped empirical first look at a problem that will only grow more common as agent turns get longer and more agentic tools reach daily use — but the evidence comes from a small (N=16), two-task lab study, so how well the attention-fragmentation benefit holds up in people's actual day-to-day work, across other kinds of agents and longer waits, remains an open question rather than something the paper itself demonstrates.

## Limitations and open questions

The evaluation is a small (N=16), two-task lab study rather than a field deployment, so ecological validity over days or weeks of real use is untested. The attention-fragmentation measure is self-reported on a study-specific scale whose validation is not confirmed from the sources used here. This session could not independently verify the full statistical reporting (e.g., effect sizes, exact test details) beyond what secondary sources quoted, since arxiv.org was unreachable from this environment. No peer-reviewed venue, code repository, or project page was found.

## Practical implications

For anyone building products around agents with multi-minute turns — coding assistants, video- or image-generation tools, research agents — the paper offers a concrete design pattern: give people a companion that shares the main agent's context and stays close to its current step, rather than a general-purpose chat or a suggestion engine that ranges freely. Calibrating *how far ahead* and *how often* a companion speaks up appears to matter as much as giving the companion full context in the first place.

## Why you should care

If you use or build any tool where an AI agent takes real, uninterruptible time to do multi-step work, you already live with "micro-waits" — the minute where you're not quite blocked, but not quite free either. This paper is among the first to study that specific moment with real users and a working system, and it gives a concrete, testable idea (an in-context companion, tightly scoped to the agent's current step) for what to build instead of just a spinner.
