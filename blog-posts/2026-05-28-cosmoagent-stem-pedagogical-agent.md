# When the AI Tutor Won't Just Give You the Answer: Lessons from a Real Classroom

**Paper title:** A Theory-Guided LLM Pedagogical Agent Supporting Open-Ended STEM+C Learning
**Companion/foundational paper:** Evidence-Decision-Feedback: Theory-Driven Adaptive Scaffolding for LLM Agents (arXiv:2602.01415) — introduces the same underlying framework and classroom deployment, referred to there as "Copa"
**Authors:** Clayton Cohn, Gautam Biswas, Meiyi Ma, Shruti Jain, and additional co-authors (a Vanderbilt University–led team; the complete author list and every affiliation could not be independently confirmed — see sourcing note below)
**Publication date:** 2026-05-28 (arXiv v1, cs.MA); revised 2026-10-24 (v2)
**Venue:** arXiv preprint (cs.MA, Multiagent Systems); no peer-reviewed venue acceptance confirmed
**Paper link:** https://arxiv.org/abs/2605.30539
**Code link:** Not available (no public repository confirmed)
**Project page:** https://ai4genius.org/cosmoagent/ (secondary project page found via search; not independently verified)
**Date added:** 2026-12-01

> **A note on sourcing:** this session's network access to arxiv.org and related mirrors (semanticscholar.org, huggingface.co, and others) was blocked by the environment's network policy, so the full PDF could not be opened directly. This summary is built entirely from the paper's abstract and HTML excerpts as they surfaced across multiple web searches, cross-checked against each other and against the companion EDF paper for consistency. Both papers are freely available, open-access arXiv preprints. Numbers and quotes below are reported as they appeared in those third-party-indexed excerpts; anything that could not be cross-confirmed is marked accordingly. Please check the arXiv preprints directly before citing specific figures. Note also that there is an unrelated cosmology AI system that goes by a very similar name ("CosmoAgent," for searching modified-gravity models) — this post is about the education system, spelled "CoSMoAgent" in the source material, which stands for a STEM+C modeling peer agent.

---

## The problem the paper addresses

When a student is stuck on an open-ended science or coding task, what should an AI tutor do: just tell them the answer, or push them to work it out? Most AI homework helpers default to being helpful in the most literal sense — give the student what they ask for. This paper studies a tutoring agent, called CoSMoAgent (built on a framework the authors call "Copa" in a companion paper), that is deliberately designed to *not* always do that — and asks what happens when you actually put it in front of real high-school students for weeks at a time.

## Why this problem matters

There's a growing worry in education that AI tools which hand over answers too easily let students pass assignments without actually learning the material — a kind of academic "autopilot." But an agent that constantly withholds help can frustrate students and erode trust just as easily. Getting this balance right — helping enough to keep students moving, but not so much that they stop thinking — is exactly the kind of calibrated-reliance problem this blog tracks: the AI's behavior needs to adapt to how much a given student actually understands at a given moment, not just respond to what they ask for.

## What makes the system agentic

CoSMoAgent is described as a GPT-5-based **multi-agent** system, not a single chatbot turn. According to the companion EDF (Evidence-Decision-Feedback) paper, the architecture is organized into specialized sub-agents — reported as Strategy, Assessment, Knowledge, and Dialogue components — that operate over a shared model of what the student currently understands. The system continuously reads a student dyad's action logs (their moves inside the C2STEM physics/coding modeling environment) and dialogue, infers their current strategy and knowledge gaps, decides whether and how to intervene, and only then generates a response. That inference-decide-act loop, run repeatedly over a multi-week deployment while maintaining a persistent model of each pair of students, is what makes this an agentic system rather than a single-shot text generator.

## How humans and the AI agent collaborate

