**Paper title:** When Should AI Agents Ask? Clarification Requests Under Limited Human Attention
**Authors:** Hanzhao Wang, Shengjie Liu, Zhengchao Wang (institutional affiliations not independently confirmed from sources used)
**Publication date:** 2026-10-30 (arXiv v1, cs.AI; cross-listed cs.HC)
**Venue:** arXiv preprint (peer-reviewed venue not confirmed)
**Paper link:** https://arxiv.org/abs/2610.41129
**Code link:** Not available (no repository found in sources used)
**Project page:** Not available
**Date added:** 2026-12-11

> **A note on sourcing and selection:** This session's network could not reach arxiv.org directly (the host is blocked by this environment's network policy), so this summary is built from third-party search-indexed excerpts and mirrors of the paper's abstract and HTML version rather than a direct read of the full PDF. **This paper has no human-subject evaluation** — its evaluation is a set of 864 synthetic scheduling cases plus a case study using LLM agents (not people) on simulated procurement tasks. It was selected despite this gap because it makes a focused, theoretically grounded methodological contribution to exactly the problem of *adaptive delegation between humans and agents* and *agents asking humans for clarification under limited attention* — two of the collaboration mechanisms this review series prioritizes — and no stronger candidate with a real human-participant study on this topic was found as of this run. Readers should treat the numeric results below as reports of synthetic/simulated experiments, not human outcomes.

---

# When Should an AI Agent Interrupt You — and When Should It Just Figure It Out Itself?

## The problem the paper addresses

Picture a personal assistant who works on several of your errands at once. Sometimes the assistant hits a question only you can answer — "did you want the blue one or the red one?" — and has a choice: interrupt you right now, quietly go look for the answer some other way, or set that errand aside and keep working on something else while waiting. Do that badly, and you get an assistant who either pings you constantly over trivia or sits silently stuck on something you could have answered in five seconds. This paper is about giving AI agents a principled way to make that call — specifically when *several* agents or task-threads are all competing for the same person's limited attention.

## Why this problem matters

As AI agents take on more multi-step work — coding, research, procurement, scheduling — they increasingly run into "I need a human to tell me X" moments. The naive fixes both fail at scale: an agent that always asks becomes a nuisance that trains people to ignore it (alert fatigue); an agent that never asks and just guesses can silently go off the rails. The problem gets harder once there's more than one agent or task-thread sharing one person's attention, because now the *timing* of one question changes how costly another question becomes — asking everything the moment it comes up can flood the person, while an agent that's too shy to ask may stall for much longer than necessary. The paper argues that deciding whether to ask is not just about how uncertain one agent is, but about the whole shared pool of a person's attention.

## What makes the system agentic

The paper models agents that pursue multi-step tasks made of several "requirements" — pieces of information or decisions needed to finish. At each point, an agent can take one of several actions: keep working on parts of the task that don't need the missing information, search for the information itself (e.g., look it up, infer it, try to resolve it without the human), or ask the human directly. This is framed explicitly as a sequential decision-making process (a dynamic program), not a single text reply — the agent is continuously choosing between acting, searching, and asking across the lifetime of a task, and the paper's case study runs this logic inside real LLM agents (using a GPT-family model through the Codex command-line tool) carrying out multi-step procurement tasks.

## How humans and the AI agent collaborate

In this setup, the human doesn't operate the agent step by step. Instead, the human is a scarce, shared resource: a pool of attention that multiple agents or task-threads are drawing from. The agent's job is to decide, continuously, whether a given information gap is worth spending some of that shared attention on right now, worth resolving on its own, or worth deferring while other work proceeds. The collaboration mechanism here is agent-initiated clarification, explicitly budgeted against the cost it imposes on a person who has other things demanding their attention too.

## What role the human plays

The human is the holder of information the agent cannot get any other way, and the one target resource every task-thread is ultimately competing for. The paper treats the human's attention as a limited, costly resource rather than an always-available oracle — every time an agent asks a question, it "spends" some of that shared attention, which has knock-on costs for other pending questions from other tasks.

## What role the AI agent plays

Each agent (or task-thread) autonomously manages its own task: it works on whatever parts don't need outside input, tries to resolve ambiguous points on its own when that's cheaper than asking, and — when it decides to ask — frames that as a deliberate, costed choice rather than a reflex. The paper's central technical contribution, the Pairwise Coordination Policy (PCP), is the mechanism each agent uses to make this choice: it estimates the cost of waiting versus asking by solving exactly-solvable one- and two-task versions of the scheduling problem, so an agent's decision reflects not just its own uncertainty but how much delay it would impose on other pending questions sharing the same human.

## How control, initiative, and decisions are shared

This is a case of adaptive delegation driven almost entirely by the agent's side of the relationship: the human has no active role in directing the agents (they're a passive, limited-capacity answerer), while the agents have full initiative to decide when a question is worth raising. The "sharing" in this paper is not between one human and one agent, but among several agents that must coordinate their competing demands on a single human's attention — a kind of multi-agent etiquette problem, mediated by the asking policy rather than by a human supervisor actively managing it.

