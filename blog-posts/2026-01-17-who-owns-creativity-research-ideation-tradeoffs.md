# When an AI Team Helps You Brainstorm Research Ideas, Who Gets Credit — and Who Does the Real Work?

**Paper title:** Who Owns Creativity and Who Does the Work? Trade-offs in LLM-Supported Research Ideation (arXiv v1 title; a later revision is titled "Investigating Creative Agency in LLM-assisted Research Ideation across Different Control Configurations")
**Authors:** Houjiang Liu, Yujin Choi, Sanjana Gautam, Gabriel Jaffe, Soo Young Rieh, Matthew Lease (University of Texas at Austin; affiliations per the authors' own listed institution, not independently re-verified from the primary PDF in this session)
**Publication date:** 2026-01-17 (arXiv v1, cs.HC)
**Venue:** arXiv preprint; formal peer-reviewed venue/conference acceptance not confirmed from sources available to this session
**Paper link:** https://arxiv.org/abs/2601.12152
**Code link:** Not available (no repository or dataset link found for this paper)
**Project page:** Not available
**Date added:** 2026-12-29

> **A note on sourcing:** This session's network policy blocks direct access to arxiv.org and to the mirror sites that came up in search (alphaxiv.org, readsearch.ai, arcxiv.org), so the primary PDF could not be opened directly. This summary is built from multiple independent web-search passes that surfaced quoted abstract text and paraphrased findings from the paper itself, from the authors' own publication listing, and from third-party paper-indexing sites, cross-checked against each other for consistency. Exact statistics, demographic breakdowns, and some fine-grained results could not be independently verified and are flagged as such below. Please check the paper directly before citing specific numbers.

---

## The problem the paper addresses

When a researcher uses an AI system to help brainstorm a research idea — not just a single suggestion, but a whole pipeline that generates, writes up, and critiques ideas — two questions come up immediately: how much control should the human keep over that process, and once a good idea exists, whose idea is it really? This paper studies both questions together, using a real multi-role AI ideation system tested at three different levels of human control.

## Why this problem matters

Research institutions and funders are increasingly experimenting with AI tools that don't just answer questions but actively generate research directions. If these tools are designed assuming "more human control over the AI is always better," but that assumption turns out to be wrong in practice, teams could end up building needlessly burdensome oversight interfaces without actually improving the ideas produced or how researchers feel about them. Understanding how creative effort and a sense of ownership actually shift as control changes is a practical prerequisite for designing ideation tools that researchers will trust and want to use.

## What makes the system agentic

The system the authors built is not a single chatbot answering prompts — it is a small team of specialized LLM-based agents, each with a distinct role: an **Ideator** that generates candidate research ideas, a **Writer** that develops a chosen idea into a fuller written proposal, and an **Evaluator** that critiques and scores the results. These roles act in sequence as part of a multi-step pipeline toward the goal of producing a usable research proposal, and the system was explicitly configured to operate at different levels of human control — this is what makes it "agentic" rather than a single-turn text generator: it plans, executes multiple stages, and its behavior (how much it does unsupervised) is a variable the paper manipulates and measures.

## How humans and the AI agent collaborate

Researchers worked with the three-agent pipeline under one of three control configurations — **Low**, **Medium**, or **Intensive** human control — in a between-subjects design. At lower control, the agent team does more of the generation, writing, and evaluation work with less researcher intervention; at higher control, the researcher engages more actively in steering, checking, and revising what the agents produce at each stage.

## What role the human plays

Depending on their assigned control level, researchers reviewed and selected among AI-generated ideas, redirected or corrected the Writer and Evaluator agents' output, and ultimately judged how much of the final proposal reflected their own thinking versus the system's. Across all conditions, researchers were the ones deciding what to keep, discard, or revise.

## What role the AI agent plays

The three-agent pipeline (Ideator, Writer, Evaluator) does the generative and evaluative heavy lifting: proposing candidate ideas, drafting them into fuller write-ups, and critiquing the results — with the amount of autonomy it is given varying by experimental condition.

## How control, initiative, and decisions are shared

This is the paper's central manipulation: control is not fixed but explicitly varied across three levels (Low/Medium/Intensive), letting the authors directly compare how shifting the balance of initiative between researcher and AI team changes both the ideation process and how researchers later described their own creative contribution and sense of ownership over the resulting proposal.

## The paper's main idea

**Authors' claim:** Giving researchers more control over an AI ideation system does not reliably make them feel more creatively supported or reduce their effort — instead, control level changes *where* researchers' effort goes (from generating and drafting ideas toward evaluating and refining what the AI produced) and how ownership of the resulting idea gets negotiated between human and AI, rather than straightforwardly increasing human ownership or satisfaction.

## How the approach works

The authors built the Ideator/Writer/Evaluator pipeline and configured it to run under three distinct human-control regimes. They then recruited real researchers to use the system to develop research ideas under one of the three conditions (between-subjects), combining quantitative ratings with qualitative follow-up to understand not just *what* participants produced but how they described their own role in producing it.

## Human study or evaluation design

**Demonstrated experimental result:** A mixed-methods, between-subjects study in which different groups of researchers used the same underlying three-agent system but at different assigned control levels (Low, Medium, Intensive), with both quantitative measures (e.g., perceived creativity support, workload) and qualitative data (e.g., how participants described who contributed what to the final idea) collected afterward.

## Participants and study setting

**Demonstrated:** 54 real researchers participated, assigned to one of three control-level conditions. Exact demographic breakdown, recruitment method, and discipline mix could not be independently confirmed from the sources available to this session.

## Experiments or benchmarks

There is no public benchmark or released dataset confirmed for this paper; the "experiment" is the controlled between-subjects deployment of the researchers' own three-role agentic ideation system with real participants, not an automated agent-capability benchmark.

## Main results

**Demonstrated experimental results, as reported across sources (not independently verified against the primary PDF):**
- More human control did not reliably translate into higher perceived creativity support or lower workload — the relationship between control level and these subjective outcomes was not simply "more control is better."
- Researchers' effort shifted in *kind*, not just amount: across conditions, participants described putting more of their energy into evaluating, checking, and refining AI-generated content rather than generating or drafting ideas from scratch.
- Ownership attribution was mixed and condition-dependent: participants who clearly labeled a proposal as "human work" or "AI work" tended to keep attributing it to the same side regardless of control level, while ideas participants described as "co-created" showed more varied, less consistent patterns of attribution across the three control conditions.

## Effects on human performance, trust, workload, safety, or decision quality

**Authors' claim / demonstrated result (conflated in available secondary sources, so treated cautiously here):** Subjective workload and perceived creativity support did not improve steadily as human control increased — suggesting that simply dialing up how much oversight a human has over an agentic ideation system is not, by itself, sufficient to improve the human's experience of the collaboration or their sense that the AI is helping them think better. The authors reportedly recommend that designers focus on fostering researchers' *intellectual engagement* with the AI collaborators, rather than treating "more control" as the main lever for better outcomes.

## What is genuinely new

**Our interpretation:** Most human-AI collaboration studies on agent autonomy treat "more human control" as an unambiguous good, measuring only whether people prefer it. This paper's distinct contribution is testing that assumption directly with a real multi-agent ideation system at three explicit control levels, and showing that the effects are more complicated: control reshapes *where* human effort goes and how credit gets negotiated, rather than simply scaling satisfaction or ownership up or down with the amount of control granted.

## Limitations and open questions

Several important details could not be independently confirmed from the sources available to this session, including exact participant demographics, recruitment procedure, specific statistical tests and effect sizes, and whether the paper has undergone or is undergoing peer review. No code or dataset release was found. As a between-subjects design, each participant experienced only one control level, so within-person comparisons of how the *same* researcher's sense of ownership shifts across control levels are not available from this design. The study is confined to research-ideation tasks, so how far these findings generalize to other creative or decision-making domains is an open question the authors themselves likely flag but which this session could not confirm from the primary text.

## Practical implications

For anyone building AI ideation or brainstorming tools — for research, product design, or other creative work — this paper's findings suggest that simply adding more "human-in-the-loop" control knobs is not a guaranteed way to make people feel more creatively supported or less burdened. Designers may get more value from focusing on how to keep researchers intellectually engaged with what the AI is proposing (prompting genuine evaluation and critique) than from maximizing the number or granularity of control points offered.

## Why you should care

As agentic AI systems increasingly take on creative and generative roles — not just answering questions but proposing, drafting, and critiquing ideas — this paper offers a concrete, human-subject-tested counterpoint to the common design assumption that more human oversight is automatically better. It's a useful data point for anyone designing collaborative creative-AI tools, or anyone curious about what actually happens to a person's sense of authorship when an AI team does a meaningful share of the "idea work."

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"Who Owns Creativity and Who Does the Work? Trade-offs in LLM-Supported Research Ideation"** (arXiv 2601.12152, submitted 2026-01-17) — **Selected.** Human–AI collaboration relevance 5/5 (directly studies shared/adaptive delegation of creative work and how ownership is negotiated between human and AI across explicit control levels). Strength of real human evaluation 5/5 (54 real researchers in a controlled, between-subjects, mixed-methods design — among the strongest human-subject designs found this run). Agentic AI relevance 5/5 (a genuine multi-role agentic pipeline — Ideator, Writer, Evaluator — performing multi-step generation, drafting, and evaluation, not a single-turn chatbot). Methodological quality 4/5 (mixed-methods between-subjects design across three explicit control conditions, though some statistical detail could not be confirmed). Practical relevance 4/5 (directly actionable for anyone designing agentic ideation or creative-collaboration tools). Recency 1/3 (submitted roughly eleven and a half months before this run — the main weakness of this selection). Selected because, despite being the oldest candidate considered, it decisively passed both minimum thresholds with the highest combined score among all candidates found this run; no more recent candidate was found that cleared the 4/5 human–AI collaboration and 3/5 agentic AI relevance thresholds together.
2. **"Towards Autonomy-Supportive Human-Agent Interaction: A Co-Design Study with HCI and NLP Researchers"** (arXiv 2612.35811, submitted 2026-12-21) — Rejected. Very recent (Recency 3/3) and directly on-topic in framing (autonomy-supportive design for LLM agents acting on users' behalf), with a real human-participant component (17 HCI/NLP researchers in structured co-design sessions). However, the "evaluation" is a qualitative design-elicitation exercise about autonomy-supportive mechanisms in the abstract, not researchers completing real tasks with a working, deployed agent — no agentic system is built or tested, and no task-performance/collaboration-outcome measure exists. Agentic AI relevance (≈2–3/5) and strength of real human evaluation of actual collaboration (≈2/5) were judged too weak relative to the selected paper's.
3. **"A person-centred approach to human-agent collaboration: User heterogeneity and the role of partner identity"** (arXiv 2612.26126, submitted 2026-12-16; closely related to arXiv 2612.08725) — Rejected. A real, substantial study (241 participants) on how user traits and a chatbot partner's disclosed identity (AI vs. framed as human) affect collaboration — genuinely about human-AI partnership — but the task is the NASA Moon Survival Task worked through a single conversational chatbot, with no multi-step planning, tool use, or autonomous action. Agentic AI relevance too weak (≈1–2/5) under this project's working definition; excluded as a conversational, non-agentic system.
4. **"AI-Augmented Human Collaboration: A Field Experiment in Meeting Intentionality"** (arXiv 2612.18618, submitted 2026-12-11) — Rejected. A genuinely strong real-world field experiment (156 participants, 624 workplace meetings, randomized), but the "agent" is a conversational Meeting Purpose Assistant that prompts reflection on goals before a meeting — not a multi-step, tool-using agentic system acting in an environment. Agentic AI relevance too weak (≈2/5) despite strong human-evaluation quality (≈4/5).
5. **"What UI Design Can Do For 'Good' Oversight Work: A Three-Month Action Research Study"** (arXiv 2610.16410, submitted 2026-10) — Rejected. A real, longitudinal three-month action-research study (8 tutors overseeing an AI-supported learning assistant used by 159 students) with strong human-oversight evaluation quality (≈4–5/5), but available sources describe an "AI-supported learning assistant" rather than confirming that it performs multi-step, tool-using agentic actions versus conversational tutoring — agentic AI relevance could not be confirmed above ≈3/5, and, on balance with the uncertainty, scored lower overall than the selected paper.
6. **"Learning When a Robot Should Ask For Help: Adaptive Intervention Requests in Human-Robot Teaming"** (arXiv 2611.31925) — Rejected. A real physical/simulated user study (20 participants) directly on the "agents asking humans for help" theme, with a genuinely autonomous, multi-step robot (exploration/navigation). However, available sources describe the help-seeking policy as trained via offline reinforcement learning, not an LLM-based system, so it does not meet this project's "LLM-based agentic AI" scope requirement.

The selected paper was chosen because it is the only candidate this run that clearly and simultaneously cleared both the human–AI collaboration relevance (≥4/5) and agentic AI relevance (≥3/5) minimum thresholds while also having a large, controlled, real-researcher human-subject study. Its principal weakness is recency: several more recent candidates were found and seriously considered, but each had a clear, confirmable deficiency in either agentic AI relevance (a non-agentic chatbot or reflection prompt) or the depth of human-task evaluation (a design-elicitation study rather than a tested collaboration). Per this project's own rule to prefer recency but not at the cost of a weak human–AI collaboration or agentic AI fit, the older but more decisively qualifying paper was selected. This session could not fetch the primary PDF directly (network-restricted), so exact statistics, full participant demographics, and the paper's own stated limitations are not independently verified and should be checked against the primary source before citing.
