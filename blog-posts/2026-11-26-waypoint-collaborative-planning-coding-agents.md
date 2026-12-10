**Paper title:** Waypoint: Collaborative Planning and Authorising with Coding Agents
**Authors:** Ludwig Felder, Leon Cena, Chunyang Chen (institutional affiliations not independently confirmed from sources used)
**Publication date:** 2026-11-26 (arXiv v1, cs.HC; cross-listed cs.SE)
**Venue:** arXiv preprint (peer-reviewed venue not confirmed)
**Paper link:** https://arxiv.org/abs/2611.36197
**Code link:** Not available (no repository found in sources used)
**Project page:** Not available
**Date added:** 2026-12-10

> **A note on sourcing:** This session's network could not reach arxiv.org directly (the host is not reachable from this environment), so this summary is built from third-party search-indexed excerpts and mirrors of the paper's abstract and HTML version rather than a direct read of the full PDF. Some secondary sources report slightly different counts of the same evaluation (e.g., "37 vs. 39 plan iterations" in one excerpt and "137 coded interventions, 83 vs. 54" in another), which may reflect different levels of a shared coding scheme rather than a contradiction — but the exact numbers should be checked against the primary source (the link above) before being cited elsewhere.

---

# When an AI Coding Agent Says "Here's My Plan" — Should You Just Say Yes?

## The problem the paper addresses

Modern AI coding agents (like Claude Code, Codex, and similar tools) increasingly work in two stages: first they write up a *plan* — a description of what they intend to do — and only afterward do they go implement it by editing real code. In theory this gives the human a chance to catch problems before any code changes happen. In practice, these plans usually show up as a wall of chat text or a loose checklist, and reviewing one amounts to skimming a paragraph and clicking "approve." The paper argues this format makes it hard for a developer to actually scrutinize *why* the agent chose a particular approach, what it assumed along the way, or what it's planning to skip — so approval becomes a reflex rather than a real decision.

## Why this problem matters

As coding agents get more autonomous, the plan-approval moment is often the only point where a human decision stands between "agent's idea" and "agent changes production code." If that moment is just a rubber stamp, the promise of human oversight is hollow — people approve things they haven't really understood, and small bad assumptions baked into a plan turn into real bugs once the agent starts implementing. Getting this handoff right matters for anyone who uses or builds AI coding assistants, not just researchers: it's the difference between "the agent kept me in the loop" and "the agent did its own thing while I nodded along."

## What makes the system agentic

Waypoint sits in front of real coding agents (the kind that use tools, edit files, and run multi-step workflows across a codebase) and governs the hand-off between planning and autonomous execution. The agent itself still does the multi-step work — researching the codebase, drafting a plan, and, once authorized, carrying out the implementation unsupervised in a fresh environment. This isn't a single text response; it's a goal-directed, multi-step process that is evaluated end-to-end, from plan to merged code.

## How humans and the AI agent collaborate

Instead of treating the plan as a take-it-or-leave-it chat message, Waypoint turns it into a structured, editable document that lives in the repository. The developer can leave comments on specific parts of the plan, challenge assumptions, flag missing considerations, and edit the plan directly. The agent then revises the plan in response. Only after the developer takes an explicit "accept" action is the agent authorized to go implement it autonomously.

## What role the human plays

The developer acts as a plan reviewer and co-author, not just an approver. They read the structured plan, question specific assumptions and decisions (each tagged with its supporting evidence and the alternatives the agent rejected), and either edit the plan themselves or send the agent targeted feedback. Crucially, they also decide which parts of the plan can be checked automatically by the agent later and which parts require a human judgment call before the agent is allowed to proceed — described in the paper as "acceptance gates."

## What role the AI agent plays

The agent researches the task, produces the structured plan (with scoped research boundaries, evidence-tagged assumptions, and documented alternatives it considered and rejected), and incorporates the developer's localized feedback into plan revisions. Once the developer explicitly accepts the plan, the agent is handed autonomy to implement it in a clean environment without further human involvement during that run.

## How control, initiative, and decisions are shared

This is a clear case of shared decision-making with an explicit authorization gate: the agent has full initiative to draft and revise plans and to work autonomously once authorized, while the human retains the final call on whether and when that authorization is granted — and can redirect the plan's content before that point. It's not continuous step-by-step supervision; it's front-loaded collaborative planning followed by a deliberate, bounded grant of autonomy.

## The paper's main idea

