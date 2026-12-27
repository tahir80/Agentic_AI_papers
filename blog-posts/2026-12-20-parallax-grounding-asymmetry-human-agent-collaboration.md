# When Your AI Assistant Forgets What You Just Did: Fixing the "Grounding Gap" Between Humans and Agents

**Paper title:** Parallax: Addressing Grounding Asymmetry in Human-Agent Collaboration Across Conversation and Applications
**Authors:** Haoze Guo, Haotian Li, Chengran Xu, Yifang Wang (affiliations not independently confirmed from the sources used in this session)
**Publication date:** 2026-12-20 (arXiv v1, cs.HC; revised v2 2026-12-23)
**Venue:** Accepted to CHI 2027 (per the paper's own listing; not independently cross-checked against the conference program)
**Paper link:** https://arxiv.org/abs/2612.33706
**Code link:** Not available (no repository found during this session's research)
**Project page:** Not available
**Date added:** 2026-12-27

> **A note on sourcing:** this session's network policy blocked direct access to arxiv.org and to every other site tried (alphaxiv.org, etc.), so the primary PDF could not be opened directly. This summary is built from the paper's own abstract/HTML text as surfaced through search, and from secondary sources that quote specific numbers (such as usability scores). Where a figure came only from a third-party summary rather than from text directly attributed to the paper, that is flagged below. The paper itself is a freely available arXiv preprint (open access). Exact statistics should be checked against the primary PDF before being cited elsewhere.

---

## The problem the paper addresses

Picture working with an AI assistant on a research task. You ask it to help you make sense of a pile of papers. It suggests a starting point, and then you go off and actually do the work yourself — opening a PDF reader, highlighting passages, building a network diagram in a separate tool. By the time you come back to the chat window, you understand the problem completely differently than when you started. But the agent doesn't know that. All it has is the conversation transcript from before you went off and did that work. It is, in a very real sense, stuck in the past.

The authors call this **grounding asymmetry**: the human's understanding keeps evolving through hands-on work in specialized applications (PDF readers, graph-analysis tools, spreadsheets), while the agent's understanding stays frozen at whatever was last said in the chat. The two collaborators drift apart, and the human ends up having to manually re-explain everything that happened "off-screen" before the agent can help again.

## Why this problem matters

This is not a hypothetical. Today's agentic AI assistants (coding agents, research assistants, data-analysis copilots) are explicitly designed to let people step outside the chat window and work in real applications. But almost every one of them treats the conversation log as the single source of truth about what's going on. As agents get folded into more multi-application, multi-step workflows, this mismatch between what the human now understands and what the agent still "believes" becomes a bigger and bigger source of wasted effort, frustration, and wrong guesses — exactly the kind of friction that determines whether people actually want to keep collaborating with an agent, rather than just doing the work alone.

## What makes the system agentic

Parallax is not a single-turn chatbot. It is built as a pipeline on top of a real LLM agent (the authors' baseline uses an actual coding-agent CLI, i.e., Claude running with task-relevant tools) that plans and takes multi-step action: it decides what to do next, routes work to the right application, and pulls information back in. It maintains persistent state about the task across turns and across applications, and it is evaluated the way an agent should be — on real multi-step collaborative tasks, not on a single question-answer exchange.

## How humans and the AI agent collaborate

The person and the agent share a task that spans two spaces: a conversational interface and one or more specialized applications (e.g., a PDF reader for reading papers, a network-analysis tool like Gephi for exploring data). The human does some of the work by hand inside those applications — reading, annotating, restructuring — while the agent continues to operate from the conversation side. Parallax's job is to keep these two evolving pictures of the task in sync, so that when the human returns to the conversation, the agent already "knows" what changed.

## What role the human plays

The human drives the hands-on work: reading papers, annotating documents, manipulating a network visualization, and making judgment calls inside the specialized application. They also set explicit constraints the agent must respect, and in the study, judged how useful, usable, and understandable the resulting collaboration felt.

## What role the AI agent plays

The agent plans and executes the conversational side of the task, but under Parallax it also actively re-grounds itself: it decides whether the next step needs to happen in conversation or in an application (Route), observes what happened once work occurs there (Read Back), and decides which of that information is actually relevant evidence for the current request, subject to the human's stated constraints, before acting (Ground).

## How control, initiative, and decisions are shared

This is a shared, mixed-initiative setup rather than a strict approval gate. The human has full initiative over the hands-on application work and can set constraints that bind the agent's later choices; the agent has initiative over deciding when and what to read back and ground. Neither party waits for turn-by-turn permission — instead, the system is designed so each side's independent work becomes visible and usable to the other automatically.

## The paper's main idea

Rather than treating the chat transcript as the one authoritative record of a collaboration, Parallax proposes a four-stage cycle — the **Grounding Loop** — for continuously re-establishing common ground between what the human has done in an application and what the agent believes:

- **Route:** decide whether the next step can happen in conversation or needs to happen in an application.
- **Work:** the actual task activity occurs in the specialized application (e.g., annotating a PDF, rearranging a network graph).
- **Read Back:** capture what happened in the application — interaction logs and the resulting state of the work — group related activity into coherent episodes, and derive observations (which may be purely descriptive, explicitly stated by the human, or inferred by the agent).
- **Ground:** select which of that evidence is actually relevant to the current request, respect any explicit constraints the human has set, check whether the evidence gathered is sufficient to act, and attach an explainable trace showing which evidence informed the agent's response.

## How the approach works

Parallax is implemented as a pipeline with three core mechanisms matching the loop: dynamic routing between conversation and application, a multi-layer read-back mechanism that turns raw application activity into structured, episodic observations, and a selective, explainable grounding step that filters and justifies which observations the agent actually uses. The system was informed by an initial formative study with five researchers before being built out and tested on real collaborative tasks.

## Human study or evaluation design

The authors ran an exploratory evaluation comparing Parallax against a baseline that used the same underlying LLM and the same task-relevant tools, but without the Grounding Loop — meaning the baseline agent had to be manually told, in conversation, about anything the human had done in the external application. The comparison spanned two real scientific-discovery tasks: **Literature Synthesis** and **Network Analysis**.

## Participants and study setting

Twelve real researchers took part in the exploratory evaluation: eight in the Literature Synthesis condition and four in the Network Analysis condition, in addition to the five researchers who took part in the earlier formative study that shaped the system's design. Further demographic details were not available from the sources used in this session.

## Experiments or benchmarks

There is no public benchmark here; this is a custom, task-based human evaluation. Participants used Parallax and the baseline to carry out realistic scientific-discovery work (synthesizing literature in one condition, analyzing a network/graph in the other), rating the system's usability and usefulness and reflecting on where it fell short.

## Main results

Participants rated Parallax as more usable than the baseline in both tasks. In the Literature Synthesis condition (n=8), the paper reports a mean System Usability Scale (SUS) score of 74.38 for Parallax versus 59.38 for the baseline, with six of eight participants rating Parallax higher. Secondary sources (not independently verified against the primary PDF) report an even larger gap in the Network Analysis condition (n=4): a mean SUS of roughly 86.88 for Parallax versus 47.50 for the baseline. Within the Grounding Loop itself, participants rated the four stages on a relation-level usefulness scale, with Route rated highest (M=6.46), followed by Read Back (M=6.25), Ground (M=6.02), and Work (M=5.81) — suggesting the routing and read-back mechanisms were seen as the most valuable parts of the loop.

## Effects on human performance, trust, workload, safety, or decision quality

The authors' claimed and demonstrated effect is on perceived usability and usefulness: participants found the Parallax-augmented agent clearly easier and more pleasant to work with than an otherwise identical agent lacking the Grounding Loop, largely because they no longer had to manually restate what they had already done in the external application. The paper does not appear to report objective task-outcome measures (e.g., whether the final literature synthesis or network analysis was more accurate), trust questionnaires, or workload instruments like NASA-TLX — the evidence here is about the experience of collaborating, not about downstream decision quality.

## What is genuinely new

*Authors' claim:* grounding asymmetry — the lag between a human's evolving understanding from hands-on application work and an agent's conversation-anchored understanding — is a distinct, underaddressed failure mode in human-agent collaboration, and the Grounding Loop (Route, Work, Read Back, Ground) is a general framework for closing that gap.

*Demonstrated in the paper (per available sources):* a working pipeline instantiating the loop, tested on two real scientific-discovery tasks with real researchers, showing higher perceived usability than a matched baseline without the loop, plus a breakdown of which stages of the loop participants found most valuable.

*Our interpretation:* this is a concrete, implementable answer to a problem many people already feel intuitively when using today's coding and research agents — the agent "forgetting" what you just did in your editor, browser, or notebook. Framing it as a recurring loop (rather than a one-off context dump) is a useful reusable pattern, though the evaluation here is small and exploratory rather than a definitive demonstration that it improves actual work outcomes.

## Limitations and open questions

The evaluation is small and exploratory (12 researchers total across two conditions, plus 5 in the earlier formative study), with no randomization, no blinding, and no objective task-performance metric — all findings are self-reported usability ratings. The authors themselves flag a scalability concern: as the Grounding Loop is used across longer workflows, the accumulating Read Back information becomes increasingly difficult to manage. No code or project page was found during this session's research, and this session could not fetch the arXiv PDF directly, so some numbers (particularly the Network Analysis SUS figures) rely on secondary, search-indexed summaries rather than text independently confirmed from the paper itself.

## Practical implications

For builders of any agentic tool that spans a conversational interface and external applications — coding agents, research assistants, data-analysis copilots — Parallax offers a concrete design pattern: treat re-grounding as a recurring, structured loop (decide where work happens, capture what happened there, then selectively and explainably fold it back into the agent's reasoning) rather than relying on the human to manually catch the agent up. If the usability gains reported here hold up in larger studies, this kind of design could meaningfully reduce one of the most common sources of friction in human-agent collaboration today.

## Why you should care

If you've ever gone back to an AI chat assistant after doing real work elsewhere — editing code, annotating a document, rearranging data — and had to re-explain everything before it could help you again, this paper is about exactly that annoyance, and it proposes (and tests at small scale) a concrete mechanism for an agent to stay caught up with you instead of the other way around.
