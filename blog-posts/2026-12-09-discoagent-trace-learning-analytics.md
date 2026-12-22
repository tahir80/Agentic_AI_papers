# Can an AI Agent Learn to "Read" a Classroom So Experts Don't Have to Start From Scratch?

**Paper title:** DiscoAgent: LLM-Based Agents That Discover Context to Operationalize Theory in Trace-Based Learning Analytics
**Authors:** Dominik Glandorf, Seyed Parsa Neshaei, Fares Fawzi, Ekaterina Shved, Fatma-Betül Güres, and additional co-authors (the arXiv listing and secondary aggregators show roughly 13–14 authors in total; the complete author list and affiliations could not be independently confirmed in this session)
**Publication date:** first posted 2026-12-09 (arXiv v1, cs.AI/cs.HC)
**Venue:** arXiv preprint. Some third-party paper-tracking sites describe it as intended for the Journal of Learning Analytics (LAK27 special issue), but this session could not independently confirm acceptance at that venue
**Paper link:** https://arxiv.org/abs/2612.14896
**Code link:** Not available (no repository could be confirmed in this session)
**Project page:** Not available
**Date added:** 2026-12-22

> **A note on sourcing:** this session's direct network access to arxiv.org and most paper-mirror/aggregator sites was blocked by the environment's network policy, so the PDF could not be opened directly. This summary is built entirely from search-engine-indexed excerpts of the paper (its abstract, introduction, and results sections as quoted by search results and by third-party paper-tracking pages), cross-checked across several independent queries for consistency. The headline figures below (92.6%, 86%, the six learning contexts, the 10-expert study, the 3.6→4.2 trust shift) appeared consistently across multiple independent search results, which is reassuring, but none of this was read directly from the primary PDF in this session. Treat specific numbers as well-corroborated but not independently verified, and check the paper directly before citing them precisely.

---

## The problem the paper addresses

Learning scientists have plenty of theories about what makes learning work — ideas like "engagement," "self-regulation," or "productive struggle." The hard part is turning a fuzzy theoretical idea into something you can actually measure from the digital exhaust a learning platform leaves behind: clicks, timestamps, answers, retries. That translation step — called "operationalization" in the paper — currently takes a lot of skilled human effort, and it has to be redone almost from scratch every time researchers move to a new learning platform, a new course, or a new student population, because the same raw signals mean different things in different contexts. That effort bottleneck is what DiscoAgent is built to address.

## Why this problem matters

Learning analytics research and ed-tech products both depend on these operationalized indicators — they're what a dashboard, an early-warning system, or a research paper's statistics actually run on. If building them always requires a learning-science expert to manually dig through a new platform's logs and reinvent indicator definitions, the whole field scales poorly: good measurement stays locked to the handful of contexts experts have personally studied. A tool that can shoulder some of that translation work, without silently producing indicators that measure the wrong thing, could let good measurement spread to many more classrooms and platforms than expert labor alone can cover.

## What makes the system agentic

DiscoAgent is not a single prompt-and-answer tool. According to the paper's own description (as quoted in indexed excerpts), it runs a two-stage, multi-step pipeline on each new learning environment:

1. **Context discovery** — the agent actively explores the learning platform's own browser-based user interface and separately analyzes raw trace/log data using Python, building up its own written documentation of how the environment works and what data it produces.
2. **Indicator implementation** — using that self-built context, the agent then drafts indicator definitions (each with a named construct, a description, and its reasoning) and writes a self-contained, executable Python script that computes one indicator value per student from the raw trace data.

That combination — autonomously navigating a real interface, writing and running code as a tool, and producing artifacts that are then used downstream — is what makes this an agentic system in the sense this digest tracks, rather than a chatbot that just answers questions about data it's handed.

## How humans and the AI agent collaborate

The paper evaluates DiscoAgent in two complementary ways: an automated evaluation across six diverse real learning contexts, and a qualitative expert study that is squarely about human-AI collaboration. In the expert study, ten domain experts (six learning scientists and four computer scientists) — each already familiar with one of the six learning contexts and with constructs they had previously operationalized there by hand — were asked to evaluate DiscoAgent's two-stage output in their own area of expertise, reflect on it, and discuss how they would want to work with such an agent going forward.

## What role the human plays

Experts play two distinct roles the authors explicitly separate: *understanding* what the agent produced (checking whether its context write-up and indicator reasoning make sense and are trustworthy) and *influencing* it (judging, correcting, and redirecting its indicator choices based on their domain expertise about what "good evidence" for a construct actually looks like). Before seeing the agent's output, experts also reported, via a pre-survey, how painful manual indicator development already was for them — most described it as very or extremely time-consuming and said implementations usually need rework when moved across platforms, which is the baseline the agent is meant to improve on.

## What role the AI agent plays

The agent acts as a fast first-pass collaborator: it explores a new context on its own, proposes indicator definitions with its reasoning attached, and ships runnable code — doing in a short autonomous pass what previously required a researcher's manual log-diving. It is explicitly framed by the authors (per indexed excerpts) as intended to support experts rather than replace them, surfacing draft work for a human to inspect and refine rather than outputting indicators meant to be trusted and deployed unchecked.

## How control, initiative, and decisions are shared