Students work in pairs ("dyads") inside a project-based STEM+C (STEM + computing) curriculum, building computational models of physics scenarios. CoSMoAgent sits alongside them as what the authors call a "collaborative peer agent" rather than an answer-dispensing oracle: it watches what the students do, periodically steps in with questions, hints, or suggestions, and adjusts how directive it is based on what it infers about the students' progress.

## What role the human plays

The students are the ones doing the actual modeling work — exploring, testing, and revising their physics/computing models inside the C2STEM environment. They decide whether to engage with the agent's questions, ask it for help directly, or ignore its prompts and keep working on their own. Their behavior (what they build, when they ask for help, how they respond to the agent's questions) is also the raw signal the agent uses to decide what to do next.

## What role the AI agent plays

CoSMoAgent plays the role of an adaptive peer tutor: it infers each dyad's current understanding from their logged actions and dialogue, and then chooses among a repertoire of moves — probing questions, hints, direct suggestions, or encouragement to extend their reasoning — based on that inference. Per the available excerpts, as a dyad's demonstrated mastery increased over the course of a task, the agent's behavior shifted from mostly probing ("why did you do that?") toward more directive suggestions and prompts to extend their thinking further.

## How control, initiative, and decisions are shared

Initiative is genuinely mixed: students can act independently at any time without consulting the agent, but the agent can also initiate contact unprompted based on what it observes in their logs. The design goal, per the EDF framework, is to fade the agent's scaffolding as students demonstrate more competence — shifting more control to the students as they need less help — while stepping in more when evidence suggests they're stuck. This is an explicit, built-in version of "adaptive delegation" between human and agent.

## The paper's main idea

The core idea is to ground an LLM tutoring agent's behavior in a formal theory of adaptive scaffolding (the Evidence-Decision-Feedback framework) rather than ad hoc prompting, and then test whether that theory-guided design actually produces the intended effect — help that fades as understanding grows, without either over-helping (fostering dependence) or under-helping (causing frustration) — in a real, extended classroom deployment.

## How the approach works

The system infers "evidence" of student understanding from two streams: the dyad's actions inside the modeling environment and their conversational exchanges with the agent. A decision layer uses that evidence to choose a pedagogical move (e.g., probe, hint, suggest, extend), and a feedback layer delivers it through natural dialogue. This evidence-decide-feedback cycle repeats continuously as the dyad works, so the specific help offered at any moment is conditioned on an evolving model of that pair's progress rather than being fixed in advance.

## Human study or evaluation design

The evaluation is a real, multi-week classroom deployment rather than a lab experiment or simulation: CoSMoAgent was embedded in an actual high-school science classroom's project-based curriculum for roughly six weeks, with researchers logging both student actions in the modeling environment and the dialogue exchanged with the agent, plus post-task student surveys.

## Participants and study setting

Eleven sophomore (roughly age 15–16) student dyads completed three modeling tasks each — a one-dimensional "truck" task and two two-dimensional "drone" tasks — for 33 dyad-session observations in total, inside a real high-school classroom running the C2STEM kinematics curriculum. The authors describe the study as exploratory given its scale, not a large controlled trial.

## Experiments or benchmarks

