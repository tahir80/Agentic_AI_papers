**Paper title:** Collaborative Search Meets Large Language Models: An Empirical Study
**Authors:** Peiyuan Gong, Jiamian Li, Erhan Zhang, Fengming Liang, Kexin Liu, Yue Chen, Jiaxin Mao
**Publication date:** 2026-11-03 (arXiv v1, cs.IR)
**Venue:** Accepted at SIGIR-AP 2026 (ACM SIGIR Conference on the Asia-Pacific Region), Singapore, 13–15 December 2026; arXiv preprint
**Paper link:** https://arxiv.org/abs/2611.04619
**Code link:** Not available (no dedicated code repository confirmed for this study; distinct from the authors' earlier CoSearchAgent demo codebase)
**Date added:** 2026-12-08

---

# When Two People Search Together, Does an AI Agent Help or Get in the Way?

## The problem the paper addresses

People often search for information together, not alone. Think of two coworkers planning a trip, two students researching a class project, or a family deciding which health plan to pick. This is called "collaborative search," and it has always been clumsy with ordinary search engines: everyone has to retype the same queries, copy-paste links into a chat, and manually stitch together what each person found.

Large language model (LLM) agents — chatbots that can search the web, read what a group is discussing, and answer in context — seem like an obvious fix. But until this paper, nobody had systematically tested how different kinds of LLM-based agents actually change the experience of searching as a pair, compared to both a simple "search engine bolted into chat" and plain old Google.

## Why this problem matters

Collaborative decisions are everywhere — at work, in families, in classrooms — and they are often higher-stakes than solo searches. If an AI assistant embedded in a group chat quietly shapes what a pair of people believe or decide, it matters a great deal whether that assistant actually helps them reach a better, shared understanding, or whether it just feels helpful while quietly reducing the completeness or trustworthiness of what the group learns. Understanding this trade-off is directly useful for anyone designing chat-based assistants for teams, classrooms, or shared workspaces.

## What makes the system agentic

Two of the four tools compared in the study are genuine LLM agents, not single-shot chatbots:

- **SearchAgent** behaves like an in-chat search plugin: given a query, it retrieves and returns a list of results directly inside the group's conversation.
- **QAAgent** answers questions directly from the LLM's own internal (parametric) knowledge, without retrieving anything.
- **CoSearchAgent** is the most agentic of the three: it reads the shared, multi-turn conversation between both people, reformulates their queries using that shared context, autonomously decides whether to retrieve information from the web, generates an answer grounded in the sources it finds, and — when the group's request is ambiguous — proactively asks a clarifying question back to the humans before answering.

CoSearchAgent, in particular, meets the bar for "agentic": it is not simply producing one text reply to one prompt. It tracks ongoing group context, decides on its own when to retrieve external information versus ask for clarification, and acts inside a live, multi-party environment (the shared chat) rather than a single isolated query box.

## How humans and the AI agent collaborate

Two human participants are paired together and drop into a shared chat channel alongside one of the four tools. Both people can see everything the agent says and everything their partner says. They jointly decide what to search for, how to phrase it, and what to do with whatever the agent (or Google, in the baseline condition) returns.

## What role the human plays

Each human participant acts as both searcher and teammate: proposing queries, interpreting results, discussing findings with their partner, and — in the end — jointly reaching an answer to an open-ended search task. After each task, participants rate their experience (usefulness, completeness, time savings, workload, trust, and overall satisfaction, among other dimensions) on survey scales.

## What role the AI agent plays

Depending on the condition, the agent is either a passive retrieval tool (SearchAgent), a direct-answer oracle (QAAgent), or — in the most capable condition — an active participant in the group conversation that reformulates queries, retrieves and grounds information in sources, and asks for clarification when the pair's intent is unclear (CoSearchAgent).

## How control, initiative, and decisions are shared

The humans retain control over what topic to search and what final answer to commit to. But initiative is genuinely shared with CoSearchAgent: it does not just wait passively for perfectly phrased queries — it can push back and ask the pair a clarifying question before proceeding, a small but real form of mixed-initiative interaction where the agent, not just the humans, decides when more input is needed.

## The paper's main idea

The authors' core claim is that *which* kind of LLM-based assistance a group uses changes collaborative search in different and sometimes conflicting ways: a smarter, context-aware, clarification-seeking agent can make group search feel easier and more satisfying, but may also introduce new trust and completeness concerns that a plain search engine doesn't have.

## How the approach works

The study is a controlled, within-pairs comparison. Each of the 40 pairs completed four different open-ended collaborative search tasks, cycling through all four conditions — Google Search, SearchAgent, QAAgent, and CoSearchAgent — so every pair experienced every tool. The researchers logged behavioral data (such as how long pairs stayed engaged with each tool) and collected post-task Likert-scale ratings covering dimensions like perceived usefulness, completeness of information, time savings, workload, trust, and satisfaction.

## Human study or evaluation design

This is a real, controlled human-subjects experiment, not a simulation: 80 real student participants were organized into 40 real pairs, and every pair used every one of the four systems on matched collaborative search tasks, allowing direct within-pair comparison across conditions.

## Participants and study setting

80 students, working in 40 pairs. The study was run as a structured lab-style experiment (not a long-term field deployment), with each pair working through four tasks, one per condition.

## Experiments or benchmarks

There is no pre-existing public benchmark here — the tasks are custom-built, open-ended collaborative search tasks designed for this study. The "benchmark," in effect, is the four-way comparison itself: Google Search vs. SearchAgent vs. QAAgent vs. CoSearchAgent.

## Main results

According to third-party-indexed excerpts of the paper (this session could not fetch the full PDF directly), CoSearchAgent — the most agentic, clarification-seeking condition — ranked highest on five of seven measured dimensions, including usefulness, completeness, time savings, workload reduction, and overall satisfaction. It significantly outperformed QAAgent specifically on completeness, outperformed SearchAgent specifically on workload reduction, and outperformed both other agent conditions on overall satisfaction. Agent-assisted conditions also reportedly sustained engagement longer than plain Google Search.

## Effects on human performance, trust, workload, safety, or decision quality

The authors report (per indexed excerpts) that LLM-based agents reduced participants' perceived workload and helped sustain collaboration between the two humans, compared to manual search. At the same time, the same sources note that LLM-based agents raised completeness and trust concerns relative to conventional tools — suggesting the ease an agent provides doesn't automatically translate into participants feeling equally confident the information is complete or dependable. Exact statistical details (significance levels, effect sizes for every comparison) could not be independently confirmed from the sources available to this session.

## What is genuinely new

The authors describe this as the first systematic empirical comparison of LLM-based agents against conventional search tools specifically in a *collaborative*, multi-human search setting — most prior LLM-agent research evaluates a single user interacting with an agent, not two people jointly relying on one.

## Limitations and open questions

- The sample is a single-institution convenience sample of students, which may not generalize to other populations, work contexts, or more experienced searchers.
- This session could not retrieve the paper's full PDF directly (the arXiv network path was unavailable), so exact survey-item wording, full statistical tables, and the authors' own stated limitations section are not independently confirmed — the summary above relies on third-party search-indexed excerpts.
- No public code repository was found for this specific study (the authors have a separate, earlier open-source CoSearchAgent demo, but it is not confirmed to be the exact system tested here).
- It remains unclear exactly what drove the reported "completeness and trust concerns" for agent-assisted conditions, and whether those concerns would persist or shift with longer-term use.

## Practical implications

For anyone building chat-based or workplace collaboration tools, the suggested takeaway is concrete: a search agent that actively tracks shared conversational context, grounds its answers in retrieved sources, and is willing to ask a clarifying question — rather than silently guessing or just listing raw search results — appears to improve how a *group*, not just an individual, experiences search. But that same richer agent may need extra design attention to address trust and completeness concerns, perhaps by surfacing its sources more transparently or explaining its confidence.

## Why you should care

This paper is a reminder that most "AI agent helps a human" research studies one person and one agent — but a lot of real decision-making happens in pairs and groups. The result here, that different flavors of the same underlying technology (retrieval-only vs. direct-answer vs. clarification-seeking) produce meaningfully different collaborative outcomes, is a useful, concrete data point for anyone designing group-facing AI assistants, not just single-user copilots.

---

*Note on sourcing: this session's network access blocked direct retrieval of the arXiv PDF/HTML pages. The summary above is built from search-engine-indexed excerpts of the paper and should be cross-checked against the full text at the paper link above before being treated as a complete or verbatim account of the authors' methods, statistics, or stated limitations.*
