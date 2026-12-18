# Teaching a Robot to Share the Work — Without Taking Over

**Paper title:** Dynamic Human-Robot Role Allocation through Entropy-Based Monitoring and LLM Reasoning
**Authors:** Elena Merlo, Marta Lagomarsino, Hamidreza Raei, Arash Ajoudani (affiliation not independently confirmed in this session; the experiments were run at the "HRII Lab," which strongly suggests the Human-Robot Interfaces and Interaction group, consistent with these authors' known research group, but this link was not independently verified from a primary source)
**Publication date:** 2026-11-19 (arXiv v1, cs.RO)
**Venue:** arXiv preprint (peer-reviewed venue, if any, not confirmed in this session)
**Paper link:** https://arxiv.org/abs/2611.26090
**Code link:** Not available (no repository found during this session's research)
**Project page:** Not available
**Date added:** 2026-12-18

> **A note on sourcing:** this session's network access to arxiv.org and every mirror/aggregator site it tried (ar5iv, alphaxiv, semanticscholar, direct curl) was blocked by the environment's network policy, so the primary PDF could not be opened directly. This summary is built entirely from multiple independent web-search snippets that quote the paper's abstract, method description, and results sections (including an HTML-rendered version of the paper indexed by the search engine), cross-checked against each other for consistency. Specific figures below (sample size, demographics, condition labels, survey results) were consistent across the independent sources checked, but should be treated as well-corroborated rather than independently verified against the full primary text.

---

## The problem the paper addresses

When a person and a robot work side by side on a shared physical task — say, assembling something together — someone has to decide who does what, and that decision has to keep changing as the work unfolds. Most existing systems for making that decision are rigid: they compute a plan up front and then hand out fixed assignments, with both the human and the robot locked into a predetermined role. The paper argues this leaves little room for the human to simply decide, in the moment, "I'll take this piece" or "you grab that one" — the system doesn't leave space for human initiative.

## Why this problem matters

Collaborative robots are increasingly deployed in settings like manufacturing and assembly, where the whole point of pairing a person with a robot is to combine human judgment and flexibility with robot strength and precision. If the robot's task-allocation logic is too rigid, it can't adapt when a person wants to take over a step, changes their mind mid-task, or simply works differently from how the system expected. That friction undermines the basic promise of human-robot collaboration: a system that feels like a partner rather than a scripted machine.

## What makes the system agentic

The system is "agentic" in the sense used by this digest because it does more than respond to a single instruction: a large language model (LLM) is used to interpret open-ended, natural-language instructions from the human into structured preferences about how tasks should be divided. Those preferences then feed into a live decision loop that monitors the human's ongoing physical behavior, decides — continuously and autonomously, action by action — which of the remaining task pieces the robot should pick up next, and can independently trigger a corrective robot action when it detects the human has made an execution error. In other words: the LLM reasons over instructions, the system plans and re-plans across a multi-step shared task, and it acts in the physical world via the robot, rather than only producing a text response.

## How humans and the AI agent collaborate

A human and a robot arm work together on a shared assembly task, with the robot continuously deciding, via a cost-based decision structure, which remaining piece to pick up next based on (a) what the person has told it about their preferences and (b) what the person's own actions suggest about their current focus and workload.

## What role the human plays

The human is a full working partner, not a supervisor on the sidelines. They can state preferences in plain language (for example, about which parts of the task they want to handle), they work on the task hands-on, and their ongoing hand movements are continuously monitored — not to control them, but so the system can infer what the person is currently paying attention to.

## What role the AI agent plays

The LLM's job is narrower than the robot's: it translates what the human says into a structured representation of the human's allocation preferences. That structured information, combined with the monitoring data, drives a cost-based decision mechanism (the authors describe it as a "behavior tree") that governs which activity the robot actually attempts next, and which lets the robot notice when something has gone wrong in the human's part of the task and step in with a corrective action.

## How control, initiative, and decisions are shared

Authors' framing: unlike approaches that assign a task to the human and a task to the robot at the same time (reducing the human's room for initiative), this framework is explicitly designed to leave the human free to take initiative, while the robot continuously adapts its own choices around whatever the human does. Control is therefore shared dynamically and asymmetrically: the human can act unprompted at any time, and the robot's allocation logic is built to follow and adapt to that behavior rather than to assign it in advance.

## The paper's main idea

Combine two signals — what the human explicitly says they want (parsed by an LLM) and what the human is observed to be doing (measured through an information-theoretic, entropy-based analysis of hand-object interactions) — and feed both into a single cost-driven decision mechanism that continuously decides the robot's next action, rather than computing one fixed plan up front.

## How the approach works

According to the paper's own description: natural-language instructions from the human are parsed by an LLM into explicit allocation preferences. Separately, the system performs an online, Shannon-entropy-based analysis of the human's hand-object interactions to build a running picture of their activity. Both streams feed a cost vector inside a behavior-tree-style decision architecture, which the authors describe as a "cost-based fallback node," that the robot uses to decide, moment to moment, which task activity to perform next. The system can also recognize when the human's execution has gone off track and autonomously trigger a corrective robot action in response.

## Human study or evaluation design

The authors ran a pilot study followed by a controlled, within-subject experiment. Each participant performed the same collaborative assembly task twice, in randomized order, under two conditions: (A) the proposed LLM-plus-entropy preference-based allocation strategy, and (B) a baseline in which both the human and the robot are simply given fixed, explicit task assignments in advance. After each condition, participants completed a custom questionnaire plus the standard NASA-TLX workload survey.

## Participants and study setting

14 real participants (9 men, 5 women; mean age about 29.4 years, SD ≈ 2.6), recruited from students and staff at the authors' institute, took part in the lab-based study, which one secondary source reports was conducted under a named internal ethics protocol. This is a real, IRB/ethics-approved human-subject study — not a simulated or synthetic-user evaluation.

## Experiments or benchmarks

The task was a physical Tangram-style assembly: participants built two Tangram figures (one described as a human-shaped silhouette, used during the pilot, and a tree silhouette used in the main experiment) collaboratively with the robot. There is no public benchmark or shared dataset involved; this is a custom lab task designed by the authors specifically for this study.

## Main results

Reported findings, as reflected in search-indexed excerpts of the paper:

- **Understanding/predictability:** under the baseline condition (B), participants largely did not understand why tasks were allocated the way they were — one secondary source states that only about 31% of participants in condition B correctly identified the actual allocation factors (task constraints and hand-object distance), while the rest either misunderstood the rationale, said they hadn't paid attention to it, or assumed it was random. A related passage frames this as roughly 70% of participants in the baseline either failing to understand the allocation logic or not noticing it at all. Under the proposed approach (A), participants reportedly found the robot's behavior easier to predict.
- **Workload (NASA-TLX):** most workload sub-scales were statistically similar between the two conditions (one reported comparison: mental demand was slightly higher under condition A, but the difference was not significant, p = 0.52). Frustration was reported as the one dimension where the two conditions differed significantly, with frustration lower under the proposed approach.
- **Authors' overall claim:** the paper's own framing is that the proposed allocation strategy supports intuitive, engaging collaboration without increasing participants' perceived workload relative to the fixed-assignment baseline.

I was not able to retrieve the full statistics for the custom agency/intuitiveness questionnaire items from the sources available in this session; those are marked "not available" below rather than invented.

## Effects on human performance, trust, workload, safety, or decision quality

**Demonstrated in the study:** participants in the baseline condition largely could not explain why the robot allocated tasks the way it did, while the proposed condition was reported as easier to predict; perceived frustration was lower under the proposed condition; most other workload dimensions did not differ significantly between conditions.

**Authors' claim (not fully broken out in the sources available here):** that the approach enables more intuitive and engaging collaboration and preserves a sense of human agency, without a workload cost.

**My own interpretation:** the headline finding worth taking seriously is the predictability/understanding gap between conditions — a fixed, externally-imposed task split left most participants unable to explain the robot's logic, while letting the robot adapt to expressed preferences and observed behavior made its choices easier to follow. That is a meaningful, if modest-scale (N=14), piece of evidence that adapting to a person's stated preferences and real-time behavior, rather than imposing a plan, can make a collaborative agent's actions feel more legible to the person working alongside it.

## What is genuinely new

The paper's own contribution claim is the combination of two specific mechanisms that, as far as the search-indexed material shows, had not previously been combined this way: (1) using an LLM specifically to extract structured role-allocation preferences from free-form natural-language human instructions, and (2) using an online, information-theoretic (Shannon entropy) measure of hand-object interaction as a real-time proxy for human activity/attention, both feeding a single cost-based decision mechanism that also supports autonomous error-driven corrective action by the robot.

## Limitations and open questions

Based on what I could verify: the human study is small (14 participants), single-site, single-task (a Tangram-style assembly), and lab-based rather than a field deployment. It is not clear from the sources available how well the entropy-based activity monitoring or the LLM preference-parsing would generalize to more open-ended, less scripted collaborative tasks, to multiple simultaneous human partners, or to tasks outside structured assembly. I also could not verify effect sizes or significance values beyond the two figures quoted above, nor confirm details of the custom agency/intuitiveness questionnaire, participant compensation, or whether the study was pre-registered. These are gaps in what this session could access, not necessarily gaps in the paper itself.

## Practical implications

If the reported pattern holds up at larger scale, it suggests a concrete design principle for collaborative-robotics (and, more broadly, physical human-agent) systems: letting an agent's task-allocation logic respond to a person's expressed preferences and observed real-time behavior — instead of handing out a fixed plan — can make the agent's choices easier for people to understand and reduce frustration, without necessarily costing more perceived effort. That is directly relevant to adjustable-autonomy and adaptive-delegation design in industrial human-robot collaboration.

## Why you should care

This is a small but carefully targeted human-subject study of a question this digest tracks closely: how should an AI-driven system decide, moment to moment, who does what when a person and an autonomous agent share a task? Rather than another benchmark of an agent working alone, it puts a real adaptive-delegation mechanism in front of real people doing a real physical task together, and reports that preserving the human's initiative — instead of assigning roles for them — changed how predictable and frustrating the collaboration felt.
