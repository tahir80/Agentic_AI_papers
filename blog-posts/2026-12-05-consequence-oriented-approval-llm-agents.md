# "Approved, Approved, Approved... Oh No": Why Checking AI Actions One at a Time Can Still Let Something Bad Happen

**Paper title:** When a Permitted Action Completes a Forbidden Workflow: Designing Consequence-Oriented Approval for LLM Agents
**Authors:** S M Asif Hossain, Ruksat Khan Shayoni, Md Kishor Morol, M F Mridha
**Publication date:** 2026-11 (arXiv v1)
**Venue:** arXiv preprint (cs.HC / cs.AI); no peer-reviewed venue confirmed
**Paper link:** https://arxiv.org/abs/2611.28454
**Code link:** Not available (no public repository found during this session's research)
**Project page:** Not available (none found during this session's research)
**Date added:** 2026-12-05

> **A note on sourcing:** this session's direct network access to arxiv.org and related mirrors was blocked by the environment's network policy, so the full PDF could not be opened directly. This summary is built from the paper's abstract and HTML excerpts as they surfaced across several independent web searches, cross-checked against each other for consistency on title, author list, and core claims. The paper itself is a freely available, open-access arXiv preprint. Some exact numbers below (e.g., the unsafe-approval rates) come from search-indexed excerpts rather than the full text, and the authors reportedly flag the main between-condition difference as statistically uncertain — treat the specific figures as indicative, not verified, and check the paper directly before citing them.

---

## The problem the paper addresses

Today's AI coding and task agents increasingly ask a person for a thumbs-up before doing something consequential — deleting a file, sending data somewhere, running a command. The trouble, the authors argue, is that these approval prompts almost always show you only the *next single step*, stripped of the steps that came before it. A request like "write this summary to a shared folder" can look completely harmless by itself — until you realize the file was quietly assembled, two steps earlier, from data the user explicitly said should never leave their machine. Each individual step was "permitted." The *workflow* those permitted steps add up to was forbidden. The paper calls this a **cumulative authorization failure**: safety problems that only exist in the connections between actions, which a one-step-at-a-time approval prompt is structurally unable to show you.

## Why this problem matters

This isn't a hypothetical corner case — it's close to how approval prompts already work in widely used coding and computer-use agents, and the authors note that users tend to approve the overwhelming majority of prompts they see (a pattern other work on AI coding agents has also observed). If the thing people are approving is, by design, too narrow a window to reveal the risk, then "human approval" becomes a safety theater: it feels like oversight, but it doesn't actually catch the failure mode it exists to catch. As agents are trusted with longer, multi-step jobs — refactoring code, managing files, handling data across several tools — the gap between "what was shown" and "what actually happened across the whole task" only grows.

## What makes the system agentic

The system under study is a **tool-using LLM agent executing multi-step workflows**: it takes actions (file operations, data handling, tool calls) in sequence, where later actions build on the artifacts and side effects of earlier ones. The paper isn't evaluating the agent's one-shot text output — it's evaluating what happens when that agent's *sequence of actions* is monitored and gated for approval over time, which is exactly the kind of multi-step, acting-in-an-environment behavior that separates an agent from a chatbot.

## How humans and the AI agent collaborate

The collaboration happens at **approval checkpoints**: before a proposed action executes, a human reviewer is shown information about it and must approve or deny it. What differs across the paper's conditions is *how much of the action's history and consequences* the human actually gets to see — ranging from the bare next step, to richer views that add the action's arguments, relevant policy information, and finally a view that traces the action's consequences back through the workflow that produced it.

## What role the human plays

The human is the **gatekeeper** — the last line of defense who must decide, often quickly and from incomplete information, whether to let an agent's proposed action through. The paper's whole premise is that this gatekeeper role is only as good as the evidence the interface gives the person doing it; it studies how reviewers' decisions change depending on what they're shown, not just whether they decide "correctly."

## What role the AI agent plays

The agent proposes actions as part of a longer task and, critically, its actions and their lineage (which artifacts and prior steps led to this action) are tracked by a separate, trusted **monitor**. The monitor's job is to reconstruct how a pending action connects to everything that happened before it, so that a cumulative violation — one that's invisible if you only look at the current step — can be surfaced as evidence at the point of approval.

## How control, initiative, and decisions are shared

Initiative to act stays with the agent; final authority to let an action execute stays with the human. What the paper manipulates is the **quality of the shared picture** both are working from: a bare chronological log of past actions versus a monitor-generated summary that explicitly states the consequence a pending action would complete. Control is nominally always "shared" in the sense that nothing executes without sign-off — the paper's point is that this shared control is only meaningful if the evidence behind it is adequate.

## The paper's main idea

The authors' core proposal is the **Cumulative Consent Ledger (CCL)**: an approval interface built around a trusted lineage-tracking monitor that doesn't just log what happened, but actively flags when a pending action would complete a workflow the user had forbidden — showing the reviewer the *consequence*, not just the next raw step. The design is meant to directly target cumulative authorization failures rather than relying on a reviewer to mentally reconstruct a multi-step history from a plain log.

## How the approach works

A monitor tracks the lineage of artifacts and actions as an agent works through a task — which data fed into which output, and which prior steps a pending action depends on. When the agent proposes an action, CCL uses that lineage information to generate a consequence-oriented summary, distinguishing cases where there's clear evidence of a forbidden outcome from cases where there's merely insufficient evidence either way. The reviewer sees this consequence summary (rather than, or in addition to, a raw action-by-action log) and decides whether to approve.

## Human study or evaluation design

The authors ran a **between-subjects user study with four approval-interface conditions**, built up from a conventional "next step only" baseline toward progressively richer views (adding action arguments, policy context, and finally the full consequence-oriented CCL view), plus a chronological-log condition matched to carry equivalent evidence in a different format. Each participant used one interface and made a series of approval/denial decisions over simulated agent action requests, some of which were safe and some of which encoded a cumulative authorization violation.

## Participants and study setting

**80 real human participants** (not simulated personas), with roughly 20 per condition, making approval decisions in a controlled study — **960 approval decisions in total** (80 participants × 12 decisions each). This is a genuine human-subjects experiment, not a benchmark run against synthetic users.

## Experiments or benchmarks

Alongside the human study, the authors separately evaluated the lineage-tracking monitor itself as an automated execution gate, reportedly checking its ability to correctly flag violating checkpoints (the authors report detecting a large majority — roughly 89% — of a set of 120 violating checkpoints in this system-level evaluation, separate from the human-decision study).

## Main results

Reported (per search-indexed excerpts, not independently verified against the full text): reviewers using the consequence-oriented CCL view approved unsafe requests at a notably lower rate (around 24%) than reviewers using a chronological log of the same underlying evidence (around 33%) — but the authors reportedly caution that this specific between-condition gap was statistically uncertain given the study's size, so it should be read as a suggestive, not conclusive, effect.

## Effects on human performance, trust, workload, safety, or decision quality

The outcome of interest is **decision quality/safety**: whether a human reviewer approves an action that, in combination with prior steps, violates a rule the user set. The headline finding the authors report is that showing consequences rather than a raw log *seems* to reduce unsafe approvals, though they flag the effect's statistical strength as uncertain rather than claiming a confirmed, robust improvement — an important caveat for a paper centered on this exact question. No workload or trust measures beyond approval accuracy were found in available excerpts.

## What is genuinely new

The paper's clearest contribution is naming and operationalizing **cumulative authorization failure** as a distinct interaction-design problem (not just a security-engineering one): it is a failure of what evidence a human approver is shown, not necessarily of the underlying access-control logic. The Cumulative Consent Ledger and its lineage-tracking monitor are a concrete, tested design response, and the 80-participant, 960-decision study is a real (if modest) empirical test of whether that response changes human approval behavior.

## Limitations and open questions

By the authors' own apparent framing, the central human-study result (lower unsafe-approval rate with CCL vs. chronological log) was statistically uncertain, so it should not be treated as a settled finding. The study used simulated action requests in a controlled setting rather than participants' own real, high-stakes workflows, and it's unclear from available excerpts whether participants were domain experts or general crowdworker-style reviewers. A consequence summary generated by a monitor also introduces a new point of trust — reviewers are now trusting the monitor's account of lineage rather than directly verifying it themselves, which the authors reportedly acknowledge as a tradeoff rather than a free win.

## Practical implications

For anyone designing "approve this agent action" interfaces — in coding agents, computer-use agents, or any tool-calling AI system — the practical takeaway is that a per-step approval prompt is not automatically meaningful oversight if it can't show the reviewer how the current step connects to everything the agent already did. Investing in lineage tracking and consequence-level summaries, rather than just more detailed per-step logs, is the design direction this paper argues for.

## Why you should care

As AI agents get trusted with longer, multi-step jobs that touch files, data, and external systems, "a human approved it" is becoming the de facto safety net almost everywhere these agents are deployed. This paper is a direct, empirically grounded challenge to how much that safety net can actually be trusted when the approval interface only ever shows one step at a time — and a concrete, human-tested (if not yet conclusively proven) attempt to fix it.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"When a Permitted Action Completes a Forbidden Workflow: Designing Consequence-Oriented Approval for LLM Agents"** (arXiv 2611.28454, Nov 2026) — **Selected.** Human–AI collaboration relevance 5/5 (the entire paper is about the mechanics of human approval/oversight of agent actions). Strength of real human evaluation 4/5 (80 real participants, between-subjects design, 960 decisions; not domain experts, and the main effect is statistically uncertain, so not a 5). Agentic AI relevance 4/5 (multi-step, tool-using LLM agent whose action sequences and artifact lineage are tracked and gated). Methodological quality 4/5 (controlled, multi-condition design with a matched evidence baseline; honestly reports uncertainty in its headline comparison). Practical relevance 5/5 (directly addresses the approval-prompt pattern already deployed in real coding/computer-use agents). Recency 3/3 (posted within the last month).
2. **"What to Delegate, What to Preserve: Human Preferences for Agentic AI Across Everyday Life and Work"** (arXiv 2611.09730, Nov 2026) — Rejected. Real human respondents (289 U.S. adults, scenario-based survey across 45 use cases), but no actual LLM agent system is built, deployed, or evaluated — it measures stated preferences about hypothetical future delegation. Fails the "system pursues a goal / acts" agentic-AI requirement.
3. **"Measuring the Collaboration, Not the Agent: An Evaluation Framework for Human–AI High-Dimensional Visual Analytics"** (arXiv 2611.06487, Nov 2026) — Rejected. Proposes log-based human–agent collaboration metrics, but by the authors' own account it was tested only against a simulated analyst, not real human participants. Zero strength-of-real-human-evaluation, weaker than the selected paper's 80-participant study.
4. **"AcCoRD: Evaluating User-Agent Collaboration Under Realistic User Preference Dynamics"** (arXiv 2608.27818, Aug 2026) — Rejected. A benchmark for user-agent collaboration, but the "users" are simulated preference-dynamics personas rather than real human participants, which this project's criteria explicitly exclude.
5. **"Human Interventions as Labels: Localizing, Steering, and (Sometimes) Editing the Computations Behind LLM Agent Failures"** (arXiv 2610.21708, Oct 2026) — Rejected. An interesting interpretability angle on agents' "ask vs. act" decisions, but the intervention labels come from a simulated rule-based overseer standing in for a human, not from real human intervention logs; the authors reportedly list applying this to real human logs as future work.
6. **"'Shall We Approve?' Consequence-Aware Approval for Autonomous Coding Agents"** (arXiv 2610.40753, Oct 2026) — Rejected as a close second. Tackles essentially the same problem (consequence-aware approval for coding-agent actions, with sandboxed pre-execution and rollback), but no evidence of a controlled real-human-subjects study was found — its evaluation centers on an automated/independent approver and a benchmark (YoloFS-Ext), making it weaker than the selected paper on strength of real human evaluation.
7. **"Human–AI Collaboration at Scale: Task Criticality, Agency, and Friction Across 250,000 Conversations"** (arXiv 2611.09902, Nov 2026) — Excluded as a **duplicate**: already present in this repository's paper table from an earlier run.

The selected paper was chosen over the alternatives because it is the only candidate combining a clearly agentic, multi-step, tool-using LLM system with a genuine controlled human-subjects study (not a stated-preference survey, not a simulated-user benchmark, not a simulated overseer) of a mechanism — approval/oversight design — that sits squarely within this project's priority topics (human oversight of agents, calibrated trust, appropriate reliance). Its main shortcoming is that its headline quantitative result is reported with acknowledged statistical uncertainty; this is disclosed transparently above rather than overstated.
