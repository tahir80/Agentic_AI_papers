# "Wait, Can It Do That?" How Developers Actually Decide Whether to Let an AI Agent Act

**Paper title:** Let the Agent Do It? How Software Practitioners Understand and Make Permission Decisions in Agentic AI Assistants
**Authors:** Larissa Salerno, Haoyu Gao, Gregory Gay, Alexander Serebrenik, Philipp Leitner (affiliations not independently confirmed from sources used)
**Publication date:** 2026-10-05 (arXiv v1, cs.SE)
**Venue:** 14th Workshop on Software Visualization, Maintenance and Evolution (VEM 2026), part of CBSoft 2026, São Paulo, Brazil — reportedly received the workshop's Best Paper Award (not independently confirmed beyond search-indexed summaries); peer-reviewed workshop status, not a full conference/journal
**Paper link:** https://arxiv.org/abs/2610.06047
**Code link:** Replication package reportedly at https://anonymous.4open.science/r/ai-agents-permission-replication-1FA6/ (anonymized study materials, interview coding artifacts, survey-to-code mapping, aggregate survey results; link not independently verified by this session)
**Project page:** Not available
**Date added:** 2026-12-06

> **A note on sourcing:** this session's direct network access to arxiv.org and related mirrors was blocked by the environment's network policy, so the full PDF could not be opened directly. This summary is built from the paper's abstract, conclusion, and other excerpts as they surfaced across several independent web searches, cross-checked against each other for consistency on title, author list, methodology, and core claims. The paper itself is a freely available, open-access arXiv preprint. Treat exact figures and quotes below as indicative of what search-indexed excerpts report, not as independently verified against the full text — check the paper directly before citing specific numbers.

---

## The problem the paper addresses

AI coding assistants like Claude Code, GitHub Copilot, and Codex no longer just suggest code — they increasingly act on their own: editing files, running shell commands, installing packages, hitting external APIs. Most of these tools ask the developer for permission before doing something consequential. But nobody had carefully studied *how developers actually reason through those approval moments* — what they think the agent is about to do, what makes them say yes or no, and where their mental model of the agent's behavior breaks down. The paper calls this out directly: "little is known about how practitioners make permission decisions while still benefiting from agent autonomy."

## Why this problem matters

Every "approve this action?" prompt is a tiny, repeated bet: trust the agent and keep moving, or stop and check. If developers are approving based on incomplete or wrong assumptions about what an agent is doing — which files it's touching, what data it can see, what it does in the background — then the permission system isn't really providing safety, just the feeling of it. As agentic coding tools get woven into daily professional workflows, understanding (and fixing) the gap between what developers *think* they're approving and what's *actually* happening becomes a practical, not academic, concern.

## What makes the system agentic

The paper doesn't build a new agent — it studies real, already-deployed agentic AI assistants (the kind practitioners use day-to-day, such as Claude Code, Copilot, and Codex-style coding agents) that autonomously plan and execute multi-step actions: editing files, running commands, accessing external resources, and making decisions about how to carry out a task rather than just producing a single suggestion. The object of study is exactly the kind of goal-directed, multi-step, tool-using behavior that separates these assistants from a plain code-completion model.

## How humans and the AI agent collaborate

Collaboration happens at the **permission boundary**: the agent proposes or attempts an action, and the human decides, in the moment, whether to let it proceed. The paper treats this not as a one-off technical gate but as an ongoing judgment call that practitioners make repeatedly throughout a session, shaped by what they can observe, what they assume, and how much attention they have left to give.

## What role the human plays

The human is the **approver and risk-assessor** — the person who has to translate an abstract sense of "is this okay?" into a concrete allow/deny decision, often under time pressure, with partial visibility into what the agent is actually doing behind the scenes (its reasoning, its data access, background steps it already took). Practitioners build their understanding of the agent mostly from what they can directly observe and review; what happens off-screen stays comparatively opaque to them.

## What role the AI agent plays

The agent is the **actor requesting scope** — it proposes actions (file edits, commands, tool calls, external access) that it believes serve the task, and it is the thing whose behavior and trustworthiness the human is implicitly rating every time a permission prompt appears. The paper's premise is that the agent's actions carry risk that varies by scope, reversibility, and fit with the task at hand, and that this variation is exactly what a good permission system should surface to the human.

## How control, initiative, and decisions are shared

