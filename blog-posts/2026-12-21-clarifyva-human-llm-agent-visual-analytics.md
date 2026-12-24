# Should Your AI Data Analyst Interrupt You? Teaching Agents to Ask Only When It's Worth It

**Paper title:** ClarifyVA: Uncertainty-Aware Proactive Clarification for Human-LLM Agent Collaborative Visual Analytics
**Authors:** Yuheng Zhao, Xinhang Xie, Yicheng Gao, Tongyu Wu, Jielin Feng, Yu Zhang, Siming Chen (affiliations not independently confirmed from the sources used in this session)
**Publication date:** 2026-12-21 (arXiv v1, cs.HC)
**Venue:** Accepted to the IEEE PacificVis 2027 TVCG Journal Track (per the paper's own listing; not independently cross-checked against the conference program)
**Paper link:** https://arxiv.org/abs/2612.34785
**Code link:** Not available (no repository found during this session's research)
**Project page:** Not available
**Date added:** 2026-12-24

> **A note on sourcing:** this session's network policy blocked direct access to arxiv.org and to every mirror tried (alphaxiv.org, huggingface.co), so the primary PDF could not be opened directly in this session. This summary is built from multiple independent secondary sources — arXiv's own abstract/HTML text as surfaced through search, and third-party paper-indexing sites that quote the abstract, method, and results — cross-checked against each other for consistency. The paper itself is a freely available arXiv preprint (open access). The core claims below (the decision-theoretic clarification policy, the benchmark comparison, and the 16-person user study with its workload/trust/alignment findings) were consistent across the independent sources checked. Exact statistics beyond the ones quoted here were not independently verified against the primary PDF, so treat fine-grained numbers with appropriate caution and check the paper directly before citing them.

---

## The problem the paper addresses

Imagine asking a data analyst to "show me how sales changed last quarter." A human colleague would probably ask a follow-up — changed compared to what, broken down by region or by product? — before diving in. Today's AI data-analysis agents usually don't. They take the request, guess at what you meant, and charge ahead through multiple steps of querying and chart-building. Sometimes the guess is fine. Sometimes it is confidently wrong, and you only find out after the agent has already produced a polished-looking but misguided analysis.

The naive fix — have the agent ask a clarifying question before every step — creates a different problem: constant interruptions that make the tool more annoying to use than just doing the analysis yourself. ClarifyVA is about finding the middle ground: an agent that asks only when a question is actually worth the interruption.

## Why this problem matters

Agentic AI tools are increasingly being asked to do open-ended, multi-step analytical work — not just answer one question, but plan and carry out a sequence of data operations. The more autonomy these systems have, the more their early, often ambiguous, misreadings of what a person wants can compound into wasted effort or wrong conclusions. Getting the "when to interrupt" decision right is a small-sounding design choice with large consequences for whether people trust, and actually want to keep using, an AI collaborator.

## What makes the system agentic

ClarifyVA's agent is not a single-turn chatbot. Given an analytical request, it forms an internal plan for how to carry out the analysis (what data to query, how to transform it, what to visualize), and then executes that plan step by step using tools — the hallmarks of agentic behavior: a goal, multi-step planning, and action beyond producing one block of text. What is distinctive here is that the agent also maintains and updates a belief about which analysis plan the human actually wants, and can choose, as one of its available actions, to pause and ask a clarifying question instead of proceeding.

## How humans and the AI agent collaborate

A person states an analytical goal in natural language. The agent interprets it, but instead of silently committing to one interpretation, it tracks its own uncertainty about what the person meant. When that uncertainty is high enough — and resolving it is cheap enough relative to the risk of guessing wrong — the agent interrupts with a targeted question. The person answers (or doesn't), the agent updates its plan accordingly, and the back-and-forth continues until the agent executes the analysis.

## What role the human plays

The human is the source of intent and the final arbiter of correctness. They issue the original request, respond to the agent's clarifying questions when asked, and — in the case studies — carry out open-ended, realistic analysis tasks using the tool, judging along the way whether the agent's questions and outputs make sense.

## What role the AI agent plays

The agent plans and executes the visual-analytics workflow, but it also runs a continuous internal cost-benefit calculation: for each point where it could ask a question, it estimates how much asking would reduce its risk of pursuing the wrong plan ("plan-mismatch risk"), weighs that against the cost of interrupting the person, and only asks when the trade-off favors it.

## How control, initiative, and decisions are shared

This is a mixed-initiative design. The agent holds the initiative by default and drives the analysis forward autonomously, but control shifts to the human at specific, agent-chosen moments — when the agent's own uncertainty crosses a threshold it decides is worth a human's attention. The human never has to proactively steer the agent; instead, the agent decides when it needs the human's input and hands the floor over briefly before resuming.

## The paper's main idea

Clarification should be treated as a decision problem, not a reflex. The authors frame it with an "expected value of clarification" (EVC): roughly, how much a given question is expected to reduce the agent's uncertainty about the correct analysis plan, measured against how disruptive it is to ask. The agent only asks when the expected value clears that bar; otherwise it proceeds on its best current guess.

## How the approach works

The agent keeps a running belief over possible interpretations of the user's analytical intent (the "analysis plan"). As it processes the request and the data, it identifies points of ambiguity, estimates the expected value of asking about each one, and compares that to an interaction-cost term that penalizes unnecessary interruptions. If a question clears that bar, the agent asks it directly and plainly (e.g., about what a particular comparison should mean, or which variable the person actually cares about); the answer is used to update its belief, which can change its subsequent plan. According to the authors, both the expected-value question selection and the belief-updating mechanism each contributed independently to the system's performance in their ablations, and turning up the "interaction cost" setting made the agent ask fewer questions, at a cost to overall quality — showing the cost/benefit knob behaves as intended.

## Human study or evaluation design

The authors report a three-part evaluation: (1) a technical benchmark comparison against baseline clarification strategies, (2) open-ended expert case studies, and (3) a controlled, within-subjects user study comparing ClarifyVA against a baseline system.

## Participants and study setting

For the user study: 16 participants (9 women, 7 men; ages 19–27), described as undergraduate or postgraduate students, took part in a within-subjects lab comparison between ClarifyVA and a baseline visual-analytics agent. Separately, the paper describes case studies with domain analysts carrying out open-ended tasks, though the paper's precise description of who these analysts were was not independently confirmed in this session.

## Experiments or benchmarks

The technical evaluation used a benchmark derived from DABench (a data-analysis benchmark) with 211 task instances, comparing ClarifyVA's outcome accuracy against several baseline clarification strategies, including one described as "Self-Initiated Clarify."

## Main results

On the 211-instance benchmark, ClarifyVA reportedly reached 0.697 outcome accuracy versus 0.602 for the strongest baseline tested (Self-Initiated Clarify) — an improvement the authors attribute to asking better-targeted questions rather than simply asking more often. In the user study, participants rated ClarifyVA higher than the baseline on perceived alignment with their intent and on perceived task performance, and reported significantly lower workload (aggregating several post-task questionnaire items).

## Effects on human performance, trust, workload, safety, or decision quality

According to the paper's own abstract, the system increased participants' perceived alignment with the agent's output and their trust in it, while reducing perceived workload, relative to the baseline. These are self-reported measures from a 16-person lab study rather than large-scale or long-term outcomes, and the underlying trust questionnaire details were not confirmed beyond the abstract-level claim in the sources available to this session.

## What is genuinely new

*Authors' claim:* a decision-theoretic, uncertainty-aware policy for deciding not just how to phrase a clarifying question but whether to ask one at all, based on an explicit expected-value calculation balanced against interruption cost — applied specifically to agentic visual analytics.
*Demonstrated in the paper (per available sources):* a working prototype, a benchmark comparison showing an accuracy gain over a reactive clarification baseline, and a small controlled user study showing self-reported gains in perceived alignment, trust, and workload relative to a baseline agent.
*Our interpretation:* this is a concrete instance of "calibrated initiative-taking" — rather than a fixed rule (always ask / never ask / ask when confidence < X%), the system explicitly prices the cost of interrupting a human against the expected benefit, which is a pattern likely to generalize well beyond visual analytics to other agentic tools that must decide when to seek human input.

## Limitations and open questions

The user study sample is small (N=16) and composed of students rather than, e.g., professional data analysts under real workplace pressure and deadlines — the practical case-study participants may be closer to domain experts, but their number and background were not clearly established from the sources used here. All human-facing outcomes (alignment, trust, workload) are self-reported via questionnaires rather than measured through objective downstream decision quality. The benchmark's 211 instances come from a single derived dataset (DABench), so it's unclear how well the accuracy gains generalize to other analytical domains or data types. This session could not verify the code or data availability, exact statistical tests, or effect sizes directly from the PDF.

## Practical implications

For builders of AI-assisted data-analysis and other agentic tools, the paper offers a reusable design pattern: instead of hard-coding when an agent should ask for help, model the expected value of asking against an explicit interruption cost, and let that trade-off — rather than a fixed confidence threshold — decide when the agent takes the initiative to request human input. If the reported effects hold up with larger and more diverse samples, this kind of calibrated proactive clarification could reduce the common trade-off between "annoyingly chatty" and "silently wrong" AI assistants.

## Why you should care

If you've ever had an AI tool either pepper you with unnecessary questions or barrel ahead with a wrong assumption, this paper is directly about that tension — and it proposes, and tests at small scale, a principled way for an agent to decide which of those two failure modes to risk in any given moment.