The authors' central claim is that making the *plan itself* a first-class, structured, reviewable, and editable artifact — rather than a disposable chat message — changes how developers engage with it: they catch more substantive issues, engage at a more specific level, and feel more informed when they do eventually authorize the agent to proceed.

## How the approach works

Waypoint is invoked like a skill inside a developer's existing coding-agent workflow. The agent produces a plan in a structured format with four kinds of content: scoped research boundaries (what the agent did and didn't investigate), assumptions linked to the evidence behind them, decisions paired with the alternatives that were considered and rejected, and "acceptance gates" — explicit checklist items that separate things the agent can verify automatically from things that need a human judgment call. Developers review this structure through a dedicated interface, leave comments or edits tied to specific parts of the plan, and the agent folds that feedback back into a revised plan before anything is implemented.

## Human study or evaluation design

The paper reports two stages of evaluation with real practitioners: a formative study with 10 practitioners that shaped Waypoint's five design goals, and a controlled within-subjects comparison with 16 developers, who used both Waypoint and each coding agent's native (chat-style) plan mode to plan and review one task per tool. The resulting accepted plans were then handed to agents for autonomous implementation in fresh environments, and the authors examined both the review process and what happened during implementation.

## Participants and study setting

16 developers participated in the main within-subjects study (plus 10 separate practitioners in the earlier formative interviews). Based on sources available to this session, we could not independently confirm further demographic detail (e.g., experience level or recruitment channel) — that would need to be checked against the full paper.

## Experiments or benchmarks

This is not an evaluation against a public coding benchmark; it's a human-subjects comparison of two plan-review interfaces (Waypoint vs. native plan mode) layered on top of existing coding agents, followed by autonomous implementation of the accepted plans.

## Main results

According to the excerpts available to this session, developers using Waypoint engaged with plans more substantively and at a more localized level, raising more issues specifically about software behavior and verification, compared with the native chat-style plan mode. They also reported feeling more in control when reviewing the agent's intended work. This came with a cost: review and revision took longer with Waypoint than with the native baseline. Secondary sources report somewhat different raw counts of review activity across the two conditions (e.g., one excerpt cites 37 vs. 39 plan iterations, another cites 137 total coded interventions split 83 vs. 54, and another cites 67 Waypoint-side interventions broken into comments, acceptance-gate changes, direct edits, and a cross-cutting request) — these may be different ways of counting the same underlying data, but we were not able to verify the precise, authoritative figures from the primary source.

## Effects on human performance, trust, workload, safety, or decision quality

The clearest, most consistently reported effect is on perceived control and depth of engagement: participants reported feeling more in control reviewing the agent's intended work under Waypoint, and the plan format appears to surface more specific, behavior- and verification-focused issues than the native baseline. The trade-off is time: reviewing and revising plans took longer with Waypoint. We did not find reliable reporting in the sources available to this session on trust, workload (e.g., NASA-TLX-style measures), or downstream code-quality/safety outcomes from the autonomous implementation step, so those effects should not be assumed — only the control/engagement and time findings described above are reasonably well supported by the available excerpts.

## What is genuinely new

The novel contribution is treating the agent's *plan* — not just its final code output — as a structured, versioned, collaboratively editable artifact with explicit "acceptance gates" that separate machine-checkable items from items that require a human decision. This reframes human oversight of coding agents as something that happens *before* autonomous execution, through a richer planning interface, rather than only *after*, through code review.

## Limitations and open questions

Based on what we could verify: the main study is small (16 developers, 10 formative practitioners) and single-task per condition, so generalization to longer-horizon or more complex real-world projects is untested in this evaluation. Review and revision with Waypoint take longer, which is a real adoption cost that wasn't fully resolved in the sources we reviewed. We could not confirm whether the paper reports a difference in the eventual success or correctness of the autonomously implemented code between the two conditions, nor could we confirm details on code/data release, author affiliations, or peer-review status — these open questions should be checked against the full paper.

## Practical implications

For teams building or using AI coding agents, the paper suggests that *how* a plan is presented and reviewed meaningfully changes what a human reviewer actually catches and how in-control they feel — not just whether a review step exists. A structured, editable plan with explicit "things a human must decide" gates may be a more honest and effective oversight mechanism than an end-of-trajectory chat summary, at the cost of extra review time up front.

## Why you should care

If you already use, or are considering using, an autonomous coding agent, this paper is a concrete reminder that the "approve this plan?" moment is often where real oversight either happens or quietly doesn't. It offers one tested design — collaborative, structured plan editing with explicit decision gates — for making that moment substantive rather than a rubber stamp, directly informed by a real (if modest-scale) study with practicing developers.
