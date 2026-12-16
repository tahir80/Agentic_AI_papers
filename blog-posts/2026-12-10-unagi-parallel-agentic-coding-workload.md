**Paper title:** UNAGI: An Operational Framework for Measuring Developer Performance in Agentic Coding
**Authors:** Alexandra Savelieva, Dimitra Emmanouilidou, Billy Dickson, Ivan Tashev (Savelieva and Emmanouilidou's Microsoft Research profile pages confirm Microsoft Research affiliations; full affiliations for all four authors are not independently confirmed from the sources used)
**Publication date:** 2026-12-10 (arXiv v1, cs.SE)
**Venue / status:** arXiv preprint, cs.SE (peer-reviewed venue not confirmed)
**Paper link:** https://arxiv.org/abs/2612.16094
**Code link:** Not available
**Project page:** Not available
**Date added:** 2026-12-16

> Note on sourcing: this session could not fetch the arXiv PDF directly (the environment's network policy blocks direct access to arxiv.org and most third-party mirrors). The summary below is built from the paper's own abstract text and figures as reproduced in search-engine snippets and secondary write-ups of the paper. Specific numbers are marked as coming from those secondary sources and should be checked against the full paper before being treated as final.

---

# How Many AI Coding Agents Can One Developer Actually Handle at Once?

## The problem the paper addresses

AI coding agents can now work mostly on their own: you describe a task, and the agent plans it out, writes the code, and runs it. Because each agent mostly runs itself, a developer doesn't have to babysit just one — they can kick off several at the same time and check in on each periodically, like a cook running several pots on a stove. The obvious question is: how many pots can one cook actually handle before food starts burning?

The paper argues that nobody has measured this properly. Most evaluations of "agentic coding" grade the code the agent produced — did the tests pass, was the diff good — but say nothing about the human half of the system: how well a developer can specify what they want, split attention across several running agents, and catch problems before they pile up.

## Why this problem matters

If a company tells its engineers "feel free to run five agents at once," that advice is only as good as the evidence behind it. Run too few sessions and you leave productivity on the table; run too many and quality may quietly slip while the developer feels busy but is actually just skimming. Getting this number right — or at least having a way to measure it for a given person, task, and tool — matters for how teams set expectations, design agent-management interfaces, and decide whether "more agents" is actually "more work done."

## What makes the system agentic

The subject of the study is a fleet of LLM-based coding agents, each one assigned a short, self-contained coding task that it works through with multiple steps — reading the task, writing code, and having that code automatically checked against acceptance tests, rather than the agent just producing one chat reply. The developer in the study isn't writing the code themselves; they are directing, delegating to, and periodically checking on several of these autonomous agent sessions running in parallel. That multi-step, tool-verified, multi-session setup is what makes this an agentic system rather than a single chatbot exchange.

## How humans and the AI agent collaborate

This is fundamentally a supervisory relationship, not a turn-by-turn conversation. The developer decides how many agent sessions to run side by side, delegates a task to each one, lets each agent work autonomously within its block, and then has to monitor, switch between, and keep track of several sessions at once — noticing when one needs attention, has gone off track, or has finished.

## What role the human plays

The human is the dispatcher and supervisor: they choose their own level of parallelism, divide attention across the running sessions, and — crucially for the study — report on themselves afterward. After each block of parallel sessions, participants filled in a short self-assessment (on a roughly 1–10 scale) rating things like how much control they felt they had and how often they "lost track" of a session.

## What role the AI agent plays

Each agent session works autonomously on its assigned short coding task for the duration of a block. Its output is scored automatically and objectively: the system only credits a step as complete if the resulting program passes all of that step's acceptance tests. The agents themselves don't negotiate with each other or with the human mid-task — they just execute, while the human's attention is the scarce, shared resource being spent across several of them.

## How control, initiative, and decisions are shared

Autonomy during a task block sits almost entirely with the agents — the human doesn't approve each step. The human's control lever is at a higher level: deciding, going in, how many sessions to run concurrently, and then exercising attention and intervention across that set as blocks unfold. It's supervisory control (in the classic human-factors sense) applied to a fleet of autonomous coding agents, rather than mixed-initiative turn-taking within a single task.

## The paper's main idea

The authors' central claim is that "how much a developer can sustainably delegate" and "how much work actually gets done in a short burst" are two different quantities, and that people are not very good at estimating the first one for themselves. Their tool, called UNAGI, is built to measure both at once — how a person believes they're doing, and what they're objectively producing — across different levels of parallel delegation, so the two can be compared directly instead of assumed to track each other.

## How the approach works

UNAGI pairs a measurement methodology with configurable experimentation tooling: a desktop interface for participants, a local Python service running the experiment logic, and a SQLite database logging everything. In the demonstration study, the number of agent sessions a developer runs in parallel is varied as the experimental condition. After each block at a given parallelism level, two kinds of data are collected: (1) an objective score, based on how many of the short, acceptance-test-checked coding steps were verifiably completed, and (2) a self-report questionnaire, where the developer rates things like their sense of control and how often they lost track of what a given session was doing.

## Human study or evaluation design

The authors ran what they describe as a first, demonstration application of UNAGI: a controlled, within-subjects-style experiment in which each of 24 participants worked through blocks of short coding tasks at varying numbers of simultaneous agent sessions, self-reporting their experience after each block.

## Participants and study setting

**24 real developers** took part — this is a genuine human-subject study, not a simulation or an LLM-judge stand-in. The setting is a controlled, lab-style experiment using the authors' own UNAGI tooling, with short, "game-like" coding tasks scored by automated acceptance tests — not a live, real-world production deployment. Demographic details about the participants (experience level, job role, recruitment method) were not available from the sources used for this summary.

## Experiments or benchmarks

There is no public, pre-existing benchmark reused here. The tasks, the parallel-session manipulation, and the self-report instrument are all custom to this paper's own UNAGI tooling, introduced specifically for this study. No public dataset release was confirmed in the sources used.

## Main results

According to the paper's abstract and secondary coverage of it:
- Self-reported "sustainable" concurrency limits varied enormously between developers — some said they could only handle one session at a time, others said ten or more.
- For most participants, their *actual best objective performance* occurred at a higher number of parallel sessions than the number they had self-reported as their sustainable limit — in other words, people tended to underestimate how many sessions they could productively run.
- Feelings of "losing track" of a session rose steadily as more sessions were added, even after participants' subjective sense of workload had already leveled off — a pattern the authors relate to multiple-resource theory (the idea that parallel tasks compete for the same limited pools of attention, reading, and reasoning capacity).
- One secondary source reports specific self-report numbers: a "lost track" rating rising from about 1.29 (at one session) to about 5.38 (at ten sessions), and a "control" rating falling from about 6.50 to about 4.46 over the same range, with a median self-reported overload onset around four concurrent sessions — a figure the authors reportedly connect to classic estimates of working-memory capacity (roughly four "chunks"). **These specific figures come from third-party summaries, not a verified read of the paper's own tables, and should be treated as provisional.**

## Effects on human performance, trust, workload, safety, or decision quality

The headline human-related result is a mismatch: developers' self-reported comfort limit for how many agents they could sustainably manage was, for most participants, *lower* than the number of parallel sessions at which they actually did their best objectively-scored work. At the same time, a subjective cost — losing track of what a session is doing — kept climbing with more parallel sessions, even past the point where people reported feeling fully loaded. The authors are explicit that this is not the same as showing people can safely work this way indefinitely: their objective measure only covers short bursts of verified progress, not whether quality holds up over a longer, sustained period of multi-agent supervision.

## What is genuinely new

As far as the sources used for this summary indicate, the novel contribution is the measurement framework and tooling itself — a reusable way to vary parallel-agent load on real developers and capture both an objective performance curve and a subjective workload/control curve side by side, so the gap between them can be studied directly. The specific empirical finding (self-reported limits under-predicting best performance) is the paper's first demonstration of what that tooling can surface, not a general theory on its own.

## Limitations and open questions

The authors themselves flag several limitations: the study is small (24 participants); the coding tasks were short and "game-like," which may encourage different behavior than real, longer-horizon project work; and the objective score only rewards short-block functional progress, so it says nothing directly about whether quality or reliability would degrade over sustained, longer periods of heavy multi-agent delegation. The authors reportedly frame their own results as a first demonstration meant to motivate further studies — varying task context, coordination policy, session duration, and agent configuration — rather than as a settled answer. Separately, because this session could not fetch the arXiv PDF directly, some of the numeric figures above rely on third-party write-ups rather than a verified read of the paper's own tables, and no code or project page could be confirmed as released.

## Practical implications

If the pattern holds up under further study, it suggests that engineering teams and tool designers shouldn't simply ask developers "how many agents can you handle?" and set policy from the answer — self-reports may systematically understate real capacity, at least for short bursts of work. It also hints that tooling for managing multiple agent sessions should pay attention to the "losing track" problem specifically, since that cost kept rising even when people's general sense of being busy had plateaued — suggesting attention-fragmentation, not raw workload, may be the real bottleneck to design around.

## Why you should care

As coding agents move from "one assistant in a chat window" to "a fleet you supervise," the question of how many a single person can responsibly run is going to shape both tooling design and workplace norms. This paper is an early, modestly-sized but genuinely human-subject attempt to measure that question directly, rather than assume an answer — and its central, slightly counterintuitive finding, that people's gut sense of their own limits didn't line up with where they actually did their best work, is exactly the kind of result that should make teams cautious about setting multi-agent policy by gut feel alone.

---

*Author's note on claims vs. evidence: the "main results" and "human-related outcome" sections above describe what the paper's authors report having found in their own 24-participant study — not an independently reproduced result, and not a claim that this scales to real production work. The practical-implications framing is this summary's own interpretation of what the finding could mean, offered cautiously and explicitly flagged as interpretation, not as something the paper itself asserts about real-world deployment.*
