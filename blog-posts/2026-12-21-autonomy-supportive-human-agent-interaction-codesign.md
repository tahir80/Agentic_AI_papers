# How Should an AI Agent Decide When to Ask, When to Act, and When to Back Off?

**Paper title:** Towards Autonomy-Supportive Human-Agent Interaction: A Co-Design Study with HCI and NLP Researchers
**Authors:** Yumeng Wang, Yuchen Wu, Yi Evie Zhang, Yuanhao Zhang, Ge Wang (affiliations not independently confirmed from the paper itself)
**Publication date:** 2026-12-21 (arXiv v1, cs.HC)
**Venue:** Accepted to CHI 2027 (ACM CHI Conference on Human Factors in Computing Systems); arXiv preprint ahead of publication
**Paper link:** https://arxiv.org/abs/2612.35811
**Code link:** Not available
**Project page:** Not available
**Date added:** 2026-12-31

> **A note on sourcing:** This session's network policy blocks direct access to arxiv.org and the mirrors that host this paper, so the primary PDF could not be opened directly. This summary is built from several independent web-search passes that surfaced the abstract, methodology details, and findings quoted or paraphrased from the paper itself and from third-party paper-indexing sites, cross-checked against each other for consistency. Where a count or detail could only be partially confirmed (noted inline), please check the paper directly before citing it.

---

## The problem the paper addresses

As LLM-based agents take on more real work for people — drafting emails, writing code, booking things, running multi-step tasks — someone has to decide, at every step, whether the agent should just go ahead, check in first, or stop and hand control back. Today, the mechanisms that do this (confirmation prompts, progress logs, "ask before you act" settings, and so on) were invented separately by different research communities and different product teams, with no shared vocabulary or framework. This paper asks: what would it actually take to design human-agent interaction that supports a person's autonomy — their ability to judge and steer delegated work — rather than just bolting on more oversight controls?

## Why this problem matters

Oversight features are proliferating almost as fast as agents themselves: permission dialogs, activity logs, "are you sure?" pop-ups, dashboards for watching multiple agents at once. But more oversight isn't automatically better. Too many checkpoints can overwhelm a person and defeat the point of delegating work in the first place; too few can leave them unable to catch mistakes or understand what the agent is doing. Getting this balance wrong at scale — across the many agentic products now shipping — risks either agents nobody can meaningfully supervise, or oversight so heavy that people stop using the delegation they were promised. A shared, lifecycle-wide way of thinking about these design choices could help both researchers and product teams avoid reinventing (or missing) the same tradeoffs.

## What makes the system agentic

The paper's subject matter is squarely about LLM-based agents that plan and carry out multi-step tasks on a person's behalf rather than just answering questions — the kind of system that decides when to ask the user something, when to propose a plan, when to go ahead and execute, when to verify its own work, and when to defer back to the human. The authors first ran a scoping review of the HCI and NLP literature (2022–2025) to build a taxonomy of these "autonomy-supportive mechanisms," organizing them into design probes spanning the full lifecycle of an agent's action loop. Those probes, grounded in real mechanisms from existing agent research and products, were then the material participants worked with directly.

## How humans and the AI agent collaborate

Rather than studying one specific deployed agent in action, the paper studies how people who design and research these systems think the collaboration *should* work across many possible agents and contexts. Participants were walked through design probes representing mechanisms at different points in an agent's lifecycle — asking before acting, proposing a plan for approval, executing with the option to interrupt, verifying its own output, and deferring a decision to the human — and asked to evaluate, critique, and extend them for different use cases.

## What role the human plays

In this study, the "human" role is twofold: participants are themselves domain experts (HCI and NLP researchers) acting as design collaborators, reasoning about how an *end user* would want to retain judgment and control over delegated work. They evaluated existing autonomy-supportive mechanisms, surfaced practical tradeoffs (for instance, the risk that oversight tools pile up and become a burden rather than a help), and proposed new interventions tailored to specific contexts and risk levels.

## What role the AI agent plays

The agent is represented by its lifecycle of actions: asking, proposing, executing, verifying, and deferring. Rather than a single fixed behavior, the paper treats the agent as something whose autonomy can be dialed up or down at each of these steps, and investigates how that dial should be set and who should control it.

## How control, initiative, and decisions are shared

The central framing is that autonomy-supportive interaction is not simply "humans approve everything" or "agents act unsupervised" — it is a continuous calibration of initiative across the agent's action loop. According to the authors' reporting, a large majority of participants (reportedly 15 of 17, per the arXiv text) described this as calibrating whether the agent should ask, propose, execute, verify, or defer at each step, rather than picking one fixed mode of operation for an entire task.

## The paper's main idea

The authors argue that supporting a person's autonomy when working with LLM agents requires coordinated design choices across three layers at once — the underlying model's behavior, the agent's workflow structure, and the interaction/interface design — rather than treating any one of these as sufficient on its own. Their taxonomy organizes existing mechanisms into (reportedly) 12 design mechanisms across five non-exclusive functional categories, intended as a shared vocabulary that HCI and NLP researchers, and product designers, can use together.

## How the approach works

1. **Scoping review:** The authors searched the HCI and NLP literature (roughly 2022–2025) using terms combining "autonomy," "trust," and "personalization" with "human-AI" or "human-agent," to catalog existing mechanisms for supporting user autonomy in agent interaction.
2. **Taxonomy construction:** They organized what they found into a lifecycle-wide taxonomy spanning model behavior, agent workflow, and interaction design, including categories such as multi-agent orchestration mechanisms for coordinating human oversight across teams of agents.
3. **Design probes:** They turned taxonomy entries into concrete design probes — representative examples of each mechanism type.
4. **Co-design sessions:** They ran structured sessions with HCI and NLP researchers who examined the probes, discussed real trade-offs, and proposed new mechanisms or refinements for specific contexts.

