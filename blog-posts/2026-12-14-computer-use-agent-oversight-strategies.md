# When Should a Human Step In on an AI Agent? Four Oversight Designs, Put to the Test

**Paper title:** Comparing Human Oversight Strategies for Computer-Use Agents
**Authors:** Chaoran Chen, Zhiping Zhang, Zeya Chen, Eryue Xu, Yinuo Yang, Ibrahim Khalilov, Simret Araya Gebreegziabher, Yanfang Ye, Ziang Xiao, Yaxing Yao, Tianshi Li, Toby Jia-Jun Li (author order and affiliations as listed in secondary sources indexing the arXiv page; not independently re-confirmed against the primary PDF in this session)
**Publication date:** first posted 2026-04-06 (arXiv v1); a v2 revision also exists
**Venue:** arXiv preprint (peer-reviewed venue, if any, not confirmed in this session)
**Paper link:** https://arxiv.org/abs/2604.04918
**Code link:** Not available (no repository found during this session's research)
**Project page:** Not available
**Date added:** 2026-12-14

> **A note on sourcing:** this session's network access to arxiv.org was blocked by the environment's network policy, so the primary PDF could not be opened directly. This summary is built from multiple independent secondary sources (arXiv HTML/PDF mirrors indexed by search, a DBLP author listing, and a paper-mirror site) that quote the abstract and results, cross-checked against each other for consistency. The paper itself is a freely available arXiv preprint. The specific figures below (e.g., "29 of 138 problematic actions," "48 participants," "192 sessions") were consistent across the independent sources checked, but should be treated as well-corroborated rather than independently verified against the primary text — check the paper directly before citing them precisely.

---

## The problem the paper addresses

"Computer-use agents" — AI systems that can see a screen and click, type, and navigate like a person — are now shipping as real products (Claude's Computer Use, OpenAI's Operator, Microsoft's Magentic-UI, among others). Each of these products makes a different bet about how much a human should watch and interrupt the agent while it works. Some ask for approval before almost every action. Others run mostly on their own and only check in occasionally. Nobody had directly compared these designs against each other, on the same tasks, with the same people, to see which actually helps a human catch mistakes before they cause harm.

## Why this problem matters

An agent that can control a real computer can also make real mistakes — sending an email to the wrong person, buying the wrong item, deleting a file, submitting a form with wrong data. The entire point of "human oversight" is to catch these mistakes before they execute. But oversight has a cost: if a human has to approve every single click, the agent isn't saving anyone time. If the human barely has to look, mistakes slip through. Companies are currently choosing among these designs largely by intuition or convention rather than evidence. This paper tries to replace that intuition with data.

## What makes the system agentic

The systems under study are genuine computer-use agents: LLM-driven systems that perceive a live webpage, decide on a multi-step plan, and then execute that plan by directly operating a browser — clicking buttons, filling in forms, navigating between pages — while reading back the results of each action to decide what to do next. This is squarely "agentic" under this project's working definition: a central LLM, a goal, multi-step planning and action, interaction with an external environment (a real website), and evaluation of the *agent's* behavior rather than just the quality of a single response.

## How humans and the AI agent collaborate

The paper studies four different oversight *designs* for the same underlying kind of agent, each changing when and how a human can step in:

1. **Action Confirmation** (modeled on Claude's Computer Use) — the agent proposes one action at a time and waits for explicit human approval before executing it.
2. **Risk-Gated** (modeled on OpenAI's Operator) — the agent runs mostly autonomously and only pauses to ask the human when it judges an action to be risky.
3. **Supervisory Co-Execution** (modeled on Magentic-UI) — the human reviews and can edit the agent's *plan* up front, then the agent executes with the human supervising in the background.
4. **Structurally Enriched** — the authors' own design, which combines reviewing the plan up front *and* keeping action-level checkpoints during execution.

Each of the 48 participants used all four designs on live websites, giving 192 human-agent sessions in total.

## What role the human plays

The human is the safety backstop. Depending on the condition, they review a proposed plan before it runs, approve or reject individual actions as they come up, or are pulled in only when the agent flags something as risky. Across every condition, the human's job is the same: notice when the agent is about to do, or has just done, something wrong, and stop it or undo it.

## What role the AI agent plays

The agent is the one actually operating the computer — planning the sequence of steps needed to complete a task, carrying them out directly in a web browser, and (depending on the condition) deciding for itself whether a given action is risky enough to flag to the human.

## How control, initiative, and decisions are shared

This is the paper's central axis. The authors frame the four designs along two dimensions: **delegation structure** (does the agent default to asking first, or acting first and explaining later?) and **engagement level** (does the human engage with the agent's *plan*, its individual *actions*, or both?). Three of the four designs are "agent-led" — the agent takes the initiative and the human reacts — while only one (Action Confirmation) puts the human fully in control of every step. The paper is explicitly about where, exactly, to put the line between the two.

## The paper's main idea

The authors' main claim is that oversight quality isn't about *how much* control a human has, but about whether that control shows up at the right moment, with the right information, for the kind of mistake that's actually about to happen. A design that asks for approval constantly can still fail if people stop paying close attention; a design that only steps in for "risky" actions can still fail if the agent misjudges what's risky.

## How the approach works

The authors built a live web environment in which the same underlying computer-use agent could be wrapped in each of the four interaction designs. The 48 participants each worked through tasks under all four designs (within-subjects), while the researchers logged every agent action, every human intervention, and whether the action that executed was later judged "problematic." They supplemented this quantitative log data with qualitative observation/interview methods — a mixed-methods design — to understand not just *whether* people caught mistakes, but *why* they did or didn't.

## Human study or evaluation design

This is a genuine human-subjects study, not a simulated-user benchmark: 48 real participants completed tasks with a live, acting computer-use agent across 192 sessions (48 participants × 4 oversight conditions), with researchers measuring actual intervention behavior and actual outcomes rather than modeling what a person might do.

## Participants and study setting

48 participants, each working in a live web environment where a real computer-use agent carried out tasks on their behalf under all four oversight conditions. This session could not confirm further demographic or recruitment details (e.g., professional background, compensation, recruitment platform) from the primary text.

## Experiments or benchmarks

The core "experiment" is the controlled comparison of the four oversight conditions across the 192 sessions, with the agent's actions during each session logged and later classified as problematic or not. This is not a comparison against a standard public benchmark (e.g., a fixed leaderboard task suite) but a live, controlled human-in-the-loop study purpose-built for this question.

## Main results

Across the 192 sessions, 138 problematic actions reached the point of execution, and participants blocked only 29 of them — about 21% — with no reliable difference in that block rate across the four oversight designs. The oversight *design* did change how often problematic actions arose in the first place, but it did not reliably change whether a person, once facing one, actually caught and stopped it. The authors also report that control often arrived either too early (before there was enough context to judge the action) or too late (after the action was effectively irreversible), that reviewing a plan up front reduced actions the agent hadn't planned for but left other kinds of risk unaddressed, that upfront plan review seemed to discourage people from scrutinizing execution later, and that no single one of the four designs was uniformly best across different kinds of tasks.

## Effects on human performance, trust, workload, safety, or decision quality

The paper's central human-related outcome is **intervention success / safety**: whether a human notices and blocks a problematic action before it executes. The reported ~21% block rate — essentially flat across all four designs — is the headline number. A related, more qualitative finding is about decision quality: the authors report that even when a person did step in at the right moment, they tended to judge whether the agent had done what was *asked* (correctness) rather than whether the action could cause *harm* (safety) — a calibration gap between what oversight is meant to catch and what people actually evaluate in the moment.

## What is genuinely new

The clear contribution is the first (to this project's knowledge) controlled, same-task, same-participants comparison of several real-world computer-use-agent oversight designs, modeled directly on shipping products (Claude Computer Use, OpenAI Operator, Magentic-UI) rather than toy conditions invented for the study. The finding that *none* of the four designs reliably raised the rate at which people actually caught and stopped bad actions is a genuinely uncomfortable result for an industry that has mostly assumed "more human-in-the-loop" or "smarter risk-flagging" straightforwardly makes agents safer.

## Limitations and open questions

By the authors' own apparent framing (as relayed through secondary sources): the two design dimensions (delegation structure and engagement level) were not fully factorially crossed, so some combinations other than the four studied remain untested; the live-web-task setting, while realistic, is still a study environment rather than people's own accounts and workflows; and the paper leaves open exactly what a design would need to look like to close the "correctness vs. safety" judgment gap it identifies. This session also could not verify the exact statistical tests, participant demographics, or full discussion section against the primary PDF.

## Practical implications

For teams building or deploying computer-use agents, the clearest takeaway is that simply bolting on "ask for approval" or "flag risky actions" is not, by itself, a reliable safety mechanism — the 21% catch rate held regardless of which of the four designs was used. The more actionable signal is the authors' diagnosis of *why*: oversight needs to be timed and framed around the specific moment a given risk becomes visible, and needs to nudge people toward judging potential harm, not just whether the agent is doing what it was told.

## Why you should care

As agents that can directly operate real software move from demos into everyday products, the question of how to keep a human meaningfully in control stops being theoretical. This paper is a direct, empirical gut-check on an assumption much of the industry is currently building on — that putting a human "in the loop" is enough to make these systems safe — and its answer, at least for the four leading designs tested, is a clearly demonstrated "not necessarily."

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"Comparing Human Oversight Strategies for Computer-Use Agents"** (arXiv 2604.04918, Apr 2026) — **Selected.** Human–AI collaboration relevance 5/5 (the entire study is a controlled comparison of human-oversight *designs* for agentic systems — exactly this project's priority topic of human oversight and shared control). Strength of real human evaluation 5/5 (48 real participants, 192 live sessions with a genuinely acting computer-use agent, mixed quantitative + qualitative methods — not a simulated-user proxy). Agentic AI relevance 5/5 (a real LLM-driven computer-use agent performing multi-step planning and execution in a live web environment, modeled directly on shipping products). Methodological quality 4/5 (within-subjects comparison across four theoretically motivated conditions, with both log-based quantitative outcomes and qualitative observation; the two design dimensions were not fully factorially crossed). Practical relevance 5/5 (directly informs the oversight-UI design choices already shipping in Claude Computer Use, OpenAI Operator, and Magentic-UI). Recency 1/3 (first posted Apr 2026, not within the last 30 days). Selected because no other candidate found this run combined a comparably strong, genuinely agentic system with a comparably rigorous real-human-participant evaluation of oversight.
2. **"Within the MDT Room: Situated in Multidisciplinary Team-Grounded Agent Debate for Clinical Diagnosis"** (arXiv 2603.28393, Mar 2026) — Rejected. Strong agentic relevance (multi-agent LLM debate for rare-disease diagnosis) and a real clinician-facing collaboration angle (a workspace letting clinicians inspect, intervene in, and guide agent reasoning), but the available abstract/secondary sources only state that "evaluation demonstrates the effectiveness of MDTRoom" without confirming participant count, study design, or quantitative rigor — too thin to confirm a strong real-human-evaluation score against the better-documented winner.
3. **"What to Delegate, What to Preserve: Human Preferences for Agentic AI Across Everyday Life and Work"** (arXiv 2611.09730, Nov 2026) — Rejected. A large, real survey (289 US adults) directly on this project's delegation theme, but participants reported *hypothetical* preferences about delegation scenarios rather than interacting with an actual multi-step, tool-using agent — agentic AI relevance is too weak (no running agentic system under study) to clear this project's bar.
4. **"Human-AI Collaboration at Scale: Task Criticality, Agency, and Friction across 250,000 Conversations"** (arXiv 2611.09902, Nov 2026) — Rejected. A large-scale, real-usage analysis (249,834 real Claude conversations) with a genuine human-agency angle, but the conversations analyzed appear to be general chatbot interactions rather than specifically multi-step, tool-using agentic sessions — agentic AI relevance (~2/5) falls short of this project's minimum.
5. **"Learning When a Robot Should Ask For Help: Adaptive Intervention Requests in Human-Robot Teaming"** (arXiv 2611.31925, Nov 2026) — Rejected. A real 20-participant human-robot teaming study with a directly relevant "asking for help" mechanism, but the robot's help-seeking policy is learned via a POMDP/Conservative-Q-Learning approach rather than being LLM-driven, so it does not meet this project's working definition of *LLM-based* agentic AI.
6. **"Beyond 'AI Helps Humans': Decision-Targeted Evaluation Design for Human-Agent Teams in the Agentic Era"** (arXiv 2609.05527, Sep 2026) — Rejected. A large real-world clinical evaluation (6 settings, 8,723 reads) with a genuine human-decision-quality angle, but the "agent" side reads as a decision-support/classification model rather than a clearly multi-step, tool-using LLM agent — agentic AI relevance is ambiguous and likely too weak relative to the winner's unambiguous computer-use agent.

The selected paper was chosen because it is the only candidate this run combining (a) a real, well-documented human-subjects study (48 participants, 192 sessions) measuring actual intervention behavior rather than preferences or simulated outcomes, (b) an unambiguously agentic, multi-step, tool-using system modeled on real shipping products, and (c) a finding — a flat ~21% catch rate across all four tested oversight designs — that is both rigorous and immediately actionable for anyone designing human-oversight mechanisms for agentic AI. Its main weakness is recency (first posted in April 2026, so outside the last-30-days window), which is disclosed above and was outweighed by its clear lead on every other scoring dimension among the candidates found in this run.
