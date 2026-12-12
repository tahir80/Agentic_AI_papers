# Who Should Be in Charge When AI Helps Researchers Study Social Media?

**Paper title:** Supporting Researcher Control in AI-Assisted Social Media Analysis: A Mixed-Methods Study of AI4OSN
**Authors:** Qile Wang, Abhishek Karwankar, Shukria Muhammadi, Srikanth Kumar Perumalla, Abhin Suresh, Sunita Chandrasekaran, Kenneth E. Barner, Matthew Louis Mauriello (University of Delaware, Department of Computer & Information Sciences and Department of Electrical and Computer Engineering)
**Publication date:** first posted 2026-11-16 (arXiv v1); revised 2026-11-24 (v2)
**Venue:** arXiv preprint, cs.HC (peer-reviewed venue not confirmed in this session's research)
**Paper link:** https://arxiv.org/abs/2611.22006
**Code link:** Not available (no public repository found in this session's research)
**Project page:** Not available (none found in this session's research)
**Date added:** 2026-12-12

> **A note on sourcing:** this session's network access to arxiv.org and related mirror sites (alphaxiv, bytez, semanticscholar, etc.) was blocked by the environment's network policy, so the primary PDF/HTML could not be opened directly. This summary is built from the paper's abstract and from search-indexed excerpts of its text (including its results, limitations, and author/affiliation listings) gathered across several independent queries that were consistent with one another. The paper itself is a freely available, openly accessible arXiv preprint. Treat specific figures below as well-corroborated from these excerpts but not independently verified against the full PDF.

---

## The problem the paper addresses

When researchers use large language models to help analyze social media data — deciding which posts are relevant to a research question, labeling them, and making sense of what they find — the AI can quietly take over judgment calls that are supposed to belong to the human researcher. The paper argues that most "AI-assisted" research tools either hand too much control to the AI (so the researcher can't tell *why* a post was included or excluded) or bolt AI features onto existing workflows without checking whether the result still supports good research practice. The authors set out to build and test a tool that keeps the researcher firmly in charge at every step while still letting AI help with the tedious parts.

## Why this problem matters

Social media research increasingly needs AI help simply because of scale — millions of posts, incomplete views of the whole conversation, and limited time. But in research methodology, the person's judgment about relevance, context, and meaning is the whole point: if an AI silently decides what counts as "relevant" or quietly colors how a researcher interprets a dataset, the resulting study's validity is compromised, even if nobody notices. Getting the balance of control right — AI as a fast, inspectable assistant rather than an invisible decision-maker — matters for the integrity of any field that uses these tools, not just social media studies.

## What makes the system agentic

AI4OSN is described in the paper as an LLM-powered, multi-agent platform, not a single chatbot turn. It carries out multi-step work on the researcher's behalf: translating a research interest into a structured query, calling out to collect matching posts from a social platform (X/Twitter), running an AI-assisted labeling pass over the retrieved data, and producing preliminary summaries to support sensemaking. Each of these is a distinct, goal-directed step chained together in a project workspace, and the system is evaluated on how well it performs this whole pipeline — not on the quality of a single generated response.

## How humans and the AI agent collaborate

The platform is built around three researcher-controlled "stage transitions": turning a vague interest into a concrete query, turning a query into relevance judgments on retrieved posts, and turning a labeled collection into early interpretations. At each transition, the AI proposes something — a query refinement, a relevance label, a draft summary — and the researcher can inspect, accept, override, or ignore it before moving to the next stage. Nothing proceeds automatically without the researcher's say.

## What role the human plays

The researcher owns every substantive decision: what counts as a relevant post, how data should be labeled, and what the labeled collection actually means. The AI's suggestions are explicitly framed as an "inspectable advisory resource" — something the researcher can look into and check, not something that acts unsupervised. Researchers can label data entirely by hand if they choose, using the AI-based labeling option only when and how they want to.

## What role the AI agent plays

The AI agent does the heavy lifting of search and triage: constructing/refining queries, pulling candidate posts, proposing relevance labels, and drafting preliminary summaries that the researcher can use as a starting point for sensemaking. It acts as a fast first-pass collaborator across the whole research pipeline rather than a tool invoked once for one narrow subtask.

## How control, initiative, and decisions are shared

This is a clear case of mixed initiative with the authority slider kept firmly on the human side: the AI can act and propose at each stage, but the researcher retains veto and revision power at every transition, and the system is explicitly designed so AI contributions remain visible and checkable rather than opaque. The paper frames this as a deliberate design response to the risk that AI assistance, left unchecked, erodes the researcher's own critical judgment.

## The paper's main idea

The central contribution is a design-and-evaluation case study: build a real, usable mixed-initiative platform for an entire social-media-research pipeline (not just one step), explicitly engineer researcher control into every AI touchpoint, and then test — with real researchers doing real research tasks — whether that control actually translates into usable, trustworthy, confidence-building collaboration, rather than just assuming it would.

## How the approach works

Researchers work inside project workspaces that move them through the pipeline stages: creating a project, configuring a search query (with AI assistance available to refine it), reviewing and labeling retrieved posts for relevance (manually or AI-assisted), and using AI-drafted summaries as a jumping-off point for interpretation. At each stage, AI output is presented in a way intended to be inspected rather than simply trusted, so the researcher can see the basis for a suggestion before deciding whether to use it.

## Human study or evaluation design

The authors ran a mixed-methods user study with real participants completing representative research tasks on the platform: creating a project, configuring a query, reviewing/labeling data for relevance, and using AI-assisted analysis. The study combined standardized usability and confidence measures with qualitative feedback (participant comments on strengths and friction points), and the work received institutional ethics (IRB) approval, according to search-indexed excerpts of the paper.

## Participants and study setting

**18 real human participants** took part, working with real X/Twitter data inside the AI4OSN platform. This session's research could not confirm further demographic detail (e.g., participants' research experience level, recruitment method, or compensation) from the primary text — these should be checked against the full paper.

## Experiments or benchmarks

The evaluation is a single integrated user study rather than a separate automated benchmark: the same 18 participants completed the same four task types (project creation, query configuration, data review/labeling, AI-assisted analysis), with usability (SUS), self-reported confidence changes, and workload captured around the AI-supported steps, plus open-ended feedback on what worked and what didn't.

## Main results

Reported results, per search-indexed excerpts: an above-benchmark mean System Usability Scale (SUS) score of 79.7; increased self-reported researcher confidence in AI-assisted annotation and analysis tasks (with confidence gains reported across collecting, labeling/annotating, and analyzing data, though this session could not confirm the exact pre/post numbers); and low self-reported cognitive workload during AI-supported sensemaking specifically. Participants described AI4OSN's strengths as effective AI support, a clear and navigable workflow, and low barriers to use — but also reported friction, including cases where AI-generated labels and summaries didn't match their own judgment, and difficulty writing effective prompts.

## Effects on human performance, trust, workload, safety, or decision quality

The paper's human-related outcomes center on usability, confidence, and workload rather than task accuracy: participants found the AI-assisted pipeline easy to use (SUS 79.7) and became more confident performing data collection, labeling, and analysis with AI help, while reporting low cognitive workload specifically during AI-supported sensemaking. At the same time, the authors report a trust-relevant friction point — AI-generated relevance labels and summaries sometimes diverged from what participants themselves judged, meaning the "inspectable advisory" design was tested in practice, not just assumed to work, and researchers still had to actively exercise judgment rather than defer to the AI.

## What is genuinely new

By the authors' own apparent framing, the novel contribution is treating researcher control as a first-class design requirement across an *entire* multi-stage AI-assisted research pipeline — query formulation, collection, labeling, and sensemaking — rather than adding an AI feature to one isolated step, and then validating that design choice with a real mixed-methods study rather than a usability inspection alone. The explicit focus on keeping AI contributions inspectable and overridable at every stage transition, and measuring whether that actually produces usable, confidence-building collaboration, is the paper's distinct angle within the broader human-AI research-tooling literature.

## Limitations and open questions

The authors themselves flag several limitations (per search-indexed excerpts of the paper): the platform and study covered only one social platform (X/Twitter), so it's unclear how the design generalizes to other platforms with different data types and moderation norms; relevance labeling for social media is inherently interpretive and context-dependent, which limits how cleanly "AI label accuracy" can even be measured; the study did not establish whether retrieved posts are representative of the broader conversation on a topic; and the participant pool and underlying models should be expanded in future work (more novice and experienced researchers, newer model comparisons) for more statistically powered conclusions. This session's own limitation is that it could not read the full PDF directly, so exact statistics beyond the headline SUS score should be checked against the primary source.

## Practical implications

For anyone building AI-assisted research or analysis tools — not just for social media — the practical lesson is that keeping humans in control doesn't have to come at the cost of usability or confidence; a well above-average SUS score alongside increased researcher confidence suggests that "inspectable, overridable AI assistance at every stage" is a viable, user-accepted design pattern, not just a safety constraint that frustrates users. The reported mismatch between AI labels and researcher judgment is also a concrete reminder that AI-assisted labeling tools need design features that make disagreement visible, rather than invisibly accepted.

## Why you should care

As AI tools get folded into more stages of research and knowledge work, the open question is rarely "can the AI do this step?" but "who should decide, and how do we know the human is still really deciding?" AI4OSN is a concrete, tested example of designing for researcher control across a full AI-assisted workflow rather than retrofitting it onto one step, and its mixed-methods evaluation offers early evidence that this kind of design can be both usable and trusted — while also surfacing, honestly, where AI judgment and human judgment still diverge in practice.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"Supporting Researcher Control in AI-Assisted Social Media Analysis: A Mixed-Methods Study of AI4OSN"** (arXiv 2611.22006, first posted 16 Nov 2026) — **Selected.** Human–AI collaboration relevance 4/5 (the entire design is built around researcher-controlled stage transitions, AI as an inspectable advisory resource, and calibrated trust — a direct match for this project's shared-decision-making and calibrated-reliance priorities). Strength of real human evaluation 4/5 (18 real participants, IRB-approved mixed-methods study with standardized usability/confidence/workload measures plus qualitative feedback). Agentic AI relevance 4/5 (an LLM-powered multi-agent platform doing multi-step, tool-using work — query construction, live data collection from a social platform, AI-assisted labeling, and summarization — evaluated as a pipeline, not a single response). Methodological quality 4/5 (mixed-methods with both quantitative instruments and qualitative analysis, ethics-approved). Practical relevance 3/5 (directly useful for a specific but important user base: social-science/digital-methods researchers; narrower than a general-purpose coding or workplace tool). Recency 3/3 (posted within the last 30 days). Selected for combining strong, directly-relevant real human evaluation with clear multi-step agentic design and the best recency among qualifying candidates.
2. **"Generation and Verification: Human-Agent Collaboration for Safety-Critical Automotive Software Engineering"** (arXiv 2610.35982, REALM 2026 workshop) — Rejected, close second. A real two-week production pilot with 9 automotive engineers, exposing verification as a separate, developer-triggered tool rather than folding it into generation (a genuine shared-control design), with a striking finding that generated code had fewer rule violations than the engineers' own shipped code. Strong on practical relevance (5/5) and agentic design (multiple MCP tools: generate/edit/verify), but weaker on recency (~1.5 months old, outside the 30-day window) and a smaller, more preference-survey-oriented human evaluation (pilot usage patterns and a tool-preference survey rather than confidence/workload/usability instruments).
3. **"Learning User Preferences Through Interaction for Long-Term Collaboration" (MultiSessionCollab)** (arXiv 2601.02702) — Rejected. Real 19-participant study across three consecutive sessions (coding, writing, problem-solving) with a genuine human-AI personalization angle, but posted in January 2026 (recency 1/3) and the underlying system reads more as a memory-augmented conversational assistant than a clearly multi-step, tool-using agent, weakening agentic AI relevance relative to AI4OSN's explicit multi-agent pipeline.
4. **"When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction"** (arXiv 2612.07780, Dec 2026) — Rejected. Very recent and agentic (computer-use agents performing multi-step GUI actions), with a real 3-week, 8-participant diary study with blind screen-reader users, but the agent evaluation itself runs offline on commands collected from the diary study rather than during live human-agent collaboration, and it builds on the same diary-study population/prototype as a computer-use accessibility paper already present in this repository's table, risking topical near-duplication.
5. **"We Ran a Research Sprint With AI. The AI Worked. The Research Didn't"** (arXiv 2611.03946, Nov 2026) — Rejected. A real 12-participant pilot naming genuine human-AI collaboration failure modes, but the authors frame it as a small, non-replicated pilot with no independent output-quality scoring, and the autonomous-agent component is secondary to the paper's main (qualitative, team-process) object of study — weaker methodological quality and agentic relevance than AI4OSN.
6. **"Open Challenges and Opportunities in Human-Agent Systems"** (arXiv 2611.14846, Nov 2026) — Rejected. Squarely on-topic but a position/survey report rather than an empirical study with its own human-subjects evaluation or a new concrete system — doesn't clear this project's bar for a paper without a human study (no major new method for oversight/delegation/control of its own).
7. **"Human or AI? Partner identity and social-relational differences in collaboration"** (arXiv 2612.08725, Dec 2026) — Rejected. Very recent, real 241-participant between-subjects study, but the "agent" is a simple LLM chatbot partner on a static collaborative-reasoning task (NASA Moon Survival Task) with no tool use, multi-step planning, or environment interaction — fails this project's agentic AI relevance threshold.

AI4OSN was chosen over the close second (the automotive paper) primarily on recency (posted within the last 30 days vs. about six weeks old) combined with a human evaluation that used standardized, collaboration-relevant instruments (usability, confidence, workload) directly aligned with this project's priority topics (shared decision-making, calibrated trust, human oversight of AI-proposed actions), rather than a usage-pattern/preference survey.
