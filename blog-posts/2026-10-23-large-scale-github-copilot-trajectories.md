# Large-Scale Study of GitHub Copilot Trajectories

**Authors:** Izah Sohail, Yerdanat Kurmantayev, May Mahmoud, Sarah Nadi (institutional affiliations not independently confirmed from the sources available to this summary)
**Publication date:** 2026-10-23 (arXiv id 2610.32313, v1, cs.SE)
**Venue:** arXiv preprint (peer-reviewed venue not confirmed)
**Paper link:** https://arxiv.org/abs/2610.32313
**Code link:** Not available
**Project page:** Not available
**Date added:** 2026-11-29

> **A note on sourcing:** arXiv and its mirrors (ar5iv, export.arxiv.org) were unreachable from this research session's network (outbound fetches to those domains are blocked at the network level). This summary is therefore built from web-search-grounded excerpts of the paper's abstract, HTML body, and reported results, not a direct read of the PDF. Facts below reflect what those excerpts report; anything not confirmed is marked "not available," and interpretive statements are labeled as such.

---

## The problem the paper addresses

Autonomous coding agents like GitHub's Copilot "cloud agent" are now routinely handed real tasks — opening pull requests (PRs), writing code, running tests — inside live, public software projects. Most research on how well these agents perform leans on benchmarks like SWE-bench, which score a single, isolated attempt at a task: the agent tries once, and either it passes or it doesn't. But that is not how agents are actually used. In the real world, a developer watches the agent's PR as it goes, and if something looks off, jumps in with a comment. The agent then has another go, informed by that feedback. This paper asks a more realistic question: once you look at thousands of real agent-authored PRs, how often do developers actually step in, what happens when they do, and does that back-and-forth actually help?

## Why this problem matters

If coding agents are going to be trusted with real software work, the thing that matters is not just "can the agent solve the task alone" but "does the human-agent loop around it work well." Benchmarks that assume one shot at a task can't tell you whether a quick human nudge turns a failing PR into a merged one, how much correction effort that nudge typically takes, or whether most PRs even need a human at all. Understanding the shape of this everyday collaboration — how often it happens, how long it takes, and whether it pays off — is foundational for anyone designing agent tooling, review workflows, or policies about when humans should be required to look.

## What makes the system agentic

The subject of the study is GitHub Copilot's **cloud coding agent**: given a task, it autonomously plans a sequence of steps, edits code, runs commands, and iterates on its own output across multiple turns, ultimately opening a pull request — all without a human carrying out each step. This is multi-step, tool-using, goal-directed behavior, evaluated end-to-end as agent "trajectories" (sequences of thought-action-result steps), not as single text completions. The paper is not introducing a new agent; it is studying how a widely deployed agent behaves once real humans are woven into its loop.

## How humans and the AI agent collaborate

The collaboration pattern the paper documents is **feedback-driven re-execution**: the agent opens a PR after an initial trajectory, a human developer reviews it, and if something needs fixing, the developer leaves a comment addressed to the agent (tagged `@copilot`). That comment triggers a new trajectory in which the agent revises its work in light of the specific feedback. This can repeat multiple times on the same PR. It is a correction-and-resume loop rather than step-by-step supervision — the human doesn't watch the agent work in real time; they review the result and intervene only when they judge it necessary.

## What role the human plays

The human is the real-world reviewer and gatekeeper: a developer who reads an agent-authored PR, decides whether it is acceptable, and — if not — writes a targeted comment describing what needs to change. The human's intervention is optional and selective: most PRs in the dataset receive none at all, and when developers do intervene, the paper reports they tend to make focused, narrow requests rather than broad rewrites.

## What role the AI agent plays

The agent is the autonomous worker: it plans and executes the coding task, produces a PR, and — when given human feedback — incorporates it and produces a revised trajectory. The agent does not ask clarifying questions on its own initiative in this setup; it responds reactively to whatever feedback a human chooses to leave on the PR.

## How control, initiative, and decisions are shared

Initiative is split asymmetrically. The agent has full initiative over how to execute the task technically; the human has full initiative over *whether and when* to intervene, and *what* to ask for. There is no shared real-time control — the human is not steering individual steps — but there is a repeated handoff: agent produces → human evaluates and (maybe) corrects → agent revises → human evaluates again. The paper's framing treats this repeated correction loop, not a single pass, as the real unit of agentic coding work.

## The paper's main idea

Single-shot agent benchmarks miss what actually determines whether agentic coding work succeeds in practice: the human-in-the-loop correction cycle. The authors argue for studying real, large-scale "trajectories" of agent-authored PRs — including the human comments embedded in them — as the right unit of analysis, instead of treating each PR as one isolated attempt.

## How the approach works

The authors collected a large sample of Copilot-authored pull requests with publicly accessible session data and adapted an existing "Thought-Action-Result" trajectory-encoding scheme (building on prior work by Bouzenia and Pradel) to represent each agent run as a structured sequence of steps. They then identified human interventions as PR or inline comments directed at the agent via the `@copilot` tag, and paired each intervention with the trajectory that followed it, allowing them to measure how the agent's subsequent work changed (in iteration count and time) after a human commented, and to relate intervention patterns to whether the PR was ultimately merged.