Initiative sits mostly with the agent during context discovery and first-draft indicator generation — it explores and proposes without needing a human to specify each step. But the paper's framing, drawing on Cukurova's levels of human-AI teaming, treats final authority over whether an indicator is valid as something that has to stay with the human expert, especially for the more conceptual parts of the job. The authors' own reading is that implementation-level work (writing the computation code once a construct is well-specified) can reasonably be delegated fairly transactionally, while the more conceptual work of deciding what should count as evidence for a construct needs a higher, more genuinely collaborative level of teaming rather than one-shot automation.

## The paper's main idea

Rather than trying to fully automate "theory operationalization," the authors propose splitting the job into a context-discovery stage and an indicator-implementation stage, having an LLM agent do both autonomously as a first pass, and then studying — empirically, with real domain experts — where that agent's output is trustworthy enough to accept and where it still needs expert correction.

## How the approach works

DiscoAgent first builds its own model of an unfamiliar learning environment by exploring its interface and probing its trace data, producing written context documentation as an artifact a human can later read and check. It then uses that documentation to generate candidate indicators (each tagged with its target construct and the reasoning behind it) plus the code to compute them. This separation of "understand the world" from "build the measurement" lets the same pipeline be pointed at new, previously unseen learning platforms without being hand-coded for each one.

## Human study or evaluation design

The human-centered evaluation (the paper's RQ3, per indexed excerpts) was an exploratory, qualitative study. A pre-survey captured each expert's background and their baseline views on manual indicator development (reported as painful and hard to transfer across platforms) and their baseline trust in an AI agent's ability to understand a learning context and suggest indicators. Each expert then worked through DiscoAgent's two-stage output for a context and constructs they personally knew well, and the first author inductively coded all ten resulting transcripts, mapping the codes onto Cukurova's teaming-level framework.

## Participants and study setting

Ten experts (six learning scientists, four computer scientists) were recruited by convenience sampling from researchers who had previously worked in at least one of the paper's six learning contexts — i.e., real domain experts evaluating a system in their own area of specialization, not crowdworkers or simulated personas.

## Experiments or benchmarks

Beyond the expert interviews, the authors ran an automated evaluation of DiscoAgent across six diverse real learning contexts (not a single platform), assessing the agent's context understanding (via question-answering about the environment), the variability of the indicators it produced, and — with expert judgment layered on top — construct relevance and evidence fidelity of 72 generated indicators in total. DiscoAgent's indicator variability was compared against a non-agentic LLM baseline that was not given the exploration stage.

## Main results

DiscoAgent answered 92.6% of context-understanding questions correctly across the six learning contexts. Experts judged 86% of the 72 generated indicators as related to their intended construct (53% primarily driven by it, 33% merely associated with it) — but flagged evidence-fidelity concerns (whether the indicator captures the *best* evidence for the construct, not just *some* related evidence) in most of them. DiscoAgent's indicators showed usable variability across all six contexts, while the non-agentic LLM baseline's indicators failed that variability check in two of the six contexts (reported as the Glacier Project and Pensée contexts).

## Effects on human performance, trust, workload, safety, or decision quality

Experts were most positive about the implementation stage specifically — the authors report experts' self-reported trust in the agent's *correct implementation* of an indicator rose from roughly 3.6 to 4.2 (on the paper's rating scale) after seeing the agent's output, compared to their pre-survey baseline. At the same time, the qualitative coding suggests experts did not extend that same confidence to the agent's judgment about *what counts as good evidence* for a construct — the evidence-fidelity concerns above are the experts' own identified gap, not a failure the automated metrics alone surfaced.

## What is genuinely new

The explicit two-stage separation of context discovery from indicator implementation, tested across six genuinely different learning environments rather than one, is a methodological contribution in itself. Layering a structured expert study on top — one that doesn't just ask "is this accurate?" but explicitly asks where experts want to *understand* versus *influence* the agent, using a teaming-levels framework — is what makes this a genuine human–AI collaboration study rather than only an agent-capability benchmark.

## Limitations and open questions

The expert study is small (10 participants) and exploratory/qualitative with no control condition, and participants were convenience-sampled from researchers already connected to the specific learning contexts studied, which limits how far the findings generalize. The headline accuracy numbers (92.6% context QA, 86% construct relevance) come from the authors' own evaluation protocol rather than an independent benchmark, and the evidence-fidelity weakness the experts flagged suggests the agent is not yet reliable enough to deploy indicators without expert review. No public code repository or dataset release could be confirmed in this session, and because this session could not fetch the arXiv PDF directly, the figures and study details above rely on secondary, search-indexed excerpts rather than a direct reading of the primary text — they should be checked against the paper itself before being cited precisely.

## Practical implications

For teams building learning-analytics tools or ed-tech dashboards, this suggests a workable division of labor: let an agent do the expensive, repetitive first pass of exploring a new platform and drafting measurement code, but keep a domain expert in the loop specifically to vet *what the indicator is evidence of*, not just whether the code runs. That's a more targeted (and more checkable) form of human oversight than either "trust the agent's output" or "have an expert build everything from scratch."

## Why you should care

This is a concrete, recent example of an agentic AI system whose designers didn't just measure "did the agent get the right answer" — they built a study specifically to find out which parts of a specialized, high-stakes judgment task a domain expert still needs to touch, and which parts can be safely handed off. That's exactly the kind of calibrated-delegation question that matters as agentic AI tools move into more research and operational workflows that currently depend on scarce expert time.
