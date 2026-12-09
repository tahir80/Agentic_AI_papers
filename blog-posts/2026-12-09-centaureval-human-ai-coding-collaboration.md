# The Coding Tasks Neither Humans Nor AI Can Solve Alone

**Paper title:** CentaurEval: Benchmarking Human-in-the-Loop Value in Agentic Coding
**Authors:** Hanjun Luo, Chiming Ni, Jiaheng Wen, Zhimu Huang, Yiran Wang, Bingduo Liao, Sylvia Chung, Yingbin Jin, Xinfeng Li, Wenyuan Xu, XiaoFeng Wang, Hanan Salam (author order as listed on the arXiv abstract page; affiliations not independently confirmed in this session)
**Publication date:** first posted 2025-11-30 (arXiv v1); current version v3, 2026-05-21
**Venue:** ICML 2026 (PMLR volume 306), accepted paper and poster; also arXiv preprint (cs.SE)
**Paper link:** https://arxiv.org/abs/2512.04111
**Code link:** Reported as open-source (an evaluation toolkit plus a ~450-task dataset) in third-party summaries of the paper, but no specific repository URL could be confirmed in this session
**Project page:** Not available (none found during this session's research)
**Date added:** 2026-12-09

> **A note on sourcing:** this session's direct network access to arxiv.org, the ICML proceedings site, and several third-party paper-mirror sites was blocked by the environment's network policy, so the full PDF could not be opened directly. This summary is built from the paper's abstract and from several independent secondary sources that quote or summarize it (the ICML 2026 poster/session pages, and independent paper-summary sites), cross-checked against each other for consistency on authors, setup, and headline numbers. The paper itself is a freely available, peer-reviewed (ICML 2026) and openly accessible arXiv preprint. The specific numbers below (e.g., the 0.67% / 18.89% / 31.11% pass rates) come from secondary write-ups that were consistent with one another across multiple independent sources, not from this session reading the primary text directly — treat them as well-corroborated but not independently verified, and check the paper directly before citing them precisely.

---

## The problem the paper addresses

Benchmarks for AI coding agents almost always test one of two things: how well an LLM alone can solve a programming problem, or how well a human alone can solve it. CentaurEval's authors argue that this misses an entire category of work that is becoming common in practice: problems that are hard enough, or ambiguous enough, that *neither* a lone human *nor* a lone AI coding agent reliably solves them — but a human and an AI agent working together can. If every benchmark only measures "AI alone" or "human alone," there's no way to find out how much value human involvement actually adds to agentic coding, or where that value comes from.

## Why this problem matters

Coding agents are increasingly deployed as collaborators rather than fully autonomous workers — a developer still reviews, redirects, or corrects the agent's work on real projects. But most evaluation work implicitly treats "human in the loop" as a nuisance to be engineered away, rather than something to measure and design for. Without a way to quantify what humans contribute, it's hard to answer practical questions that matter for building real products: when is a human's intervention worth the cost? What kind of task genuinely needs a person's judgment rather than just more model compute? CentaurEval is pitched as a direct attempt to answer those questions with data rather than assumption.

## What makes the system agentic

The systems being evaluated are tool-using coding agents operating inside a full development environment: they read a task, write and edit code, run it, read test/execution feedback, and iterate — a multi-step loop of planning, acting, and revising, not a single text completion. The paper's own harness ("CentaurEC," reported in secondary summaries) is described as mirroring a real developer workflow — environment setup, task injection, code generation, test feedback, and iterative correction — for the AI side, while human participants work in a standardized, fully-featured cloud IDE (GitHub Codespaces) for the human side. Both the human condition and the AI condition are evaluated as agents acting in an environment, not as one-shot question answering.

## How humans and the AI agent collaborate

According to secondary summaries of the paper, CentaurEval evaluates several distinct conditions that vary *how much* human involvement enters the loop — reportedly including a human-only baseline, a fully autonomous AI condition with no human involvement, a condition where the AI runs mostly autonomously but a human corrects a narrow category of procedural failures, and a full human–AI collaboration condition. This setup lets the authors isolate how much a specific slice of human involvement (as opposed to "a human was present" in general) contributes to success on tasks engineered to need both.

## What role the human plays

In the collaboration condition, the human supplies the problem understanding, requirements interpretation, and strategic direction — reportedly identifying what the actual task requires and spotting defects in the AI's output, including bugs the AI's own self-checks missed — while delegating the mechanical work of writing and modifying code to the agent.

## What role the AI agent plays

The AI agent is the implementer: translating a human-supplied plan or correction into actual code, executing it, and iterating on test/execution feedback. Per secondary summaries, the authors report that the bottleneck on these "collaboration-necessary" tasks tends to sit in requirement engineering and strategic planning rather than in raw coding or algorithmic difficulty — i.e., the AI is often capable of implementing a fix once a human has correctly diagnosed what's wrong, but has more trouble getting there alone.

## How control, initiative, and decisions are shared

Control is split along a reported division of labor: humans hold diagnostic and directional authority (deciding what the real problem is and what "done" should look like), while the AI holds execution authority (writing and running the code). The paper's four-condition design is explicitly built to measure how shifting the boundary of that split — from "AI does everything" toward "AI does everything except what a human corrects" toward full back-and-forth collaboration — changes success rates, which functions as an empirical model of adaptive delegation rather than a fixed division.

## The paper's main idea

The authors' central methodological contribution is the idea of **"Collaboration-Necessary" problems**: tasks deliberately constructed (reportedly ~45 problem templates across three professional tracks — software development, machine learning, and data science — and three difficulty levels) so that a standalone LLM or a standalone human predictably fails them, but a human-AI pair can succeed. This reframes "human-in-the-loop value" from an abstract claim into something with a concrete, measurable yardstick: performance on tasks built specifically to require both parties.

## How the approach works

Per secondary summaries, the benchmark has a human side and an AI side that mirror each other. On the AI side, the authors release a reproducible toolkit — reportedly around 450 manually curated task instances — that runs multiple LLMs through the same agentic coding loop (environment setup, code generation, execution, feedback, correction) without human involvement, or with a scripted stand-in for limited human correction. On the human side, real participants work through the same problem templates inside a standardized cloud IDE (GitHub Codespaces) with a modern coding-assistant setup, under the different intervention conditions, so that human-only, AI-only, and human-AI-collaboration performance can be compared on matched tasks.

## Human study or evaluation design

The human evaluation is reported as a controlled study with **45 participants** (described in secondary summaries as expert users) who completed collaboration-necessary coding tasks under the paper's different intervention conditions, with their task outcomes compared directly against 5 different LLMs run through the same or an equivalent agentic pipeline. This is a genuine human-subjects study component layered onto an automated benchmark, not a simulated-user evaluation.

## Participants and study setting

Per secondary summaries: **45 real human participants**, described as expert-level users, completing tasks in a standardized cloud development environment (GitHub Codespaces with a VS Code–based setup). This session could not confirm further participant demographics (e.g., professional background, recruitment method, compensation) from the primary text.

## Experiments or benchmarks

Two linked evaluations: (1) an automated benchmark run across 5 LLMs on the ~450-task toolkit, measuring how well AI agents do alone and under limited correction; and (2) the 45-participant human study on the same collaboration-necessary problem templates, measuring human-alone and human-AI-collaboration performance. The pairing of a reusable automated benchmark with a live human study on matched tasks is itself a notable part of the paper's contribution.

## Main results

Reported pass rates, per multiple independent secondary summaries of the paper's results, are approximately: standalone LLMs ≈ 0.67% success; humans working alone ≈ 18.89% success; human-AI collaboration ≈ 31.11% success on the collaboration-necessary tasks. Secondary summaries also report that unaided human performance drops sharply as task difficulty increases, while the collaborative condition's performance degrades more gradually — consistent with the idea that pairing compensates for weaknesses on both sides. These are the authors' demonstrated experimental results as relayed through secondary sources, not figures this session verified against the primary PDF.

## Effects on human performance, trust, workload, safety, or decision quality

The paper's primary human-related outcome is **task success/decision quality**: how much a specific form of human involvement (diagnosis, correction, direction) raises the probability of solving an otherwise-unsolvable task, compared to either party acting alone. One secondary summary also mentions a reported correlation between how much a participant trusted the AI's generated code and how much they trusted the AI's accompanying explanations — suggestive of a trust-calibration finding — but this session could not confirm the details, measurement instrument, or statistical strength of that result from the primary text, so it should be treated as a preliminary, unverified pointer rather than a confirmed finding.

## What is genuinely new

The clearest new contribution, by the authors' own apparent framing (as relayed in secondary sources), is the "Collaboration-Necessary" task design itself — a way of constructing benchmark problems that structurally require both human and AI contributions, rather than measuring "humans helped a bit" on tasks either side could plausibly solve alone. Pairing this with a real, matched human study (45 participants) rather than only a simulated-user proxy, and open-sourcing the evaluation toolkit, is a genuine methodological step forward for measuring human-in-the-loop value in agentic coding specifically.

## Limitations and open questions

This session's biggest limitation is evidentiary: without direct access to the primary PDF, the exact definitions of the paper's intervention conditions, its statistical tests, its participant recruitment and expertise criteria, and its full discussion of limitations could not be confirmed — only reconstructed, consistently, from multiple secondary sources. On the paper's own apparent terms (per those sources): the task templates and participant pool are purpose-built for this benchmark, so it's an open question how well the "collaboration-necessary" framing generalizes to the messier, less-templated problems of real production codebases; and the reported trust-related finding in particular needs verification against the primary text before it should be treated as established.

## Practical implications

For teams building or buying agentic coding tools, the practical takeaway (as relayed through secondary sources) is that the biggest lever for making human-AI coding collaboration work well may not be making the AI better at writing code in isolation, but better at consuming a human's diagnosis and direction — and conversely, that tooling which helps a human quickly identify *what's actually wrong* (requirements, intent, root cause) may matter more for these hard tasks than tooling that only speeds up code generation.

## Why you should care

As coding agents get folded into everyday development workflows, the open question stops being "can the AI do it alone?" and becomes "what's the right division of labor, and how much does the human side actually add?" CentaurEval is a direct, benchmark-plus-human-study attempt to put a number on that — and its headline result, that collaboration nearly doubles the success rate on tasks engineered to need both sides, is a concrete data point for anyone deciding how much human oversight and correction capacity to build into a coding-agent product, even though (per this session's sourcing caveats above) the precise figures should be checked against the primary paper before being quoted as final.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"CentaurEval: Benchmarking Human-in-the-Loop Value in Agentic Coding"** (arXiv 2512.04111; ICML 2026) — **Selected.** Human–AI collaboration relevance 5/5 (the entire benchmark is designed around measuring adaptive delegation and the value of human intervention at multiple levels, directly on this project's priority topics). Strength of real human evaluation 5/5 (45 real participants in a controlled study, directly compared against 5 LLMs on matched tasks — not a simulated-user proxy). Agentic AI relevance 5/5 (full agentic coding loop: environment setup, code generation, execution, test feedback, iterative correction, for both the AI and human conditions). Methodological quality 5/5 (peer-reviewed at ICML 2026; purpose-built "collaboration-necessary" task design; paired automated benchmark + human study; open-sourced toolkit). Practical relevance 4/5 (directly informs how much and what kind of human oversight to build into coding-agent products). Recency 1/3 (first posted Nov 2025, most recent revision May 2026 — not within the last 30 days, though its ICML 2026 acceptance keeps it current in the field's attention). Selected despite the recency penalty because it scores at or near the maximum on every other dimension, decisively ahead of all other candidates found this run.
2. **"Supporting Researcher Control in AI-Assisted Social Media Analysis: A Mixed-Methods Study of AI4OSN"** (arXiv 2611.22006, Nov 2026) — Rejected. Real 18-participant user study with good methodological quality (reported SUS ≈ 79.7) and a genuine human-oversight angle (researchers retain interpretive control over AI-suggested labels), but the AI4OSN system reads as an LLM-assisted annotation/analysis tool rather than a clearly multi-step, autonomously-acting agent — a weaker fit on agentic AI relevance (≈3/5) than CentaurEval's full agentic coding loop.
3. **"When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction"** (arXiv 2612.07780, Dec 2026) — Rejected. Strong agentic relevance (computer-use agents performing multi-step GUI actions) and a genuine 3-week, 8-participant diary study with blind screen-reader users, but it functions mainly as an agent-capability benchmark run offline on commands collected from the diary study, rather than a live human–agent collaboration evaluation; it also builds directly on the same diary study and OLLA prototype as "Are We There Yet? Assessing Computer-Use Agents for Blind Users' Accessible Interaction with Desktop Applications," already present in this repository's table from an earlier run, making it too close to a near-duplicate to prefer over a clearly distinct paper.
4. **"We Ran a Research Sprint With AI. The AI Worked. The Research Didn't"** (arXiv 2611.03946, Nov 2026) — Rejected. A real 12-participant pilot with a genuine human–AI collaboration angle (naming "consumption bottleneck" and "AI-induced silo" failure modes and proposing a Human-AI-Human model), but the authors themselves frame it as a small, non-replicated pilot with no independent scoring of output quality, and the "agentic" component (one autonomous paper-writing pipeline) is a secondary part of the design rather than the paper's main object of study — weaker on methodological quality (≈2/5) and agentic AI relevance (≈3/5) than CentaurEval.
5. **"Open Challenges and Opportunities in Human-Agent Systems"** (arXiv 2611.14846, Nov 2026, AAMAS Community Agentic AI Report) — Rejected. Squarely on-topic for human-agent collaboration (5/5 relevance) but it is a position/survey report of open challenges, not an empirical study and not a specific new method for supporting oversight, delegation, or control — it does not include a real human-subjects evaluation, which this project's rules treat as disqualifying unless the paper makes a major, concrete methodological contribution to supporting human oversight or shared control; a general challenges survey does not clear that bar the way CentaurEval's benchmark design does.

The selected paper was chosen because it is the only candidate combining (a) a genuine real-human-subjects study directly compared against AI-alone and human-alone baselines, (b) a clearly agentic, multi-step, tool-using coding system on both sides of the comparison, (c) peer-reviewed methodological rigor (ICML 2026), and (d) a purpose-built task design — "Collaboration-Necessary" problems — that operationalizes exactly the kind of adaptive-delegation, calibrated-reliance questions this project prioritizes. Its main weakness is recency (it is not within the last 30 days), which is disclosed transparently above and was outweighed by its clear lead on every other scoring dimension.