## Human study or evaluation design

This is **not a controlled experiment or lab study with recruited participants**; it is a large-scale **observational/archival analysis** of real, already-public agent-authored PRs and the real human comments attached to them in the wild. No human-subject evaluation in the experimental sense (e.g., randomized conditions, surveys, interviews) was conducted — the "participants" are the actual developers and repository maintainers who happened to review Copilot's PRs on GitHub.

## Participants and study setting

The dataset covers **7,581 Copilot-authored pull requests across 1,602 unique GitHub repositories**, drawn from real, production open-source (and possibly private/public) development activity rather than a lab setting or a recruited sample. The developers whose comments were analyzed are genuine practitioners reviewing agent output as part of their normal work, not simulated personas or paid study participants.

## Experiments or benchmarks

There is no separate benchmark suite; the "experiment" is the retrospective mining and statistical analysis of the 7,581-PR trajectory dataset itself — measuring intervention frequency, the change in trajectory length/duration after an intervention, and the relationship between intervention patterns, PR type, and merge outcomes.

## Main results

- **58% of Copilot PRs received no human intervention at all** — most agent-authored PRs went unreviewed-with-comments and presumably stood or fell on the agent's own output.
- When developers did intervene, **collaboration was brief**: a median of just 2 human-AI loops (comment-and-revise cycles) per PR.
- The trajectory immediately following the **first** human intervention showed a sizeable drop — reportedly about 20.8 fewer iterations and 8.4 fewer minutes of duration — compared to the trajectory before it, suggesting the first piece of feedback did most of the work of narrowing the agent's task. Later interventions on the same PR produced much smaller changes, suggesting most of the useful correction happens early.
- **Human intervention was associated with a higher likelihood of a PR being merged**, though the paper notes the *amount* of intervention mattered less than whether intervention happened at all.
- PR type correlated with merge outcome: bug-fix/performance PRs merged less often than expected, while documentation, chore, test, and CI-related PRs merged more often than expected.

## Effects on human performance, trust, workload, safety, or decision quality

The paper's data speaks mainly to **developer workload and effort allocation** rather than trust or safety in a direct sense: most PRs require no reviewer effort beyond an accept/reject decision, and when effort is required, it tends to be small and front-loaded (a single, well-targeted comment), rather than an extended back-and-forth. The association between any intervention and merge success is the closest the paper comes to a "decision quality" outcome — it suggests that a developer's brief, targeted correction meaningfully changes whether the agent's work is ultimately usable. The study does not measure trust, perceived workload, or safety with any dedicated construct or instrument — these are the authors' descriptive, data-derived findings about real-world behavior, not self-reported or experimentally manipulated outcomes.

## What is genuinely new

- A large-scale, structured dataset of **real** agentic coding trajectories paired with the **real** human comments that interrupted and redirected them — as opposed to synthetic or simulated feedback.
- Empirical evidence (at a scale of thousands of real PRs) that human correction in agentic coding is typically a single, light-touch intervention rather than an extended negotiation, and that this light touch correlates with better outcomes (merging).
- A trajectory-encoding methodology that explicitly incorporates human intervention points into the representation of an agent's run, rather than treating the agent's execution as a sealed, single-pass unit — a useful conceptual and methodological move for future studies of human-agent coding collaboration.

## Limitations and open questions

- The study is **observational and correlational**, not causal: it cannot say that intervening *causes* a PR to merge, only that the two are associated (confounds like task difficulty or developer attentiveness are plausible alternative explanations).
- It relies on **public, @-mention-tagged comments** as the operational definition of "intervention," which may miss other forms of human influence (e.g., private follow-up discussion, out-of-band fixes, or silent abandonment of a PR).
- No controlled comparison, survey, or interview captures how developers *experienced* reviewing or correcting agent output — workload, trust, and frustration are not measured, only inferred from timing and merge data.
- Peer-reviewed venue status is not confirmed; this appears to be an arXiv preprint as of the date reviewed.
- Generalizability beyond GitHub Copilot's specific cloud-agent product and the particular repositories sampled is unconfirmed.

## Practical implications

For teams building or deploying coding agents, the findings suggest that **review infrastructure should be optimized for quick, targeted first-pass feedback** rather than assuming most PRs need extensive back-and-forth: a single well-aimed comment appears to do most of the corrective work, and most PRs need no correction at all. It also suggests that merge-rate monitoring tied to intervention presence (not volume) could be a useful, lightweight signal for teams trying to gauge whether their agent-review pipeline is working.

## Why you should care

This paper is a reality check on how agentic coding tools are actually used today, drawn from thousands of real, public interactions rather than a lab study or a benchmark score. If you use, review, or build policy around AI coding agents, it offers a data-backed picture of what the human side of "human-AI collaboration" in coding usually looks like in practice: mostly hands-off, occasionally a quick correction, and that quick correction tends to matter.

---

*Claims distinguished:* Statements about dataset size, intervention rates, trajectory-length/duration changes, and the merge-association findings are **reported results from the paper** (as recovered via search excerpts, not a direct PDF read). The characterization of the study as observational/non-experimental, and the practical-implications and "why you should care" framing, are **this summary's interpretation**, not direct quotes from the authors.
