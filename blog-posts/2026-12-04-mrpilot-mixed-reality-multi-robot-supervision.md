# One Person, Many Robots: Can Mixed Reality Help You Actually Watch — and Fix — an AI-Run Robot Team?

**Paper title:** MRPilot: Supervising and Intervening LLM-Based Multi-Robot Teams through Mixed Reality
**Authors:** Xiaoran Yang, Xun Qian, Yang Zhan, Nathan Tran, Ziyi Liu, Qiao Jin
**Publication date:** 2026-10-05 (arXiv v1)
**Venue:** arXiv preprint (cs.HC, cross-listed cs.RO); no peer-reviewed venue confirmed
**Paper link:** https://arxiv.org/abs/2610.07477
**Code link:** Not available (no public repository found during this session's research)
**Project page:** Not available (none found during this session's research)
**Date added:** 2026-12-04

> **A note on sourcing:** this session's direct network access to arxiv.org and related mirrors (ar5iv, alphaXiv, ResearchGate) was blocked by the environment's network policy, so the full PDF could not be opened directly. This summary is built from the paper's abstract and HTML excerpts as they surfaced across several independent web searches, cross-checked against each other for consistency on title, author list, submission date, and core claims. The paper itself is a freely available, open-access arXiv preprint (HTML and PDF both openly accessible at the link above). Specific numeric results (exact score values, p-values, percentage changes) could not be confirmed from the excerpts available and are reported qualitatively, as the authors describe them, rather than with precise figures. Please check the arXiv preprint directly before citing specific numbers.

---

## The problem the paper addresses

Large language models have made it possible to tell a team of robots what to do in plain English — "clear the table, then load the dishwasher" — instead of writing code for each robot. But once an LLM is translating that instruction into a plan, assigning tasks to specific robots, and coordinating how they work together, a human supervisor is left with a hard problem: how do you actually see what the robots are about to do, catch a mistake before it happens, and step in to fix just the part that's wrong — without having to micromanage every robot's every move? The paper argues that today's typical interface for this (a text chat window where you type instructions to the LLM) makes it very hard to inspect or correct what the AI decided, especially once several robots are moving at once.

## Why this problem matters

As robot teams move from single-robot demos into real homes, warehouses, and workplaces, it won't be practical to have one dedicated human watching each individual robot. The realistic future is one person overseeing a small fleet of AI-coordinated robots at once. If that person can't tell, at a glance, what each robot is planning to do and why, they either have to trust the AI blindly (risky) or constantly interrupt and re-explain everything (exhausting and defeats the purpose of automation). Getting the supervision interface right is a prerequisite for ever trusting these systems with real, physical tasks around people.

## What makes the system agentic

The system behind the interface is unambiguously agentic: an LLM takes a natural-language goal, interprets it into concrete sub-tasks, assigns those sub-tasks to specific robots in a heterogeneous multi-robot team, and coordinates their execution over multiple steps in a physical (virtual-reality-simulated) environment. This is multi-step planning and delegated, tool-like action across several embodied agents — not a single text reply — and the paper evaluates it specifically as an acting, task-executing system, not as a chatbot.

## How humans and the AI agent collaborate

The collaboration happens in real time, during execution, not just before or after. The LLM-driven planner proposes an interpretation of the goal and a plan for each robot; the human, wearing a mixed-reality headset, watches the plan and the robots' live execution and can pause, inspect, and correct specific parts of the plan without having to retype or renegotiate the whole instruction. It's a continuous supervise → notice-a-problem → intervene → resume loop rather than a one-shot approval.

## What role the human plays

The human is the **supervisor and corrector**. Their job is to monitor what the robot team is doing (both up close, in a "situated" view, and from a broader "overview" view of the whole scene), judge whether the AI's interpretation and task assignment look right, and intervene — adjusting a specific robot's task or assignment — when something looks off, rather than having to supervise by reading a stream of chat text.

## What role the AI agent plays

The AI does the heavy lifting of turning natural language into action: interpreting the goal, deciding how to divide labor across a heterogeneous set of robots, and continuously executing and adjusting the plan as the task proceeds. It also has to expose its own reasoning and commitments in a form a human can actually inspect mid-execution, which the system supports by representing plans and task states as structured, shared "commitments" rather than hiding them inside opaque chat turns.

## How control, initiative, and decisions are shared

Initiative mostly starts with the human's natural-language goal, but execution-level decisions (which robot does what, in what order) are made by the AI. Control is shared through the shared "commitment" representation: both the synchronized situated view (what's happening right where a robot is) and the overview view (the whole team's state) show the same underlying plan, so the human can intervene at whichever level of granularity the problem calls for — correcting one robot's task without having to re-plan the whole team — while the AI continues to handle everything the human doesn't touch.

## The paper's main idea

The authors' core idea is that the bottleneck in human oversight of LLM-coordinated robot teams isn't the LLM's planning ability — it's the **interface** for inspecting and correcting that plan. Their proposed fix, MRPilot, is a mixed-reality system built around four stages of supervision and intervention, which displays the robot team's plans and execution state as shared, structured "commitments" synchronized across a situated, in-scene view and a bird's-eye overview view, so a single operator can move fluidly between watching the big picture and fixing a specific detail.

## How the approach works

MRPilot sits between the user and an LLM-based multi-robot planning/execution system. As the LLM interprets a natural-language instruction and assigns sub-tasks to different robots, MRPilot renders those plans and the robots' live execution states as structured commitments the human can see directly in mixed reality — both close up, next to the robot actually doing the work, and from an overview that shows the whole team at once, kept in sync with each other. The system is organized into four stages of supervision (the paper's excerpts describe inspecting the AI's task interpretation, the robot assignment, and the ongoing execution, with the ability to intervene at each stage) so a human doesn't have to fall back on a conversational chat window to question or correct what the AI decided.

## Human study or evaluation design

The paper includes **two real studies with human participants**. First, a **formative study with 12 non-expert users** helped the authors identify what people actually struggle with when supervising LLM-coordinated robot teams, and shaped MRPilot's four-stage design. Second, the **main evaluation was a within-subjects study with 20 participants**, each of whom used both MRPilot and a conventional LLM chat-based interface (built on the same underlying planner and robot capabilities, so only the interface differed) to supervise a simulated multi-robot team.

## Participants and study setting

Both studies used real human participants (12 in the formative study, 20 in the main evaluation; the excerpts available describe them as non-expert users, not robotics specialists). The setting was a **virtual-reality-simulated home environment**, not real physical robots and not a lab task with simulated/synthetic personas — participants directly operated the supervision interface themselves.

## Experiments or benchmarks

There is no public benchmark or shared dataset here; the "experiment" is the controlled, within-subjects comparison described above: the same 20 people used MRPilot and the conventional chat baseline (order presumably counterbalanced, though the exact counterbalancing details weren't confirmed in available excerpts) on equivalent multi-robot supervision tasks in the simulated home, with outcomes measured via standard HCI instruments — the excerpts specifically mention Raw NASA-TLX (workload) and SART (situation awareness).

## Main results

According to the authors, as reported in the available excerpts: compared with the conventional LLM chat interface, MRPilot produced **significantly lower workload** (reportedly across all six Raw-TLX subscales), **higher situational awareness**, **higher trust**, and **higher perceived control**, and it also **reduced task completion time**. The exact numeric values, effect sizes, and statistical tests could not be independently confirmed from the excerpts available in this session, so treat these as the authors' reported findings rather than verified statistics — check the paper directly for the precise numbers.

## Effects on human performance, trust, workload, safety, or decision quality

This is the heart of what the paper actually measures, and it's measured with real participants, not simulated: subjective **workload** went down, **situational awareness** went up, and self-reported **trust** and **perceived control** both went up, when supervising the robot team through MRPilot instead of a conventional chat interface. **Task completion time** was also reportedly shorter with MRPilot. These are the authors' demonstrated experimental results from the 20-participant within-subjects study, not merely claims about what the system should do in theory.

## What is genuinely new

The clear, demonstrated contribution is the controlled comparison itself: showing, with a real within-subjects user study, that representing an LLM-coordinated robot team's plans as a structured, dual-view (situated + overview) mixed-reality representation measurably improves how well a single human can supervise and intervene in that team, relative to the default chat-based way of talking to an LLM agent system. The four-stage supervision/intervention structure and the "shared structured commitments" representation are the specific design ideas the paper credits for this improvement.

## Limitations and open questions

The evaluation took place in a **virtual-reality simulation of a home**, not with real physical robots, so it's an open question how well the workload, trust, and control benefits would transfer to real hardware with real-world uncertainty (sensor noise, physical failures, latency). The sample (20 participants for the main study, 12 for the formative study) is a typical size for an HCI lab study but modest for drawing strong general conclusions, and participants were non-experts, so results for professional robot operators remain untested. It's also unclear from available excerpts how MRPilot's benefits scale as the number of robots grows well beyond what was tested, or how it performs when the AI's plan is subtly wrong in ways that are hard to notice even with better visualization.

## Practical implications

For anyone building interfaces to supervise LLM-driven multi-robot or multi-agent systems — not just in robotics, but any setting where one person oversees several AI-driven processes at once — the practical takeaway is that **how** you show the AI's plan matters as much as how good the plan is. A shared, structured representation that can be viewed at different levels of granularity (zoomed-in detail vs. whole-system overview) appears to meaningfully reduce the supervisor's workload and increase their sense of control, compared to just reading the AI's reasoning as chat text.

## Why you should care

This paper is a concrete, human-tested answer to a question that will only get more pressing as agentic AI systems multiply: once an AI is coordinating several moving parts at once, on your behalf, how do you actually stay meaningfully in the loop without being overwhelmed? MRPilot doesn't claim robots or LLMs are now safe to leave fully unsupervised — it claims, and tests with real people, that the *interface* for supervision is itself a lever that measurably changes how well humans can actually do that job.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"MRPilot: Supervising and Intervening LLM-Based Multi-Robot Teams through Mixed Reality"** (arXiv 2610.07477, Oct 5 2026) — **Selected.** Human–AI collaboration relevance 5/5 (real-time human oversight, intervention, and shared control over an LLM-coordinated robot team — exactly this project's core interest). Strength of real human evaluation 4/5 (12-participant formative study plus a controlled, within-subjects, 20-participant evaluation against a matched baseline — real participants, not simulated personas). Agentic AI relevance 5/5 (LLM interprets goals, plans, assigns tasks across heterogeneous robots, executes multi-step over time). Methodological quality 4/5 (within-subjects design, standard instruments — NASA-TLX, SART — matched baseline holding the underlying planner/capabilities constant). Practical relevance 4/5 (directly addresses the realistic near-future scenario of one operator overseeing several AI-driven robots). Recency 2/3 (about 60 days old at time of selection; outside the strict 30-day window, but the most recent paper found that clears both minimum thresholds).
2. **"Is That Clear? The Impacts of Clarifying Questions on Human-LLM Interaction"** (arXiv 2611.01087, ~Nov 2026) — Rejected. Strong real human study (n=180, controlled experiment), but the system is a single-turn conversational recommender that asks clarifying questions, not a multi-step, tool-using, acting agent. Agentic AI relevance assessed below the required 3/5 threshold.
3. **"What to Delegate, What to Preserve: Human Preferences for Agentic AI Across Everyday Life and Work"** (arXiv 2611.09730, Nov 2026) — Rejected. Real human respondents (a survey across 45 scenarios/9 life domains), but no actual agent system is built, deployed, or evaluated — it measures stated preferences about hypothetical future delegation. Fails the "evaluated as an agent" criterion.
4. **"Collaborative AI agents uncover compact symbolic patterns in human behaviour" (HUME)** (arXiv 2612.01742, Dec 2026) — Rejected. Clearly agentic (a multi-agent equation-discovery system), but the human role is limited to a "human-machine scientific validator" checking candidate equations — closer to expert annotation/validation than to sustained, in-the-loop human-AI collaboration toward a shared task. Human–AI collaboration relevance assessed below the required 4/5 threshold.
5. **"Supervise, Intervene, Improve: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators"** (arXiv 2612.02316, Dec 2026) — Rejected despite an excellent human-oversight study (three within-subjects studies, 72 participants total). The robots run fixed Action Chunking Transformer policies with no LLM component described in available excerpts, so it fails this project's core "LLM is a central component" requirement.
6. **"We Ran a Research Sprint With AI. The AI Worked. The Research Didn't"** (arXiv 2611.03946, Nov 2026) — Rejected. Raises a genuinely interesting human-AI collaboration-failure argument (personal AI tools creating "research silos"), but the evidence is a single, short (100-minute), explicitly "mechanism-generating rather than conclusive" pilot with 12 researchers, and available excerpts don't establish that the AI tools involved were multi-step, tool-using agents rather than personal writing/analysis assistants. Weak on both methodological quality and confirmed agentic status.
7. **"From Questions to Decisions: Benchmarking How LLM Agents Acquire Decision-Relevant Information from Human Beings"** (arXiv 2611.13015, Nov 2026) — Excluded as a **duplicate**: already present in this repository's paper table from an earlier run.
8. **"Trustworthy AI Teammates for Software Engineering: A Research Agenda for Lifecycle Context, Explainability, and Agentic Collaboration"** (arXiv 2611.21624, Nov 2026) — Rejected. A research-agenda/position paper rather than a system paper with an evaluation; available excerpts did not show any empirical human study.

MRPilot was selected over the alternatives because it is the only candidate that combines a clearly agentic, LLM-based multi-step system with a genuine, controlled, real-participant evaluation (not a survey, not validation-only, not simulated) of a human-AI collaboration mechanism — real-time supervision and intervention — that sits squarely within this project's priority topics (human oversight of autonomous agents, shared control, mixed-initiative interaction). Its only shortcoming relative to the ideal is recency (about 60 days old rather than within 30 days); no paper found in the stricter recency window cleared both the agentic-AI and human-AI-collaboration minimum thresholds without being a duplicate of an existing table entry.