Initiative to propose actions sits with the agent; final authority to let an action execute sits with the human, at least in principle. In practice, the paper finds this split is leaky: familiarity with an agent, time pressure, and fatigue erode how carefully people actually exercise that authority, so "human approval" degrades in practice even when it remains in place on paper. Control is nominally shared at every permission checkpoint, but how meaningfully it's shared depends on how much attention and clarity the human actually brings to that moment.

## The paper's main idea

Rather than proposing a new permission mechanism, the authors' core contribution is an **empirically grounded account of practitioners' mental models and decision logic** around agent permissions: what information they use (or lack), which factors drive approval versus hesitation, and where current tooling fails to support good decisions. From this, they derive concrete design recommendations — e.g., making consequential actions easier to review, making reversibility of an action clearer up front, separating what an agent is *permitted* to do from what the user actually *intended* in a given task, and not treating a user's past approvals as a stable, generalizable preference.

## How the approach works

The study used a **sequential mixed-methods design**: first, semi-structured interviews with practitioners who use agentic AI assistants, used to surface candidate themes and factors in how people reason about permissions; then, a larger survey built from those interview findings, used to check how broadly the interview themes held and to quantify behaviors like how practitioners review agent actions (e.g., reportedly, most survey respondents said they manually review the agent's changes, and a majority also check the agent's reasoning trace, logs, or trajectory before or after approving).

## Human study or evaluation design

This is a genuine **human-subjects, practitioner-centered study**, not a benchmark or simulated-user evaluation: real software practitioners were interviewed about their lived experience approving/denying real agentic AI assistant actions, and a separate, larger sample of practitioners then validated and quantified those themes via survey.

## Participants and study setting

**18 practitioners** participated in the initial interview phase (people who actively use AI coding/agent tools in their work), followed by a **survey of 115 practitioners** built from the interview findings. Exact demographics, recruitment channels, and company/seniority breakdowns were not confirmed from the sources used in this session.

## Experiments or benchmarks

There is no automated agent benchmark here — the "evaluation" is entirely about practitioner cognition and behavior: how people describe reasoning about permission decisions (interviews) and how widely those patterns of reasoning and behavior generalize across a larger sample (survey).

## Main results

Reported findings, per search-indexed excerpts:
- Practitioners' understanding of an agent's behavior comes mainly from what they can **directly observe and review**; the agent's internal reasoning, background data use, and other non-visible activity remain comparatively murky to them.
- **Permission decisions hinge on several factors together**: the scope and risk of the proposed action, whether the action fits the task at hand, the practitioner's familiarity with the specific agent/tool, and the environment the agent is operating in (e.g., a sandboxed test setup versus a production system).
- Monitoring intensity isn't constant — it shifts with **perceived task risk, trust built up in the agent over time, and situational factors like time pressure and fatigue**, which tend to push people toward faster, less scrutinized approvals.
- A majority of surveyed practitioners reported actively reviewing agent-proposed changes (manually inspecting diffs) and/or checking the agent's reasoning trace or logs before or after approving, rather than approving blind — though this self-reported vigilance coexists with the fatigue/familiarity effects noted above.

## Effects on human performance, trust, workload, safety, or decision quality

The paper's central human-related finding is about **decision quality and safety under realistic conditions**: practitioners' permission judgments are not purely rule-based risk assessments — they're shaped by trust accumulated with a specific agent, by how well an action seems to fit the current task, and by human factors like time pressure and fatigue that can erode scrutiny even when risk is nominally unchanged. In other words, the same person may approve the "same kind" of action differently depending on how tired, rushed, or habituated to the tool they are at that moment — a trust/reliance calibration finding with direct safety implications, grounded in what real practitioners reported about their own behavior rather than inferred from logs alone.

## What is genuinely new

Prior permission-system work (cited in the surrounding literature) has largely focused on technical mechanisms — access control models, enforcement architectures, policy languages. This paper's distinct contribution is putting **practitioners' own reasoning and behavior** at the center: a grounded, interview-plus-survey account of what actually drives a human's yes/no in the moment, and design recommendations (separating permitted actions from inferred intent, surfacing reversibility, not treating approval history as a stable preference signal) that follow directly from that empirical picture rather than from first-principles security design.

## Limitations and open questions

The survey sample (115 practitioners) likely over-represents people with strong opinions or experiences around agent permissions, a self-selection risk the authors appear to flag themselves. The study captures self-reported behavior and stated reasoning rather than directly observed, in-the-wild permission decisions, so there may be a gap between what practitioners say drives their approvals and what actually does in real time. Exact participant demographics, company context, and statistical details of the survey analysis were not confirmed from the sources used in this session, and the paper's formal "threats to validity" section was not retrievable from available excerpts.