## Human study or evaluation design

This is a qualitative co-design study, not a controlled experiment with a working deployed agent and a measured task outcome. There is no comparison condition (e.g., with vs. without a given mechanism) and no quantitative performance, trust, or workload score reported from end users interacting with a live system. The "evaluation" is researchers' structured, probe-grounded reasoning about design tradeoffs — closer to expert elicitation than to an outcome study. The authors themselves reportedly frame the contribution as design recommendations distilled from this process, not as evidence that any specific mechanism measurably improves outcomes.

## Participants and study setting

17 real participants, specifically HCI and NLP researchers (reported breakdown: 6 from HCI, 6 from NLP, 3 with both backgrounds), recruited as domain experts rather than end users or crowdworkers. Sessions were conducted as structured co-design workshops using the lifecycle design probes described above, not as a lab task with a working agent or a field deployment.

## Experiments or benchmarks

There is no benchmark, deployed system, or task-completion experiment in this paper. The "material" participants worked with was the set of design probes drawn from the scoping-review taxonomy, not a live agent executing tasks.

## Main results

- Participants converged on a view of autonomy as the ability to judge and shape delegated work without being overwhelmed by oversight — not simply having more controls available.
- A large majority of participants (reportedly 15 of 17) described the key design challenge as calibrating, at each step of an agent's action loop, whether it should ask, propose, execute, verify, or defer — rather than fixing one mode for an entire task.
- Participants surfaced a tension the authors call "oversight overload": piling on more confirmation, logging, or review mechanisms can burden the user without actually giving them more meaningful control (one secondary source reports this concern from roughly 14 of 17 participants, though this count could not be independently confirmed against the arXiv original).
- The authors translate these qualitative findings into design recommendations spanning model development, agent workflow design, and interaction design.

## Effects on human performance, trust, workload, safety, or decision quality

**Important distinction:** the paper does not measure these outcomes empirically. There is no reported change in task performance, measured trust, workload score, safety incident rate, or decision quality, because no end users interacted with a working agent under different conditions. What the paper offers instead are the *design recommendations and conceptual risks* (such as oversight overload) that domain experts identified as likely to affect these outcomes in systems built using these mechanisms. Any claim about actual effects on trust, workload, or safety would be the authors' hypothesis or recommendation, not a demonstrated experimental result.

## What is genuinely new

- A taxonomy that explicitly spans the full lifecycle of an agent's action loop (ask/propose/execute/verify/defer) and ties together mechanisms from model behavior, workflow design, and interaction design — three layers that are usually discussed separately.
- Treating "autonomy support" as a design target in its own right, distinct from oversight or safety alone, with its own failure mode (oversight overload) rather than assuming more checkpoints are strictly better.
- Using domain-expert co-design, grounded in a systematic literature-derived taxonomy, as the method for surfacing these tradeoffs — rather than, for example, building one new oversight interface and testing it against a baseline.

## Limitations and open questions

- **No end-user or task-outcome evaluation:** the findings rest on expert judgment and proposals during structured sessions, not on measured behavior, performance, or outcomes from people actually using an agent under these mechanisms.
- **Participant pool:** all 17 participants were HCI/NLP researchers — informed, expert proxies for end users, not the general public, domain practitioners outside tech research, or the people who would actually rely on these agents day to day.
- **Scoping review window:** the literature review covers roughly 2022–2025; mechanisms introduced very recently, including in late 2026 systems, may not be captured in the taxonomy.
- **Self-reported "oversight overload" counts** (e.g., 14 or 15 of 17 participants) come from secondary sources and could not be independently verified against the arXiv original in this session; treat exact figures as approximate pending direct verification.
- The paper does not test whether its design recommendations, if implemented, actually reduce oversight overload or improve calibrated trust in practice — that would require a follow-up empirical study.

## Practical implications

For teams building agentic products — coding assistants, computer-use agents, multi-agent orchestration tools — this paper offers a vocabulary and checklist for where in an agent's action loop to insert autonomy-supportive mechanisms (and where not to), plus an explicit warning against assuming that stacking more confirmation and logging mechanisms automatically improves user control. It's most useful as a design-stage reference, not as evidence that any particular mechanism works.

## Why you should care

If you've ever found an AI tool's constant confirmation prompts more annoying than reassuring — or, conversely, worried that an agent moved too fast without checking in — this paper is about exactly that tension, and about building a shared way to talk about it across the model, the workflow, and the interface. It won't tell you that a specific fix works, but it lays out, carefully, what "working" would even mean, and the people doing the lie-detecting here are the researchers who build these systems for a living.

---

*Claims distinguished in this summary:* the taxonomy, the probe method, and the recruitment of 17 HCI/NLP researchers are the authors' documented methodology; the "ask/propose/execute/verify/defer" calibration finding and the "oversight overload" concern are the authors' reported qualitative findings (with the exact participant counts flagged as not independently verified); the absence of any quantitative trust/workload/performance measurement is a limitation noted in this summary, since the paper is explicitly a co-design study rather than an outcome evaluation. No claim is made here that the designed mechanisms were shown to improve human-agent collaboration in practice — only that domain experts believe the proposed framework identifies the right design levers.
