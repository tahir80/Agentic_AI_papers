# The Agent Finished the Task — But Which of the Other Ways It Could Have Done It Would Have Changed Your Answer?

**Paper title:** Agentic Path Maps: Exposing an Agent's Traversal Through the Garden of Forking Paths
**Authors:** Madeleine Grunde-McLaughlin, Hafsah Usman, Daniel Mitroshkov, Emily Reif, Nino Migineishvili, Lakshya Chauhan, Kevin Yu, Jeffrey Heer, Daniel S. Weld — University of Washington; Daniel S. Weld is also affiliated with the Allen Institute for AI (author order and affiliations as consistently reported across secondary sources checked; not independently re-verified against the arXiv abstract page itself)
**Publication date:** 2026-11-03 (arXiv v1, cs.HC)
**Venue:** arXiv preprint; peer-reviewed venue/acceptance status not confirmed
**Paper link:** https://arxiv.org/abs/2611.04183
**Code link:** Not available (no repository found during this session's research)
**Project page:** Not available
**Date added:** 2026-12-21

> **A note on sourcing:** this session's network policy blocked direct access to arxiv.org and every mirror/aggregator tried (alphaxiv.org, bytez.com, huggingface.co, semanticscholar.org, and others), so the primary PDF could not be opened directly. This summary is built from multiple independent web-search snippets of the arXiv HTML/PDF text and third-party paper-indexing pages, cross-checked against each other for consistency (the sample size, preregistered measures, and headline finding were consistent across sources). The paper itself is a freely available, open-access arXiv preprint — this note is about this session's own retrieval limits, not about the paper's accessibility. Please treat any specific wording below as paraphrase rather than verbatim quotation unless marked otherwise, and verify directly before citing.

---

## The problem the paper addresses

Imagine you ask an AI agent to "clean up this messy spreadsheet and tell me the average sales by region." That sounds like one task, but it is really a chain of small, often invisible decisions: how to handle a few obviously wrong entries, whether to drop or fix rows with missing values, which rows count as duplicates, which statistical method to use. A human analyst doing this would make those calls based on context — knowledge the agent usually doesn't have and the user didn't think to spell out. An LLM agent, left to work autonomously, has to make all of those calls anyway, picks one path through that "forking" decision space, and hands back a single confident-looking answer. The paper's problem statement is that users then see only that one answer and have no way to know it was one path among many plausible ones — so they can't tell whether a different, equally reasonable choice earlier in the process would have changed the result.

## Why this problem matters

Stopping the agent to ask about every small decision would defeat the point of delegating the task in the first place — nobody wants to answer ten clarifying questions for "what's the average sales by region." But silently picking one path and presenting it as *the* answer invites exactly the kind of overreliance that worries researchers in human–AI interaction: people tend to accept a single, fluent-looking output without considering how shaky or arbitrary the choices behind it were. This is the same "researcher degrees of freedom" problem long studied in statistics — different defensible analysis choices can produce different conclusions from the same data — except now an autonomous agent, not a human researcher, is the one making the choices, often with no analyst in the loop to notice.

## What makes the system agentic

The system under study is an LLM-based agent that autonomously executes a multi-step data-analysis task end to end: given an underspecified instruction, it makes a sequence of consequential decisions (data cleaning choices, method choices, and so on) and produces a finished result without the user watching each step. This is squarely agentic by this project's criteria — a central LLM, a concrete task, multi-step planning and decision-making, and action beyond a single text reply — and, notably, the paper's contribution is built specifically around exposing *that* multi-step decision trajectory, not just the agent's final output.

## How humans and the AI agent collaborate

The collaboration here is deliberately **not** real-time, turn-by-turn interaction. The agent runs the entire task autonomously first. Only afterward is the human brought in — shown a visualization ("Agentic Path Maps") of the alternative paths the agent could have taken at its decision points but didn't, alongside the path it actually took. The human's job at that point is to review this map, decide how much to trust the result, and form their own judgment about the right answer, informed by context the agent didn't have.

## What role the human plays

The human is a post-hoc reviewer and final decision-maker, not a co-pilot steering the agent step by step. After the agent finishes, the human inspects the map of paths, estimates what they believe the correct answer to be, and states how confident they are in that estimate. In effect, the human's job is to bring back in the context and judgment the agent lacked, using the exposed alternatives as evidence rather than taking the agent's single output on faith.

## What role the AI agent plays

The agent does all of the actual work: it autonomously executes the underspecified data-analysis task, making the sequence of branching decisions itself, with no mid-task check-ins. According to the paper (per the design-space contribution the sources describe), the agent or supporting tooling is also responsible for surfacing a representative sample of the *alternative* paths it did not take, not just logging the one path it followed — this is the system capability the authors designed and are testing.

## How control, initiative, and decisions are shared

Initiative sits almost entirely with the agent during execution — it is not interrupted and does not ask clarifying questions mid-task. Oversight and final judgment sit with the human, but only after the fact, and the paper's central design question is how much and what kind of information to show the human at that oversight stage to help them calibrate how much to trust the single answer they would otherwise have received. This is a "trust-but-verify," review-after-the-fact model of shared control, rather than mixed-initiative interaction during the task itself.

## The paper's main idea

The authors' core proposal is to treat an agent's unstated decision branches as something worth deliberately showing to users, not just something to log internally. They borrow the "garden of forking paths" framing from statistics (where it originally described how many different defensible analysis choices a human researcher could have made) and apply it to LLM agents, then contribute (a) a design space for how to visualize these alternative, not-taken paths to a user — "Agentic Path Maps" — and (b) an empirical test of whether seeing them actually changes how much people rely on the agent's single output.

## How the approach works

An LLM-based agent is given an underspecified data-analysis instruction and runs it autonomously, branching at decision points along the way (e.g., how to handle outliers or missing data, which method to apply). Rather than keeping only the one executed path, the system is built to also surface a sample of the other plausible paths the agent could have taken. These are shown to the user afterward through an Agentic Path Map interface, which the authors designed to let a person compare the path actually taken against the alternatives before forming their own judgment.

## Human study or evaluation design

The authors ran a **preregistered, controlled human-subjects study**. The manipulated factor was how many alternative paths participants were shown: a single "extreme" path on its own, versus being shown multiple (reportedly up to nine, with a secondary comparison against a reduced sample of three) alternative paths alongside it. Preregistered outcome measures reported in the sources checked include "Weight of Advice" (how much a person's stated belief shifts toward the agent's output), how close participants' posterior belief ended up to the median answer across the space of plausible paths (the "multiverse median"), time spent reviewing, and three dimensions of cognitive load (intrinsic, extraneous, germane).

## Participants and study setting

**N = 48 participants**, in what the sources describe as a convenience sample recruited from an academic institution, in a controlled online/lab study (not a field deployment, not simulated or synthetic users). This session could not independently verify recruitment platform, compensation, or demographic breakdown beyond the participant count itself.

## Experiments or benchmarks

There is no public benchmark or leaderboard task here; the "experiment" is the preregistered controlled comparison itself, run on a data-analysis task domain designed by the authors, with the number and framing of shown alternative paths as the manipulated variable.

## Main results

Per the sources checked (not independently verified against the primary PDF by this session):
- **Author-reported/demonstrated finding:** participants largely did not spontaneously consider that the agent might have taken a different path when they were shown only its single output.
- **Demonstrated experimental result:** when participants were shown multiple alternative paths rather than one extreme path, their Weight of Advice on that single extreme output was lower, and their posterior belief moved closer to the "multiverse median" across the space of plausible answers; participants also reported wider confidence intervals when shown multiple paths.
- A secondary (seemingly non-preregistered) analysis compared showing nine paths versus a reduced sample of three, framed by the authors as a question of how much exposure helps versus overwhelms.
- **Authors' own caveat/claim:** the sources indicate the authors explicitly discuss trade-offs — generating and displaying multiple paths costs more compute, and reviewing more alternatives can add to a user's cognitive load — rather than presenting the approach as a free win.

## Effects on human performance, trust, workload, safety, or decision quality

The clearest human-related outcome reported is a **reduction in overreliance / better-calibrated trust**: when people could see that the agent had other options, they leaned less heavily on its single stated answer and reasoned closer to what a fuller view of the plausible analysis space would suggest. The flip side, flagged in the sources as the authors' own discussion point rather than a demonstrated downside they measured in detail, is a plausible cognitive-load cost of reviewing more alternatives. No data on task completion time pressure, longer-term trust, or downstream decision accuracy beyond the lab task was found in the sources checked.

## What is genuinely new

*My interpretation, based on what the sources describe:* most work on agent transparency focuses on showing users what the agent *did* (its trace or reasoning log). This paper's distinctive move is to focus instead on what the agent *did not* do but plausibly could have — explicitly surfacing the road not taken as the mechanism for calibrating trust, and testing this with a preregistered quantitative design rather than a purely qualitative or design-exploration study. Applying the statistics literature's "researcher degrees of freedom" framing to an autonomous LLM agent's own decision space, rather than to a human analyst's, also appears to be a novel framing per the sources checked.

## Limitations and open questions

As reported/inferable from the sources: the study covers a single task domain (data analysis), so it's unclear whether the same benefit (or cognitive-load cost) would hold for other agentic domains like coding, web browsing, or scheduling. The sample (N = 48, an academic convenience sample) is modest and the setting is a lab/online study rather than a field deployment with real stakes. The intervention is purely post-hoc review; the paper does not test showing alternative paths mid-task or letting users redirect the agent based on them. This session also could not independently verify the authors' exact statistical results, effect sizes, or full discussion of limitations beyond what secondary sources reported.

## Practical implications

If the reported findings hold up, this points to a concrete, implementable interface pattern for anyone building human-oversight tools for autonomous LLM agents: don't just show the one answer or a log of what the agent did — show a sample of what it could plausibly have done differently. That is a direct, actionable design lever for products trying to combat automation bias in agentic AI tools, at an explicit cost (compute, and possibly user cognitive load) that builders would need to weigh.

## Why you should care

As agents are trusted with more underspecified, multi-step tasks, the risk is not that they fail outright but that they quietly make reasonable-sounding choices nobody asked them to make — and users accept the result because it's the only one they ever see. This paper's contribution is a tested, data-backed argument that making an agent's *unstated* choices visible, not just its final output, measurably helps people calibrate how much to trust it. That is squarely the kind of human-oversight mechanism this project tracks: not autonomy for its own sake, but a method engineered specifically to keep a human's judgment meaningfully in the loop.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"Agentic Path Maps: Exposing an Agent's Traversal Through the Garden of Forking Paths"** (arXiv 2611.04183, submitted 2026-11-03) — **Selected.** Human–AI collaboration relevance 5/5 (the paper's entire contribution is a mechanism specifically designed to let humans calibrate trust in and oversee an autonomous agent's decisions after the fact). Strength of real human evaluation 4/5 (a real, preregistered, controlled study with N=48 real human participants — modest scale and an academic convenience sample, but a genuine human-subjects experiment with preregistered hypotheses, not a survey, simulation, or hypothetical-scenario judgment task). Agentic AI relevance 5/5 (an LLM agent autonomously executing a multi-step, branching data-analysis task; the research object is explicitly the agent's own decision trajectory). Methodological quality 5/5 (preregistered design, controlled manipulation, multiple validated outcome measures including cognitive load). Practical relevance 4/5 (a concrete, transferable UI pattern for human-oversight tooling, though demonstrated in one task domain). Recency 2/3 (submitted 2026-11-03, about 48 days before this run — outside the ideal 30-day window but within the 60-day fallback this project's instructions allow when nothing more recent and equally strong is available). Selected as the strongest combination of a genuine preregistered human-subjects experiment, an unambiguously agentic system, and a finding squarely about calibrated trust and human oversight of agent decisions.
2. **"Evaluating the Participation of Proactive Scouting Agents in Real-time Human Team Meetings"** (arXiv 2611.28009) — Rejected (close runner-up). A real-time agent that autonomously monitors and speaks into live human team deliberation, evaluated with small real human teams (4–5 people) in controlled with/without-agent trials (reported p=0.006/p=0.050) — strong on both agentic relevance and real human evaluation, but the domain is narrow (sports/forecasting deliberation), the work appears vendor-affiliated (a commercial AI company) rather than independent academic research, and this session could not resolve an internal inconsistency in the reported submission date across secondary sources.
3. **"Benefits and Barriers to Human-AI Teaming for Crisis Counseling"** (arXiv 2611.21558) — Rejected. Has by far the strongest real-world human evidence of any candidate found (108 real counselors, an 8-month real deployment on a live crisis hotline, 27,778 real copilot messages, interviews and shadowing) — but the described system is a message-drafting copilot that counselors "request, edit, and send," and no autonomous multi-step tool use or planning beyond drafting assistance could be confirmed from the sources checked, making its agentic-AI fit too weak (≈3/5) relative to this project's working definition.
4. **"It Speaks Like Me, but Can It Speak for Me? Curating Mimetic Agents for Delegated Workplace Communication"** (arXiv 2612.11555) — Rejected. Excellent recency (posted ~2026-12-07, within 30 days) and a real N=34 within-subjects human study on delegation willingness, but the evaluation is via participants judging hypothetical delegation scenarios rather than observing an agent actually executing multi-step communication tasks, so agentic-AI relevance is only moderate (≈3/5).
5. **"How developers split roles among them and a coding agent and what 'collaboration' means"** (arXiv 2611.26668) — Rejected. On-theme (real practitioner survey and archival data on how work and initiative are divided between developers and coding agents) and from an established empirical software-engineering research group, but it is survey/archival self-report rather than an observed interaction or controlled study, and exact sample sizes could not be confirmed, making it a weaker choice than the preregistered experiment selected above.
6. **"Following Delegation Traces to Study Human Oversight in Interaction with Multimodal AI"** (arXiv 2610.21948, XAI.it 2026 workshop paper) — Rejected as a backup-only option. Conceptually on-theme (human oversight via "delegation traces") but the demonstrated setting is a Video-QA judgment/correction task on a single AI output rather than oversight of a multi-step, tool-using agent, so agentic-AI relevance is weak (≈2/5), and it falls outside the 60-day recency window.

The selected paper was chosen because, among the candidates found and verifiable this run, it uniquely combined (a) a genuine preregistered, controlled human-subjects experiment (not a survey, not hypothetical scenarios, not simulated users), (b) an unambiguously agentic autonomous multi-step system that is itself the object of study, and (c) a finding that speaks directly and non-obviously to this project's core interest in calibrated trust and human oversight of agent decision-making. Its main weaknesses are a modest sample size (N=48), a single task domain, and that this session could not independently verify the primary PDF's exact statistics or confirmed venue status.