There is no standardized public benchmark here; the "experiment" is the classroom deployment itself, analyzed through (a) quantitative patterns across all 33 dyad-sessions (e.g., how the agent's behavior shifted as mastery changed) and (b) an in-depth qualitative case-study comparison of two contrasting dyads who reached similar learning outcomes via very different interaction paths (each logging roughly 900 actions in the modeling environment).

## Main results

As task mastery increased within a session, students reportedly explained their own reasoning more successfully and asked the agent for help less often, while CoSMoAgent's own behavior shifted from mostly probing questions toward more directive suggestions and prompts to extend reasoning — consistent with the intended "fading support" design. The companion EDF paper reports, in its own words, that EDF-guided interactions aligned feedback with students' demonstrated understanding and supported scaffold fading "without fostering overreliance." At the same time, the case-study comparison found that two dyads could reach similar learning gains through markedly different patterns of engagement with the agent, suggesting there isn't one single "correct" way students benefit from it.

## Effects on human performance, trust, workload, safety, or decision quality

This is where the picture is mixed, and worth stating plainly rather than glossing over. Post-task survey excerpts indicate students gave low average ratings to statements about whether the agent understood their work (reported mean around 2.69) and whether its suggestions were useful (reported mean around 2.77) — though the rating scale itself wasn't confirmed in the excerpts available. Qualitatively, students reportedly valued the agent's probing questions but were often frustrated that it withheld direct answers. In other words: the agent's calibrated-reliance design — intentionally not just answering — appears to have worked as intended from a "did students lean on it appropriately" standpoint, but came with a real cost to perceived usefulness and satisfaction in this small sample.

## What is genuinely new

What's new here, as best this session can confirm, is putting a theory-grounded adaptive-scaffolding framework for LLM tutoring agents into an actual multi-week classroom deployment with real students and dyad-level logs, rather than testing it only in a lab study, a short one-off session, or a simulated-student benchmark. The explicit design goal of avoiding overreliance — not just maximizing immediate helpfulness — and the attempt to measure whether that design goal was actually achieved in practice, is the paper's most distinctive contribution relative to typical AI-tutor papers.

## Limitations and open questions

The sample is small (11 dyads, one classroom, one school) and the study is exploratory/qualitative rather than a controlled experiment — there's no reported comparison condition (e.g., the same students working without CoSMoAgent, or with a simpler, non-adaptive tutoring agent) to isolate the effect of the adaptive design itself. The preprint has not been confirmed as peer-reviewed. This session could not independently verify the full author list, exact survey scale, or complete statistical results against the original PDF, so those details should be checked directly against the arXiv source before being cited elsewhere. It's also an open question how the frustration students reported would evolve over a longer deployment, or whether it fades as students adjust their expectations of the agent.

## Practical implications

For anyone building AI tutoring or coaching agents, the practical lesson is that an agent engineered to calibrate its help to a person's demonstrated understanding — rather than just answering whatever is asked — can plausibly reduce overreliance, but the same design choice can also measurably hurt how useful and satisfying people find the tool in the short term. Teams building "don't just give the answer" agents should expect, and plan to manage, that trade-off rather than assuming adaptive restraint is automatically well received.

## Why you should care

This paper is a concrete, real-classroom data point in an increasingly important debate: as LLM agents get embedded as tutors, coaches, and advisors, designers face a genuine tension between being maximally helpful in the moment and fostering a dependency that undermines the very skills the tool is supposed to build. CoSMoAgent shows that a theory-driven attempt to resolve that tension is achievable in a real deployment — and that doing so doesn't come for free.

---

### Candidate comparison and selection rationale

The following candidates were compared before selecting this paper (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"A Theory-Guided LLM Pedagogical Agent Supporting Open-Ended STEM+C Learning"** (arXiv 2605.30539, v1 May 28 2026, v2 Oct 24 2026) + companion **"Evidence-Decision-Feedback"** (arXiv 2602.01415) — **Selected.** Collaboration relevance: 5/5 — the agent's behavior (how directive vs. probing it is) explicitly adapts to inferred student expertise/mastery, and the paper directly studies calibrated reliance ("scaffolding without fostering overreliance"), a top priority topic for this blog. Real human evaluation: 4/5 — a genuine multi-week deployment with 11 real high-school student dyads (33 dyad-sessions) in an actual classroom, with logged behavior, dialogue, and surveys (small sample, no control condition). Agentic relevance: 4/5 — a multi-agent (Strategy/Assessment/Knowledge/Dialogue) system that continuously infers state from logs/dialogue and chooses among multiple intervention types, not a single-turn responder. Methodological quality: 3/5 (exploratory, single school, preprint). Practical relevance: 4/5 (real ed-tech deployment, generalizable "don't just give the answer" design tension). Recency: 1/3 (original submission ~6 months old, though actively revised as recently as late October 2026).
2. **"Is That Clear? The Impacts of Clarifying Questions on Human-LLM Interaction"** (arXiv 2611.01087, Nov 2026) — Rejected. Strong real human study (N=180, controlled Prolific experiment), but the system is a single-turn conversational decision-support assistant with no multi-step planning or tool use. Agentic relevance assessed at roughly 2/5, below the required 3/5 threshold.
3. **"AI-human hybrid conversations: Can AI Agents Improve Discourse Quality?"** (arXiv 2611.33459, Nov 24 2026) — Rejected. Secondary coverage mentions a pre-registered 221-participant experiment, but the arXiv abstract itself centers on an agent-based simulation seeded from Reddit threads rather than clearly describing multi-step agentic action; the AI's contribution is generating conversational turns, not planning or tool use. Agentic relevance weak (~2/5), and the inconsistency between the abstract and secondary write-ups (which this session could not resolve without the full PDF) was an additional reason for caution.
4. **"Human-AI Co-Ideation Across Socio-Technical Configurations: An Interactional Analysis of Planar and Immersive Workspaces"** (arXiv 2611.21125, Nov 16 2026) — Rejected. Strong, well-documented real human study (14 all-women triads, workload/presence measures, two real commercial platforms), but the "AI" is a generative idea-expansion feature rather than a multi-step planning/tool-using agent. Agentic relevance assessed at roughly 2/5.
5. **"Collaborative AI agents for autonomous experimental research with solid-state quantum spins"** (arXiv 2610.40589, Oct 29 2026) — Rejected despite strong agentic relevance (a multi-agent LLM system with proposer, PI, experimentalist, and reviewer roles autonomously running real quantum-spin experiments and able to halt or revise its own protocol). The human role — assembling apparatus and configuring preset safety limits — is exactly the kind of brief, unanalyzed human-in-the-loop component this project's criteria exclude. Human–AI collaboration relevance assessed at roughly 2/5, below the required 4/5 threshold.
6. **"Following Delegation Traces to Study Human Oversight in Interaction with Multimodal AI"** (arXiv 2610.21948, Oct 15 2026) — Rejected. A genuine real human study (56 AI-literate participants, 392 video-question-answering trials) with a thoughtful methodological contribution (observing "enacted delegation" rather than only self-reported trust), but the underlying system is a multimodal question-answering assistant, not an agent performing multi-step actions. Agentic relevance assessed at roughly 2/5.
7. **"Mixed-Initiative Dialog for Human-Robot Collaborative Manipulation" (MICoBot)** (arXiv 2508.05535, Aug 2025, ICRA 2026) — Strong reserve candidate, not selected. Both collaboration relevance and real-evaluation strength would score 5/5 (an LLM meta-planner/coder/executor and a human verbally negotiate who does each step of a real manipulation task; 18 real participants; 78% vs. 28% task success for the mixed-initiative system vs. an LLM-only baseline; a clear preference result). It was set aside mainly on recency (original submission well over a year old) and because its robot-manipulation setting is narrower in audience relevance than CoSMoAgent's classroom/software-adjacent setting for this blog.
8. Several other strong Nov 2026 candidates found during this search — including "From Delegation to Action Approval," "Comparing Human Oversight Strategies for Computer-Use Agents," "Human–AI Collaboration at Scale," "AgentGUI," "Sidekick," and "Adding One More Agent" — were already present in this repository's paper table from earlier runs and excluded as duplicates.

No paper found within the preferred 30-day window combined (a) a genuine, analyzed human-subjects evaluation, (b) clear multi-step agentic status, and (c) novelty relative to the existing table as convincingly as this one. CoSMoAgent was selected as the best available match to this project's human–AI collaboration priorities, with its small sample size, exploratory design, and this session's inability to fetch the arXiv PDF directly all stated plainly above rather than glossed over.
