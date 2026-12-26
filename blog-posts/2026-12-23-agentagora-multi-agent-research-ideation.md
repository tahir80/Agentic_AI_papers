# Can a Panel of AI "Experts" Help You Have Better Research Ideas — Without Just Telling You What to Think?

**Paper title:** AgentAgora: Evolving Perspectives through Multi-Agent Deliberation for Research Ideation
**Authors:** Youngseung "Noah" Jeon, Kat Limqueco, Benjamin Garcia, April Yi Wang, Xiang "Anthony" Chen (affiliations not independently confirmed in this session; Xiang "Anthony" Chen is listed on UCLA Samueli's Intelligent and Autonomous Systems page, but a shared-lab affiliation for all authors could not be confirmed)
**Publication date:** 2026-12-23 (arXiv v1, cs.HC)
**Venue:** arXiv preprint; some secondary indexes describe it as accepted to CHI 2027, but this session could not independently confirm that venue claim
**Paper link:** https://arxiv.org/abs/2612.39896
**Code link:** A GitHub repository named "AgentAgora" under user bgar324 (one of the paper's co-authors, Benjamin Garcia) appeared in search results (https://github.com/bgar324/AgentAgora), but this session could not open it directly to confirm its contents match this paper
**Project page:** Not available
**Date added:** 2026-12-26

> **A note on sourcing:** This session's network policy blocked direct access to arxiv.org and to every mirror tried (ar5iv, huggingface, arxivsignals, etc.), so the primary PDF could not be opened directly. This summary is built from multiple independent web-search passes that surfaced quoted abstract text, methodology passages, and results-table fragments from the paper itself and from third-party paper-indexing sites, cross-checked against each other for consistency. Where a specific number or p-value could only be partially confirmed, that is flagged below. Please check the paper directly before citing precise statistics.

---

## The problem the paper addresses

Coming up with a good research hypothesis is hard, and doing it alone can mean getting stuck in your own blind spots. A growing number of tools now throw multiple AI "agents" at the problem — having several AI personas play different expert roles and chat with each other to generate ideas. But most of these multi-agent brainstorming tools are black boxes: a researcher sees a stream of AI-to-AI chat messages and, eventually, a hypothesis pops out. It's hard to tell *why* the system landed where it did, which viewpoint drove a given idea, or how to meaningfully steer the conversation rather than just restarting it. AgentAgora is built to address this: can a multi-agent system make its internal "perspectives" visible and editable, so a human researcher can actually see how ideas form, and step in to guide how they evolve?

## Why this problem matters

If AI brainstorming tools are just a fancier chat window, researchers either have to trust the output blindly or ignore it. Neither is great: blind trust risks baking in a generic or shallow hypothesis, while ignoring the tool wastes its potential value. For AI-assisted ideation to be genuinely useful in real scientific and engineering work, researchers need a way to understand *where an idea came from* and to redirect the process — pursuing a promising thread, discarding a weak one, or asking the system to dig into something specific — rather than treating multi-agent deliberation as an opaque idea-generating machine.

## What makes the system agentic

AgentAgora is a genuinely multi-step, multi-agent LLM system, not a single prompt-response tool. It runs three linked stages: (1) **Perspective Formation**, where it retrieves and grounds "perspectives" (expert-like viewpoints) in actual research literature; (2) **Perspective-Guided Deliberation**, where these perspectives debate and develop research directions, condensing the discussion into a "working synthesis"; and (3) **Perspective Evolution**, where that synthesis is used to revise the perspectives themselves, refine the research brief, and generate follow-up questions. This is autonomous, multi-step planning and action (literature retrieval, multi-agent debate, self-revision of its own internal representations) evaluated as an agent system's contribution to a real task outcome — not just graded as a single piece of generated text.

## How humans and the AI agent collaborate

A researcher using AgentAgora doesn't just type a prompt and wait for an answer. According to the paper's described interaction flow, the researcher picks one lead "Perspective" to draft an initial hypothesis, the multi-agent panel then surfaces discussion threads arising from the different perspectives' viewpoints, and the researcher reviews each proposed resolution — accepting, editing, or rejecting it — before the system folds that decision back into the next round of deliberation and hypothesis refinement. The collaboration is iterative and visible: the human can trace which perspective argued what, and intervene at specific points rather than only at the very end.

## What role the human plays

The human researcher sets the initial research direction, chooses which perspective leads a given round, and acts as the final arbiter at each deliberation checkpoint — approving, editing, or rejecting the agents' proposed resolutions and hypothesis revisions. In the study, participants also thought aloud while working and were interviewed afterward about their experience, making their reasoning part of the data the authors analyzed.

## What role the AI agent plays

The AI side does the heavy lifting of literature grounding, multi-perspective debate, and self-revision: it forms literature-grounded perspectives, runs the actual deliberation among them, synthesizes the discussion, and proposes revised perspectives, refined research briefs, and follow-up questions for the human to react to. It does not simply hand over a finished hypothesis; it structures its own reasoning into a form a human can inspect and redirect.

## How control, initiative, and decisions are shared

Control is explicitly split and interleaved rather than handed entirely to either side. The AI agents take the initiative to propose perspectives, debate, and synthesize; the human takes the initiative to choose a lead perspective, decide which threads matter, and approve or veto each proposed resolution. Because the human's edits and accept/reject decisions feed back into the next round of agent deliberation, this is a tight, repeated loop of shared decision-making rather than a one-shot handoff in either direction — closer to collaborative planning than to either pure delegation or pure oversight.

## The paper's main idea

The authors' central claim is that making a multi-agent ideation system's internal "perspectives" explicit, literature-grounded, and *editable* — rather than treating multi-agent deliberation as an opaque chat log — produces better research hypotheses and a less effortful experience than two more conventional alternatives: a plain group-chat style multi-agent baseline (same underlying workflow, but without structured perspective representations or follow-up-question generation) and a persona-based baseline (agents with fixed expertise profiles that don't evolve through deliberation).

## How the approach works

AgentAgora's pipeline runs Perspective Formation → Perspective-Guided Deliberation → Perspective Evolution, repeating across rounds as the researcher interacts with it. At each stage the system keeps literature grounding attached to its perspectives (rather than relying purely on the model's internal, unattributed "expertise"), and the Evolution stage is specifically designed to revise those perspectives and propose new directions in light of what was just discussed, rather than discarding the discussion once a synthesis is produced.

## Human study or evaluation design

The authors ran **two separate within-subjects, counterbalanced lab studies with real human researchers**, each comparing AgentAgora against a different baseline on hypothesis-generation tasks:

- **Study I** (reported authors' comparison): AgentAgora vs. a **group-chat baseline** that keeps the same underlying multi-agent workflow (literature retrieval, deliberation, hypothesis editing) but omits AgentAgora's structured perspective representation, attribution, and follow-up-question generation.
- **Study II**: AgentAgora vs. a **persona baseline**, where agents are assigned fixed expertise profiles instead of perspectives that evolve through deliberation.

Each participant completed one hypothesis-generation task per condition, in counterbalanced order, and the authors collected participants' initial and final hypothesis drafts, post-task survey ratings (including usability and workload scales), think-aloud commentary during the task, and a final interview.

## Participants and study setting

18 real human participants in total — reportedly engineering and science researchers — split across Study I (10 participants) and Study II (8 participants). The study was conducted remotely over Zoom, participants were compensated $40, recruitment was via personal referrals and outreach to research labs, and the authors state the study was approved by their university's Institutional Review Board with informed consent obtained from all participants. This session could not independently verify participants' specific fields, seniority, or demographic breakdown beyond "engineering and science researchers."

## Experiments or benchmarks

There is no public, named benchmark here; the evaluation is the two controlled human studies described above, using participant-generated hypotheses (rated for novelty, plausibility, significance, testability, and evidence support) and standard HCI instruments — reportedly the System Usability Scale (SUS) and NASA-TLX workload questionnaire — rather than an automated leaderboard task.

## Main results

**As reported by the authors, per the sources checked (not independently verified against the primary PDF in this session):**

- In Study I, hypothheses' novelty and plausibility both rose from each participant's initial to final draft under AgentAgora (reported as roughly +1.60 for novelty and +0.81 for plausibility, both with an adjusted p-value of .010), and these within-condition gains were significantly larger under AgentAgora than under the group-chat baseline (novelty difference ≈ +1.67, plausibility difference ≈ +0.70, both p-adjusted ≤ .02); 9 of 10 participants moved in the same (improving) direction on plausibility.
- SUS usability ratings were significantly higher for AgentAgora than the group-chat baseline (p-adjusted = .023), and NASA-TLX workload was significantly lower (p-adjusted = .012).
- Significance and testability ratings trended in AgentAgora's favor but did not reach statistical significance; one dimension — "evidence support" — actually rose more under the group-chat baseline, a result the authors do not claim favors AgentAgora.
- In Study II, the authors report a smaller novelty gain for AgentAgora over the persona baseline (on the order of +0.26); this session could not confirm the exact comparison value or its statistical significance from the sources available. Across both studies taken together, the authors report that hypothesis plausibility was the one dimension that consistently improved more under AgentAgora than under *both* baselines.

## Effects on human performance, trust, workload, safety, or decision quality

The clearest, most directly "human-outcome" findings are the **workload and usability results from Study I**: participants rated AgentAgora as more usable (higher SUS) and less mentally demanding (lower NASA-TLX workload) than the group-chat baseline, while also producing hypotheses rated as more novel and more plausible. That combination — better output *and* a less effortful experience, in the same within-subjects comparison — is a demonstrated result from the paper, not just an authors' claim, assuming the secondary-source figures hold up against the primary text. The weaker, mixed Study II comparison (smaller, unconfirmed novelty gain against the persona baseline) is a meaningful caveat: the clearest wins were against the plainer group-chat design, not against every possible alternative.

## What is genuinely new

Prior multi-agent research-ideation tools (the paper's related work reportedly includes systems like "Perspectra") have explored letting users choose which expert personas participate, but AgentAgora's distinctive contribution, per the authors, is making the perspectives themselves literature-grounded and *evolving* — revised each round based on what was just discussed and fed into both a refined research brief and new follow-up questions — and then testing this specific design choice against two different, carefully matched baselines (one structural, one persona-based) in controlled human studies rather than relying on hypothesis quality ratings alone.

## Limitations and open questions

By the authors' own apparent framing and as judged from this session's research: both studies are small (10 and 8 participants respectively), conducted with a convenience sample recruited through personal referrals and lab outreach rather than a broad or random sample of researchers, and limited to short single-session hypothesis-generation tasks rather than sustained, real-world research projects. The Study II comparison against the persona baseline looks weaker and less clearly significant than Study I's comparison against the group-chat baseline, which this summary could not fully resolve without the primary PDF. This session also could not independently verify the authors' full statistical methodology (e.g., exactly which multiple-comparison correction produced the "p-adjusted" values), the claimed CHI 2027 acceptance, or whether the GitHub repository found actually corresponds to a public code release for this paper.

## Practical implications

For anyone building AI-assisted brainstorming or research-ideation tools, the practical lesson on offer is that making a multi-agent system's reasoning structured and editable — rather than an unstructured chat transcript — can plausibly improve both the quality of what comes out *and* how effortful it feels to use, at least relative to a comparably capable but less structured baseline. The weaker showing against the persona-based baseline suggests the "structured, evolving perspectives" design may matter most when compared against systems that otherwise look similar, and less when compared against a differently-designed alternative — a nuance worth remembering before assuming any one multi-agent ideation design is uniformly best.

## Why you should care

This paper is a concrete, human-evaluated example of a long-standing hope for human–AI collaboration: that an AI system doing multi-step, multi-agent reasoning can be built to *show its work* in a form a person can actually steer, rather than forcing a choice between blind trust and ignoring it. The fact that the authors measured not just hypothesis quality but also usability and mental workload — and ran two separate controlled comparisons with real researchers — makes this a useful, if still early and small-scale, data point for anyone trying to design agentic tools meant to work alongside people on open-ended, judgment-heavy tasks like research ideation.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"AgentAgora: Evolving Perspectives through Multi-Agent Deliberation for Research Ideation"** (arXiv 2612.39896, submitted 2026-12-23) — **Selected.** Human–AI collaboration relevance 5/5 (researchers actively select, accept, edit, and reject the agent panel's proposed resolutions and hypotheses across iterative rounds — collaborative planning and shared decision-making are the system's core design, not an add-on). Strength of real human evaluation 5/5 (two IRB-approved, counterbalanced within-subjects studies with 18 real engineering/science researchers in total, using validated instruments — SUS, NASA-TLX — plus think-aloud and interviews). Agentic AI relevance 5/5 (a literature-grounded, multi-agent LLM system that autonomously deliberates across linked stages and revises its own internal perspective representations — unambiguously multi-step and agentic, evaluated as a system rather than single-turn text generation). Methodological quality 4/5 (two separate matched-baseline comparisons with multiple-comparison correction, though per-study samples are small — 10 and 8 — and the second study's results are weaker/less clearly confirmed). Practical relevance 4/5 (a concrete, testable design pattern — structured, editable, evolving "perspectives" instead of a flat multi-agent chat log — for AI-assisted research ideation tools). Recency 3/3 (submitted 2026-12-23, the most recent qualifying paper found this run). Selected as the clearest combination of a real, controlled, multi-participant human evaluation and an unambiguously agentic multi-agent system whose entire design is built around a tight human-AI collaboration loop.
2. **"Human or AI? Partner identity and social-relational differences in collaboration"** (also indexed under the title "A person-centred approach to human-agent collaboration: User heterogeneity and the role of partner identity"; arXiv IDs 2612.08725 / 2612.26126 appeared inconsistently across sources and could not be fully reconciled in this session) — Rejected. A real, fairly large controlled study (~241 participants) on whether disclosing an LLM chatbot partner as "AI" vs. presenting it as human changes collaboration — genuinely about human-AI partnership — but the task (a single bounded group-discussion/ranking exercise, the NASA Moon Survival Task) does not involve the agent planning or taking multi-step actions, using tools, or operating in an external environment. Agentic AI relevance too weak (~1–2/5) under this project's working definition.
3. **"From Observing to Directing: Exploring Human Participation in Human-Agent Deliberation for Opinion Evolution"** (arXiv 2612.34018) — Rejected. A real within-subjects study (N=36) directly testing four human-participation modes (Observer, Intervener, Contributor, Director) in human-agent deliberation — a strong structural fit for "adaptive delegation" and "shared control" (collaboration relevance ~4/5) — but the deliberation's goal is shifting the participant's own opinion rather than pursuing an external shared task, and the reported headline finding (roughly 85% of sessions showed no substantial directional opinion change) suggests a largely null main effect. Weaker practical relevance and a less compelling demonstrated outcome than AgentAgora.
4. **"Towards Autonomy-Supportive Human-Agent Interaction: A Co-Design Study with HCI and NLP Researchers"** (arXiv 2612.35811) — Rejected. A thoughtful, on-topic qualitative study (17 co-design sessions with researchers who are regular AI-agent users, surfacing a real tension between delegation and the effort of staying meaningfully involved), but it is a design-elicitation/taxonomy study, not an evaluation of people using a working agentic system to complete a task. No specific agent system is built or tested, so agentic AI relevance is weak (~2/5) and there is no quantitative human-performance outcome.
5. **"Accelerating research through human-AI collaboration: A case study in quantum foundations"** (arXiv 2612.13799) — Rejected. A genuine, practically relevant account of physicists using AI assistance (literature search, problem-statement polishing, building a research-problem database) in real research on quantum foundations, but it is a single narrative case study rather than a controlled evaluation with multiple real participants (weak on "strength of real human evaluation"), and the authors' own framing explicitly limits the AI's role to light-touch assistance rather than autonomous multi-step agentic action (agentic AI relevance ~2/5).
6. **"Supervise, Intervene, Improve: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators"** (arXiv 2612.02316) — Rejected. A real, well-powered human-subjects study (72 participants) squarely about human oversight of autonomous systems, but it concerns classical robot-manipulator supervision with no confirmed large-language-model component, so it fails this project's "LLM-based agentic AI" requirement and falls under the "non-LLM agent architectures" exclusion.

The selected paper was chosen because, among the candidates found and verifiable this run, it uniquely combined (a) a real, controlled, multi-participant human evaluation with validated usability/workload instruments, (b) an unambiguously agentic, multi-stage, literature-grounded multi-agent LLM system, and (c) a design whose entire premise — structured, editable, evolving "perspectives" that the human directly steers round by round — is a direct, substantive instance of shared decision-making and collaborative planning between a human and an agent system, rather than a human simply grading or supervising a finished AI output. Its main weaknesses are the small per-study sample sizes (10 and 8), the weaker and only partially confirmed Study II results, and this session's inability to fetch the primary PDF directly to verify exact statistics, venue, and code availability.
