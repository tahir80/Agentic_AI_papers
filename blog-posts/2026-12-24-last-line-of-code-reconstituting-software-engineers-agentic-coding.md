# When the Agent Writes the Code, What's Left for the Engineer to Do?

**Paper title:** The Last Line of Code! Reconstituting the Role of Software Engineers in Agentic Coding
**Authors:** Adam Alami, Waleed Abdeen, Abhishek Tiwari (profiles found for Alami and Tiwari point to the University of Southern Denmark; affiliations not independently confirmed from the paper itself)
**Publication date:** 2026-12-24 (arXiv v1, cs.SE)
**Venue:** arXiv preprint, not yet peer reviewed; a secondary paper-indexing source lists it as accepted to CHASE 2027, but this session could not independently confirm that venue claim
**Paper link:** https://arxiv.org/abs/2612.41096
**Code link:** Not available (supplementary interview guides and a first-cycle coding spreadsheet appear to be hosted on Zenodo, but two different Zenodo record IDs turned up in searches for this paper and this session could not open either to confirm which, if either, is the authors' actual release)
**Project page:** Not available
**Date added:** 2026-12-28

> **A note on sourcing:** This session's network policy blocks direct access to arxiv.org and to every mirror tried, so the primary PDF could not be opened directly. This summary is built from several independent web-search passes that surfaced quoted abstract text, methodology passages, and results fragments from the paper itself and from third-party paper-indexing sites, cross-checked against each other for consistency. Where a detail could only be partially confirmed, that is flagged below. Please check the paper directly before citing it.

---

## The problem the paper addresses

AI coding agents (tools like Claude Code, GitHub Copilot's agent mode, and similar systems) can now write and submit working code with only light human direction. That raises a question that goes beyond "is the code correct?": once an agent is the one actually producing the code, what does a software engineer's job become? This paper studies that question directly, asking how engineers' day-to-day work, sense of ownership, and accountability change once an agent — not the engineer — is doing the typing.

## Why this problem matters

Software organizations are adopting agentic coding tools quickly, often faster than they are updating job descriptions, review processes, or accountability rules. If nobody has worked out who is answerable for code an agent wrote, teams risk a gap where mistakes, security issues, or license problems have no clear owner. Understanding how engineers themselves are already adapting — what they've taken on, what they've given up, and where they feel exposed — is a practical first step toward designing better governance and better tools, rather than assuming the human's role simply "shrinks" as the agent's grows.

## What makes the system agentic

The paper does not introduce a new AI system; it studies engineers who are already using production-grade AI coding agents — tools that autonomously plan and carry out multi-step coding work (writing code, and by implication running, testing, or revising it) rather than just answering a single question. The "agent" in this paper is the real coding-agent software these engineers used at work, and the paper evaluates the human side of that agent relationship, not a research prototype.

## How humans and the AI agent collaborate

Based on the engineers' own accounts, the collaboration is a delegation relationship with ongoing human oversight layered on top: the engineer hands production-code-writing to the agent, then takes over in a supervisory capacity — directing what the agent should do, evaluating what it produced, deciding where it is and is not allowed to act, and ultimately answering for the result as if they had written it themselves.

## What role the human plays

Engineers set direction for the agent, review and judge its output, set boundaries on what tasks or changes they'll let it handle, and carry accountability for the code's correctness, security, and compliance — even when they did not write a line of it. The paper's authors describe engineers' day-to-day work shifting toward this less visible, evaluative and governance-oriented labor, away from the visible act of writing code.

## What role the AI agent plays

The agent does the literal code production: generating and submitting code that previously would have been typed by the engineer. It acts largely autonomously on that task once directed, but — per the engineers' descriptions in this study — its output is treated as provisional until a human has evaluated, bounded, and taken responsibility for it.

## How control, initiative, and decisions are shared

Authorship shifts almost entirely to the agent, but authority and accountability do not: engineers retain the final say over what the agent is permitted to touch, and they remain the ones answerable when something goes wrong. The paper frames this as a "Sandwich Model" — the reconstituted engineering role sits between an upper layer of professional identity (what it means to be an engineer when you're no longer the code's author) and a lower layer of organizational pressure (unclear or incomplete governance and compliance expectations around agent-written code) that together squeeze and reshape what engineers actually do all day.

## The paper's main idea

The authors argue that as agents take over code *authorship*, engineers do not become unnecessary — their role is "reconstituted" rather than eliminated. Accountability does not transfer to the agent along with the writing task; it stays with the engineer, who now spends much of their time evaluating and directing the agent's work and absorbing the ambiguity left by organizations that encourage agent adoption without fully updating governance.

## How the approach works

This is a qualitative field study, not a system build. The authors conducted a two-phase study: Phase I is a case study of ten engineers inside a single software-development organization already using agentic coding tools in their daily work; Phase II adds eight further interviews with engineers at other organizations, recruited and screened to confirm they genuinely used agentic coding workflows. Phase II's interviews were coded against the pattern codes that emerged from Phase I, while staying open to new, inductively-derived codes — a way of checking whether the first case study's picture held up elsewhere.

## Human study or evaluation design

The "evaluation" here is qualitative and interview-based rather than a controlled experiment with a quantitative outcome measure. There is no comparison condition (e.g., engineers with vs. without agent access) and no numeric performance, trust, or workload score — the contribution is a grounded account of how real engineers describe and make sense of their changed role, built from case-study observation plus semi-structured interviews and systematic coding of participants' own words.

## Participants and study setting

18 real software engineers in total: 10 in a single-company case study (Phase I) and 8 more from other organizations (Phase II, labeled P11–P18 in the coding scheme), all of whom were already using agentic coding tools in real, professional software development work — not a lab task or a simulated scenario.

## Experiments or benchmarks

None. There is no automated benchmark, leaderboard, or dataset of agent task performance; the "data" is the interview and case-study material itself, with supplementary materials (interview guides and first-cycle coding spreadsheets) apparently deposited on Zenodo, though this session could not confirm the correct record or its exact contents.

## Main results

**As reported in sources checked (not independently verified against the primary PDF):** engineers' daily work shifted away from visibly writing code and toward less visible labor — directing the agent, evaluating what it produced, and deciding what it may or may not be allowed to do. Despite the agent doing the writing, engineers described retaining ownership of the code from "above" (professional identity and craft) and compliance responsibility from "below" (organizational governance and security/licensing requirements), with accountability notably *not* shifting to the agent along with authorship. Organizations were described as pushing adoption of agentic tools while leaving governance and permission structures (e.g., what agents are licensed or allowed to touch) underspecified, leaving individual engineers to fill that gap.

## Effects on human performance, trust, workload, safety, or decision quality

The paper's human-related findings are qualitative rather than measured effects: engineers reported that a large share of their time now goes to evaluating agent output rather than producing it directly, some described reduced personal satisfaction from no longer writing code themselves, and some worried that reviewing agent-generated code — instead of writing it — could weaken their own mental model of the codebase over time. These are the authors' reported themes from participants' accounts, not quantified before/after measurements, and should be read as such.

## What is genuinely new

Rather than treating "human oversight of coding agents" as simply a review checkpoint, this paper's distinct contribution is tracing how engineers' whole professional role is being renegotiated — identity, daily task mix, and accountability together — and proposing the "Sandwich Model" as a way to describe the two different kinds of pressure (identity-level and organizational-level) that are reshaping that role simultaneously.

## Limitations and open questions

The sample is small and non-random — 18 engineers total, with the core case study drawn from a single organization and the second phase an informally recruited supplement — so the findings describe themes from these particular engineers' experiences rather than a representative or generalizable picture of the profession. The data are self-reported, retrospective accounts rather than observed task performance or outcomes, there is no comparison group, and this session could not confirm the paper's peer-review status, exact venue, or verify code/data availability independently from the primary source.

## Practical implications

For any organization rolling out agentic coding tools, the practical takeaway is that simply adding agent capability without updating governance pushes unresolved questions — who is accountable for agent-written code, what agents are and aren't permitted to touch, how reviewers maintain codebase understanding — onto individual engineers to resolve ad hoc. The paper's framing suggests organizations should treat role redefinition and accountability structures as something to design deliberately, not something that will sort itself out once the tooling is in place.

## Why you should care

This is one of the first qualitative accounts — built from real engineers' own words, not a survey of opinions about agents in the abstract — of what actually happens to a technical profession's daily work and sense of identity once an AI agent takes over the literal act of writing the artifact the profession is built around. It's a useful, if small-scale and self-reported, data point for anyone thinking about how to support (rather than simply monitor) the humans who remain accountable for what agentic coding tools produce.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"The Last Line of Code! Reconstituting the Role of Software Engineers in Agentic Coding"** (arXiv 2612.41096, submitted 2026-12-24) — **Selected.** Human–AI collaboration relevance 5/5 (the entire paper is about how engineers and coding agents divide labor, how accountability is retained or shifted, and how engineers set boundaries on agent action — a direct study of adaptive delegation and human oversight, not an add-on to a technical contribution). Strength of real human evaluation 4/5 (18 real, professionally-employed software engineers across a single-company case study plus cross-organization interviews, with systematic coding checked across phases; qualitative rather than a controlled quantitative study, so not a 5). Agentic AI relevance 4/5 (studies engineers' real, everyday use of production agentic coding tools that autonomously generate and submit code; the paper itself builds no new agent, so it is evaluated as a field study of agent use rather than a system contribution). Methodological quality 4/5 (two-phase qualitative design with cross-phase coding checks, though small and non-random). Practical relevance 5/5 (directly actionable for any organization adopting agentic coding tools around governance, accountability, and role design). Recency 3/3 (submitted 2026-12-24, four days before this run — the most recent qualifying candidate found). Selected for combining very high, central human–AI collaboration relevance with genuine recency and strong practical stakes, edging out an older but otherwise comparably strong candidate (#2 below) primarily on recency and directness of the collaboration focus.
2. **"Who Owns Creativity and Who Does the Work? Trade-offs in LLM-Supported Research Ideation"** (arXiv 2601.12152, submitted 2026-01) — Rejected, though a close runner-up. A genuinely agentic multi-agent system (Ideator/Writer/Evaluator roles) tested at three different human-control levels (Low/Medium/Intensive) with 54 real researchers in a mixed-methods study — strong on shared control and adaptive delegation (collaboration relevance 5/5, agentic relevance 5/5, human evaluation 5/5). Rejected here mainly on recency (submitted roughly eleven months before this run, scoring only 1/3) relative to a very strong, directly on-topic, and much more recent candidate.
3. **"What UI Design Can Do For 'Good' Oversight Work: A Three-Month Action Research Study"** (arXiv 2610.16410) — Rejected. A real three-month, in-the-wild action-research study of 8 tutors overseeing an AI-supported learning assistant used by 159 students — strong, longitudinal human-oversight evaluation (collaboration relevance 5/5, human evaluation 4–5/5), but it was not confirmed whether the "AI-supported learning assistant" itself performs multi-step, tool-using agentic actions versus conversational tutoring, leaving agentic AI relevance uncertain (≈3/5) and less clearly established than the selected paper's.
4. **"A person-centred approach to human-agent collaboration: User heterogeneity and the role of partner identity"** (arXiv 2612.26126, also related to arXiv 2612.08725) — Rejected. A real, fairly large study (241 participants) on how user traits and a chatbot partner's disclosed identity (AI vs. framed as human) affect collaboration quality — genuinely about human–AI partnership, but the underlying task (the NASA Moon Survival Task, worked through a conversational chatbot) involves no multi-step planning, tool use, or autonomous action. Agentic AI relevance too weak (≈1–2/5) under this project's working definition; excluded as a conversational, non-agentic system.
5. **"Towards Autonomy-Supportive Human-Agent Interaction: A Co-Design Study with HCI and NLP Researchers"** (arXiv 2612.35811) — Rejected. An on-topic, recent qualitative co-design study (17 sessions) building a taxonomy of autonomy-supportive mechanisms for human-agent interaction, but participants are HCI/NLP researchers evaluating design mechanisms in the abstract rather than real end-users completing tasks with a working agent — no specific agentic system is built or tested, and no human-task-performance outcome is measured. Agentic AI relevance (≈2/5) and strength of real human evaluation of an actual collaboration (≈2/5) both too weak relative to the selected paper.
6. **"Following Delegation Traces to Study Human Oversight in Interaction with Multimodal AI"** (arXiv 2610.21948) — Rejected. A real online study (56 participants, 392 trials) proposing "enacted delegation traces" as a way to study how people actually reallocate responsibility to AI, rather than relying on self-reported intentions — a genuinely useful methodological idea for studying delegation (collaboration relevance 4/5) — but the AI being delegated to is a single-shot multimodal model answering video questions, not a multi-step, tool-using agent, so agentic AI relevance is weak (≈2/5) and falls under this project's "question answering" / "general LLM reasoning" exclusions.

The selected paper was chosen because, among the candidates found and verifiable this run, it most directly and currently (four days old) studies the core human–AI collaboration questions this project prioritizes — delegation, oversight, accountability, and the boundary-setting between human and agent — using real, professionally employed engineers describing their actual, ongoing work with production agentic coding tools, rather than a lab task, a conversational chatbot, or a design-elicitation exercise with researchers. Its main weaknesses are the qualitative-only, non-random, modestly-sized sample (18 engineers), the absence of any quantitative outcome measure, and this session's inability to fetch the primary PDF directly to verify exact quotes, venue status, and supplementary-material links.
