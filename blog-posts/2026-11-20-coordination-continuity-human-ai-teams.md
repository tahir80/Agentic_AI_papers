**Paper title:** Shared Understanding in Human–AI Teams: Coordination Continuity in Evolving Work
**Authors:** Siân Lindley, Britta Burlin, Christian Poelitz, Lev Tankelevitch, Richard Banks (Microsoft Research)
**Publication date:** 2026-11-20 (arXiv v1)
**Venue:** arXiv preprint (cs.HC, cross-listed cs.AI). No peer-reviewed venue could be confirmed from the sources available.
**Paper link:** https://arxiv.org/abs/2611.27746
**Code link:** Not available
**Project page:** Not available
**Date added:** 2026-12-03

> **A note on sourcing:** This network environment could not directly reach arxiv.org to download the PDF (arxiv.org is outside this session's allowed network domains, for both direct fetch and the browser tool). The summary below is built entirely from the paper's own abstract and multiple verbatim excerpts (framework description, method, and selected findings) surfaced through web search, not from a full read of the 25-page paper. Several details the paper almost certainly contains — the exact eight design implications, the precise participant counts in the second study, specific quotes, and any venue/submission status beyond "arXiv preprint" — could not be independently confirmed and are marked "Not available" below rather than guessed. Readers who want the complete picture should read the PDF directly.

---

# When Your AI Teammate "Gets It" Today but Not Tomorrow

## The problem the paper addresses

Imagine two people and an AI coding agent working on a research project together. On Monday, everyone is on the same page: the agent knows what "clean the data" means for this project, the humans know which parts of the pipeline the agent is trusted to touch, and work flows smoothly. By Thursday, one teammate has quietly changed the agent's instructions, a new dataset has shown up, and the original shared understanding has drifted — nobody told the agent, and nobody told each other. The team *looks* coordinated because the chat log and the shared files are all still there, but the actual basis for working together has eroded.

This paper argues that this kind of quiet drift — not a single dramatic miscommunication, but the slow decay of a team's shared understanding as work and tools evolve — is a central, under-studied problem in human-AI teamwork.

## Why this problem matters

Most discussions of human-AI collaboration focus on a single moment: does the human understand what the AI just did, or does the AI understand what the human just asked? But real work isn't a single moment — it stretches over days, weeks, or months, during which goals shift, roles change, and the AI tools being used themselves evolve (a team might move from casually asking a chatbot questions to building a custom AI agent workflow). The authors argue that having access to the same information (the same shared documents, the same chat history) does not guarantee that collaborators — human or AI — still have a *workable* shared basis for acting together. If that gap goes unnoticed, teams can keep "coordinating" on a stale or divergent understanding without realizing it, which is exactly the kind of silent failure that is hard to catch and expensive to unwind.

## What makes the system agentic

The paper is not about a single bounded chatbot interaction. The settings it studies involve people working alongside AI agents that take on real, extended pieces of work over time — the paper specifically describes a team's move from informal, ad hoc AI use toward a "structured, custom agent workflow," and a separate look at uneven adoption of "agentic coding" within a team. These are agents that act repeatedly across a project's lifespan (not single-turn responses), are given delegated tasks, and are embedded in the team's ongoing, evolving work — which is what creates the coordination-continuity problem the paper is about in the first place.

## How humans and the AI agent collaborate

Collaboration here isn't a single hand-off — it's an ongoing relationship that is built, used, left to drift, and then has to be deliberately rebuilt. The paper frames this as a repeating **build → act → drift → rebuild** cycle: a team (humans and agent together) builds a shared understanding, acts on it for a while, that understanding gradually drifts out of sync with changing goals or context, and then — ideally — someone notices and the team rebuilds it.

## What role the human plays

Humans in this picture are the ones who notice (or fail to notice) that shared understanding has drifted, who decide when it's worth pausing to rebuild it, and who do the actual work of re-establishing common ground — clarifying terminology, re-stating analytical intent, re-aligning on what the agent should and shouldn't do. In the studies, this plays out concretely: team members adopt AI tools unevenly, hold different attitudes toward agentic coding, and have to actively reconcile their individual understandings with each other and with what the agent is actually doing.

## What role the AI agent plays

The AI agent is a persistent collaborator that carries out delegated work using a shared representation of the task (what the authors call a "durable representation of collaborative work") — not a single disposable prompt-response exchange. Because the agent's understanding is encoded in that representation, it can also become stale or misaligned as the project evolves, just as a human's mental model can.

## How control, initiative, and decisions are shared

The paper's central design argument is about *when* the system (and the team) should intervene. Its proposed principle is **proportionate intervention**: the system shouldn't force a full re-alignment constantly, but it also shouldn't stay silent indefinitely. Instead, it should help sustain lightweight awareness between moments of full synchronization, and actively prompt a rebuild at what the authors call **"consequential moments"** — points like *handoff* (work passing from one person or agent to another) or *re-entry* (someone picking a project back up after time away) where the cost of stale shared understanding is highest.

## The paper's main idea

The authors introduce **"coordination continuity"**: the extent to which collaborators — human and AI — sustain a workable basis for interdependent action *as the work itself evolves*, as distinct from simply having shared access to the same information. Their claim is that shared information access is necessary but not sufficient for real coordination.

## How the approach works

The paper proposes a three-part framework for designing collaborative AI infrastructure around this problem:
1. **Durable representations of collaborative work** — persistent artifacts (beyond a chat log) that capture what the team has decided and why.
2. **Relative coordination properties** — qualities that let people read those representations "in the moment" and judge whether they're still trustworthy/current.
3. **Interaction mechanisms** — concrete ways for people (and presumably agents) to check the status of a shared representation and update it when it's drifted.

This is paired with the build-act-drift-rebuild heuristic and the idea of consequential moments, and is used to derive eight design implications for collaborative AI infrastructure (the specific list of these eight implications could not be confirmed from the sources available and is marked **Not available** here).

## Human study or evaluation design

This is **not** a controlled experiment with random assignment or a large survey. The authors state they draw on **two qualitative team studies** plus **a reflexive case** from their own repository-based work environment (i.e., the authors examining their own team's practices as a case study). This is real-world, field-based qualitative research with actual practitioners, not a lab task with recruited strangers and not a simulated-user evaluation.

## Participants and study setting

One of the two team studies tracked a real team's shift over time from informal, ad hoc AI use to a structured, custom agent workflow; the excerpts available describe **four participants** spanning technical, domain-science, and computational roles. The second study examined uneven adoption of, and differing attitudes toward, agentic coding within a team. Exact participant counts, recruitment details, and duration for the second study, and full details of the reflexive case, could not be confirmed from the sources available (**Not available**).

## Experiments or benchmarks

There is no benchmark or quantitative task-performance evaluation in this paper — it is a qualitative, framework-building contribution, not a benchmark paper.

## Main results

According to the excerpts available, the studies found that shared understanding was supported by things like clarifying terminology and being explicit about analytical intent, but that **keeping it in place required ongoing, active effort** — it did not persist automatically just because the team kept using the same shared documents or tools. The authors' framing is that common context is **necessary but not sufficient** for maintaining coordination continuity over time.

## Effects on human performance, trust, workload, safety, or decision quality

The paper does not appear to report quantitative measures of trust, workload, or decision quality (no such statistics turned up in the available excerpts). Its contribution is instead a qualitative account of *why and when* coordination between people and AI agents breaks down, and a design framework meant to prevent that breakdown — the authors argue that evaluation of coordination continuity should track **how a team's interpretations and dependencies change across episodes over time**, rather than checking shared understanding at a single snapshot. This is the authors' own argued position, not a separate independently measured outcome.

## What is genuinely new

The paper's novel contribution, as described in the available excerpts, is the concept of **coordination continuity** itself — treating shared understanding in human-AI teams as something that must be actively sustained across an evolving project, rather than as a one-time achievement — along with the build-act-drift-rebuild heuristic and the notion of "consequential moments" as a practical trigger for when systems should prompt re-alignment.

## Limitations and open questions

By the authors' own framing (as far as could be confirmed): the evidence base is qualitative and comes from a small number of teams, including the authors' own team as a "reflexive case" — which is valuable for grounded, real-world insight but does not establish how common or generalizable these dynamics are across other teams, tools, or task types. No quantitative evaluation of the proposed design implications is reported. This summary could not confirm the exact eight design implications, the second study's participant count, or any peer-review status — a reader should treat the richer methodological detail as unverified until the full PDF is read directly.

## Practical implications

For anyone building collaborative AI infrastructure — multi-person teams working with coding agents, research-assistant agents, or other persistent AI collaborators — the paper's framework suggests concrete design moves: build durable, inspectable representations of what the team and agent have agreed on (not just chat history); give people a way to tell at a glance whether that shared representation is still trustworthy; and specifically design for re-alignment prompts at handoff and re-entry points, rather than assuming a one-time onboarding or setup is enough.

## Why you should care

If you've ever handed a project back to a teammate (or an AI agent) after a few days away and spent the first hour just figuring out what's actually going on, this paper is naming and studying exactly that experience — but for teams that include AI agents as ongoing collaborators, not just humans. It's a reminder that the hard part of human-AI collaboration isn't just the first handshake; it's staying mutually "in sync" as a shared project keeps moving.