## The paper's main idea

The authors' core claim is that an agent's decision to ask should depend on more than its own confidence or uncertainty — it should also account for the other work competing for the same human's attention. They formalize this as a dynamic program and propose PCP, a policy that approximates the full multi-task coordination problem by solving simpler, exactly-solvable pairwise sub-problems. They prove PCP is exactly optimal when at most two requirements remain unresolved across the system, and that it costs at most twice the optimal policy's cost in the fully general case where every unresolved requirement eventually needs the human.

## How the approach works

Each unresolved requirement has a cost of delay and an estimated cost of interrupting the human now. Instead of solving the full combinatorial problem of "which of all pending questions should go first," PCP breaks it down: for any pair of pending requirements, there's an exact solution for how to sequence them, and PCP uses these pairwise exact solutions to build its full-system schedule via a coordinate-search procedure across different candidate orderings. The result is a policy that "charges" the delay caused by a decision to the decision that actually caused it, rather than spreading blame indiscriminately — which the authors contrast with simpler baselines like "always ask immediately," "search once then ask," or treating each task's asking decision in isolation (a "singleton" policy that ignores the other competing tasks).

## Human study or evaluation design

There is no human-subject study. The evaluation has two parts, both without real human participants: (1) a synthetic benchmark of 864 generated scheduling scenarios varying in number of tasks, requirements, and cost structures, used to compare PCP against baseline policies under known ground truth; and (2) a case study embedding the same decision logic inside real LLM agents (a GPT-family model run through the Codex CLI) carrying out multi-step procurement tasks, to see whether the synthetic advantage of PCP carries over when the "agent" doing the asking is an actual tool-using LLM rather than an idealized decision-maker.

## Participants and study setting

None — there were no recruited human participants, real users, or domain experts in this study. The "human" in both evaluation settings is a simulated, costed resource (synthetic) or implicitly assumed to behave consistently when queried (in the LLM case study); the paper does not report testing with actual people answering real clarification requests.

## Experiments or benchmarks

The 864-case synthetic benchmark varies task counts, numbers of unresolved requirements, and cost parameters, comparing PCP against baselines including "Always Ask," "Search Once Then Ask," and a singleton (per-task, uncoordinated) asking policy. The LLM case study reruns a similar comparison with real LLM agents performing procurement tasks, checking whether PCP's coordination advantage persists when the asking/searching/working decisions are made by an actual tool-using model rather than an abstract policy.

## Main results

According to the sources used for this summary, PCP outperforms the compared baselines across the synthetic benchmark, and the case study with LLM agents on procurement tasks shows a similar advantage for PCP over the singleton and always-ask style baselines. The exact performance table (e.g., mean/worst-case cost figures) could not be retrieved from the indexed sources available to this session and should be checked against the primary PDF.

## Effects on human performance, trust, workload, safety, or decision quality

Not measured. Because there is no human-subject study, the paper reports no data on real human workload, trust, satisfaction, or decision quality. Any claim that this approach would reduce "alert fatigue" or improve a real person's experience is the authors' motivating argument, not a demonstrated experimental result — this is an important distinction to keep in mind.

## What is genuinely new

The explicit framing of agent clarification-asking as a *multi-agent coordination problem over a shared, costly human-attention resource* — rather than a single agent's isolated uncertainty threshold — appears to be the paper's novel contribution, together with the Pairwise Coordination Policy and its provable optimality/approximation guarantees (exact for ≤2 unresolved requirements, 2x-approximate in general). This is a genuine, demonstrated theoretical and synthetic-experimental result; whether it holds up with real, variably-attentive humans is untested.

## Limitations and open questions

By the authors' own framing and by the nature of the evaluation, the biggest limitation is the complete absence of real human data: the "cost of interrupting" is a modeled parameter, not something measured from actual human annoyance, distraction, or willingness to answer. Real humans don't have the fixed, known cost functions the model assumes, and human attention isn't a simple queryable resource — people's willingness to be interrupted varies with mood, context, and relationship with the agent in ways this framework doesn't capture. It's also unclear how the approach would need to change for agents to learn these cost parameters from real interaction rather than assuming them, and whether the 2x worst-case guarantee holds up under messier, real-world task structures beyond the tested synthetic distribution.

## Practical implications

For builders of systems where multiple agents or task-threads might all need the same person's input (coding-agent fleets, personal-assistant platforms, multi-agent customer-support or research tools), the practical lesson is architectural: don't let each agent decide independently whether to interrupt the human — coordinate those decisions centrally (or via a shared policy) so that one question's cost accounts for the others queued behind it. This is a design pattern, not a validated UX outcome, since it hasn't been tested with real users yet.

## Why you should care

If you've ever been pinged by three different bots in one afternoon, each asking you something small and each seemingly unaware the others existed, this paper is a formalization of exactly that annoyance — and a first mathematical attempt at fixing it. It won't tell you whether real people will actually feel less bothered, but it offers a concrete, provably-grounded policy that systems with multiple AI agents sharing one person's attention could build on, pending the human evaluation that's still missing.
