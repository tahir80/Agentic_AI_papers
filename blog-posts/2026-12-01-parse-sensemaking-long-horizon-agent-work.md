# Checking In on an AI Agent Without Reading Its Whole Diary

**Paper title:** From Traces to Work Representations: Supporting Sensemaking of Long-Horizon AI Agent Work
**Authors:** Chengbo Zheng, Yujie Zheng, Shuai Ma (author order as listed on the arXiv abstract page; affiliations not independently confirmed in this session — one third-party aggregator suggests a mix of Tongji University, the Institute of Software at the Chinese Academy of Sciences, and the University of Queensland, but this could not be verified against the primary source)
**Publication date:** 2026-12-01 (arXiv v1)
**Venue:** arXiv preprint (cs.HC, cross-listed cs.AI); peer-review status not confirmed
**Paper link:** https://arxiv.org/abs/2612.01143
**Code link:** Not available (no repository found during this session's research)
**Project page:** Not available (none found during this session's research)
**Date added:** 2026-12-13

> **A note on sourcing:** this session's direct network access to arxiv.org and third-party mirror sites was blocked by the environment's network policy, so the full PDF could not be opened directly. This summary is built from the paper's abstract, section headers, and consistent third-party excerpts (including an aggregator site that mirrors the arXiv HTML). The headline study design and results below were corroborated across multiple independent sources. Treat any number not explicitly sourced below as unconfirmed, and check the paper directly before citing precise figures.

---

## The problem the paper addresses

When an AI agent works for you over a long stretch of time — writing code, editing documents, researching a topic, making a string of small decisions along the way — eventually you have to check in on what it did. Today that usually means either scrolling through a raw transcript of every single action it took, or reading a short canned summary of "what happened in the last 10 minutes." Neither is great: the raw transcript is exhausting, and the periodic summary tends to flatten the agent's work into a list of events without showing you how earlier decisions shaped later ones, or which parts of the work are still provisional versus settled. This paper calls that gap a "representation gap" in long-horizon agent oversight: the tools people use to check in on an agent don't match how people actually need to think about ongoing work.

## Why this problem matters

As agents are trusted with longer and more open-ended jobs — not just "answer this question" but "plan and execute this multi-step project" — the person supervising them can no longer watch every step. They check in intermittently, the way a manager might glance at a junior employee's progress. If the tools for checking in are bad, two things can go wrong: the person either misses real problems because the summary hid them, or they waste time and attention re-deriving context the system already had, which defeats the purpose of delegating the work in the first place. Getting this right is a precondition for almost everything else people want from human oversight of AI agents — you cannot correct, approve, or redirect work you don't understand.

## What makes the system agentic

The subject being observed is an LLM-based agent that performs long-horizon work: a sequence of tool calls, file edits, and intermediate decisions carried out autonomously toward a goal, rather than a single text reply. The paper's own framing is explicit that this kind of extended, multi-step, tool-using execution is what makes sensemaking hard in the first place — a single response can be read in one pass, but an hours-long agent run cannot.

## How humans and the AI agent collaborate

This paper is not about a human and an agent chatting back and forth mid-task. It is about a human *overseeing* an agent's work after, or while, it happens — periodically checking in rather than continuously supervising. The collaboration is asynchronous and intermittent: the agent executes; a second process (PARSE) reconstructs a structured account of that execution; and the human uses that account to decide whether the work is on track.

## What role the human plays

The human is the reviewer and overseer. In the study, participants were given a long-running agent's work (via replayed execution logs) and asked to answer questions that required understanding what the agent had done and why, at various checkpoints along the way — the kind of question a supervisor would need to answer before deciding whether to intervene, approve, or let the work continue.

## What role the AI agent does

The AI agent is the one doing the actual long-horizon work — planning and carrying out a multi-step task using tools, producing outputs, and revising earlier work as it goes. A separate LLM-based process also does the summarizing: PARSE uses a language model to turn the agent's raw execution trace into the structured representation the human reads, rather than requiring the human to read the raw trace directly.

## How control, initiative, and decisions are shared

There is no shared control loop here — the agent runs autonomously and the human does not steer it mid-task in this study. What is shared is *understanding*: PARSE's job is to give the human just enough structure to form an accurate mental model of the agent's work without reading everything, which is the raw material any future oversight, correction, or intervention would need.

## The paper's main idea

The authors propose organizing an agent's long-horizon work around two linked concepts, drawn from sensemaking theory: **Outcomes** (the task-relevant results the agent is producing — a draft, a conclusion, a piece of code) and **Rationales** (the judgments and reasoning that shaped those outcomes). Crucially, both are *versioned*: when the agent revises something, PARSE treats it as the same work item evolving, not a brand-new, disconnected event. Every Outcome and Rationale stays linked back to the specific pieces of the raw execution trace that produced it, so a person can drill down to primary evidence whenever they want to double-check the summary rather than trusting it blindly.

## How the approach works

PARSE is built as a plugin plus web interface for LLM agents. After (or during) the agent's run, it reconstructs the Outcome/Rationale structure from the raw trace and from changes to the agent's workspace (files, tool outputs, etc.), rather than requiring the agent to be redesigned to emit this structure natively. The interface presents this as a three-panel view, organized chronologically by default, with an option to filter by subtask — letting a reviewer either follow the work in time order or jump to the part of the task they care about.

## Human study or evaluation design

The authors ran a **within-subject, controlled study with 34 participants**. Each participant used both PARSE and a baseline — periodic, fixed-interval activity summaries of the kind common in current agent tools — to make sense of long-horizon agent work at multiple points during execution, then answered questions testing their task-relevant understanding.

## Participants and study setting

34 real human participants, within-subject design (each participant experienced both conditions, allowing direct paired comparison). Exact recruitment channel and demographic details were not confirmed in the sources available to this session.

## Experiments or benchmarks

There is no public benchmark here; this is a custom lab-style comparison of PARSE versus a periodic-summary baseline on long-horizon agent execution traces, evaluated via participants' task-relevant understanding and the time taken to reach it. (This session could not confirm the exact task domains used.)

## Main results

According to the authors and corroborating third-party summaries:
- PARSE **improved participants' task-relevant understanding** of the agent's work compared with the periodic-summary baseline.
- PARSE **reduced the time** participants needed to reach that understanding.
- 23 of the 34 participants achieved a higher accuracy ("hit rate") with PARSE than with the baseline.
- A combined speed-and-accuracy measure favored PARSE: approximately 0.81 correct items per minute under PARSE versus 0.59 under the baseline (figures from third-party excerpts, not independently verified against the primary PDF).
- Perceived workload, measured with NASA-TLX, showed **no statistically significant difference** between conditions (reported as roughly 52.1 for PARSE versus 48.3 for the baseline, p = .136 in one secondary source) — nor did subjective experience ratings differ significantly.

## Effects on human performance, trust, workload, safety, or decision quality

The clearest, best-supported effect is on **understanding and efficiency**: participants built a more accurate picture of what the agent had done, faster, with PARSE than with a periodic-summary baseline. The authors explicitly report that this did **not** come with a corresponding drop (or rise) in perceived mental workload — people weren't working noticeably harder or easier by the subjective-workload measure, even though they were doing better. No results on trust, safety, or downstream decision quality (e.g., whether better understanding actually led to better intervention decisions) were reported in the sources available to this session; the authors' own stated limitation is that participants reviewed the agent's work without acting on it.

## What is genuinely new

The specific contribution is the Outcome/Rationale representation itself — organizing agent oversight around versioned, evidence-linked work objects rather than a flat chronological or periodic-summary view — plus empirical evidence, from a real controlled human study, that this representation measurably helps people understand long-horizon agent work faster and more accurately than the status quo (periodic summaries).

## Limitations and open questions

The authors' own stated caveat, confirmed across sources, is important: participants in the study **reviewed replayed agent runs and did not act on or steer the agent**. So the results speak to whether people can build accurate understanding of agent work (an epistemic question), not to whether that improved understanding translates into better real-time intervention, correction, or decision-making when a person is actually supervising a live agent with the ability to act. The lack of a significant workload difference is also only weak evidence either way — it doesn't rule out a real effect the study was underpowered to detect. This session could not confirm the task domains, the exact wording of the comprehension questions, or whether the study was pre-registered.

## Practical implications

For anyone building tools that let people supervise AI agents — coding assistants, computer-use agents, research or writing agents — this paper suggests that *how* you summarize an agent's work matters as much as *that* you summarize it. Organizing a summary around versioned outcomes and the reasoning behind them, with a path back to raw evidence, looks like a concretely better default than periodic "here's what happened" digests, at least for the specific job of helping a person understand what has been done so far.

## Why you should care

If you delegate any multi-step task to an AI agent today — and increasingly, most people who use coding agents, research agents, or computer-use agents already do — you eventually have to answer the question "is this actually on track?" This paper is a reminder that good oversight tooling is not just a nice-to-have UI feature; it is, by the authors' own framing, a prerequisite for every other form of human control over agentic AI — correction, approval, trust calibration, and intervention all depend on the human first understanding what the agent did. This paper offers a tested, better way to close that understanding gap, albeit one that itself still needs to be tested in live, stakes-bearing oversight settings rather than after-the-fact review.

---

*Author's note on claims: the "main results" and "effects on human performance" sections above state what the paper and its secondary summaries report as findings from an actual between/within-condition comparison with real participants. The "practical implications" and "why you should care" sections are this write-up's own interpretation, not direct claims from the authors.*