## Practical implications

For anyone building or configuring agentic coding/task assistants, the paper's recommendations are directly actionable: make the consequences and reversibility of a proposed action visible at the moment of approval (not just the action's literal command); design permission systems that distinguish "what the agent is technically allowed to do" from "what the user meant by this task," so overly broad permissions don't get exercised in situations where they weren't intended; and avoid treating a user's past pattern of approvals as a stable, transferable preference — since trust, familiarity, task fit, and fatigue all shift what the same person will approve from one moment to the next.

## Why you should care

This paper is a reminder that "a human has to approve it" is not automatically meaningful oversight — it's only as good as the human's actual understanding, attention, and incentives in that specific moment, and those are shaped by factors (fatigue, familiarity, time pressure) that have nothing to do with the agent's technical capability. If you use, build, or manage agentic coding tools, this is grounded evidence — from the people actually making these calls every day — about where today's permission prompts help and where they quietly fail.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"Let the Agent Do It? How Software Practitioners Understand and Make Permission Decisions in Agentic AI Assistants"** (arXiv 2610.06047, Oct 2026) — **Selected.** Human–AI collaboration relevance 5/5 (the entire study is about how humans exercise oversight/control at agent-permission checkpoints). Strength of real human evaluation 4/5 (18 real practitioner interviews + a 115-practitioner survey, both grounded in real agentic-assistant usage; self-reported rather than directly observed behavior, so not a 5). Agentic AI relevance 4/5 (studies real, deployed, multi-step, tool-using/acting agentic assistants — Claude Code, Copilot, Codex-style tools — though the paper itself doesn't build a new agent). Methodological quality 4/5 (sequential mixed-methods design, interview-derived survey instrument, reportedly won a workshop Best Paper Award). Practical relevance 5/5 (directly actionable design guidance for permission systems already deployed at scale). Recency 2/3 (~2 months old; no equally strong real-human-study candidate was found within the last 30 days).
2. **"Knowing When to Intervene: Causal Evaluation of AI Agents"** (arXiv 2611.09792, Nov 2026) — Rejected. A methodologically strong causal-inference framework for estimating the value of intervening in agent trajectories (tested on τ-bench Retail, ToolSandbox, ImpossibleBench), explicitly relevant to human oversight of agents, but no real human participants evaluate or exercise the interventions — it is a computational framework, not a human-subjects study. Weaker on "strength of real human evaluation" (0/5) than the selected paper.
3. **"BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents"** (arXiv 2612.04538, Dec 2026) — Rejected. Very recent and squarely about agents deciding whether to escalate actions to humans in a regulated domain, but it is a synthetic-scenario benchmark evaluating LLM agents' escalation decisions, not a study involving real human participants or real human escalation behavior.
4. **"Following Delegation Traces to Study Human Oversight in Interaction with Multimodal AI"** (arXiv 2610.21948, Oct 2026) — Rejected. A genuine human-subjects study (56 real, AI-literate participants, 392 trials) measuring trust and delegation-policy choices, but the underlying system is single-turn multimodal video question-answering rather than a multi-step, tool-using agent — it falls below this project's 3/5 minimum bar for agentic AI relevance.
5. **"What to Delegate, What to Preserve: Human Preferences for Agentic AI Across Everyday Life and Work"** (arXiv 2611.09730, Nov 2026) — Rejected. A real survey of 289 U.S. adults, but it measures stated preferences about hypothetical agentic-AI use cases rather than evaluating an actual agent system that plans and acts — it fails the "system pursues a goal / performs multi-step action" requirement for agentic AI.

The selected paper was chosen because it is the strongest candidate combining (a) a real, multi-method human-subjects study of practitioners (not a stated-preference survey about hypothetical systems, and not a simulated-user benchmark) with (b) a system under study that is unambiguously agentic (real-world, multi-step, tool-using coding/task assistants), on a topic — human oversight and permission/approval decisions for autonomous agent actions — squarely within this project's priority categories (human oversight of autonomous/semi-autonomous agents, calibrated trust and appropriate reliance). No paper published within the strict last-30-day window matched this combination of real human evaluation and clear agentic relevance as well as this one did; the two most recent, non-duplicate candidates found (Knowing When to Intervene; BankGateBench) both lack a real-human-subjects component.
