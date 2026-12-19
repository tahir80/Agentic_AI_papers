# When AI Can Hack, Should Humans Still Be in the Room? A Field Test of LLM-Assisted Penetration Testing

**Paper title:** Beyond Automation: How LLMs Change Human Penetration Testing
**Authors:** Zhuocheng Yu, Jiawei Zhang, Junyi Zhu, Junqiang Li, Weihong Han, Fengwei Zhang (author order as listed on the arXiv page; institutional affiliations not independently confirmed in this session)
**Publication date:** 2026-11-26 (arXiv v1, cs.CR; cross-listed cs.AI)
**Venue:** arXiv preprint (peer-reviewed venue, if any, not confirmed in this session)
**Paper link:** https://arxiv.org/abs/2611.35470
**Code link:** Not available (no repository found during this session's research)
**Project page:** Not available
**Date added:** 2026-12-19

> **A note on sourcing:** this session's network access to arxiv.org (and to other external document hosts, including academic APIs and mirror sites) was blocked by the environment's network policy, so the primary PDF could not be opened directly. This summary is built entirely from multiple independent web-search results that quote or paraphrase the paper's abstract and results (including arXiv's own indexed abstract text, third-party paper-mirror/summary sites, and a Chinese-language security-news write-up), cross-checked against each other for consistency. The paper itself is a freely available arXiv preprint. Headline figures below — 167 survey respondents, 40 participants in 20 matched pairs, 85% wanting continued human involvement, the autonomous-agent reference run's "22 valid findings / score 76" — were consistent across independently retrieved sources, but exact statistical tests, effect sizes, and author affiliations could not be verified against the primary text and are marked "Not available" where unconfirmed.

---

## The problem the paper addresses

Penetration testing ("pen testing") is the practice of professional security experts attacking a computer system on purpose, with permission, to find the holes before a real attacker does. Large language models are increasingly good at the technical skills pen testing requires — reading code for flaws, suggesting attack commands, even running whole multi-stage attacks on their own. That raises a blunt question the paper's title poses directly: as these tools get more *automated*, does that mean testing can become more *autonomous* — i.e., does the human tester become less necessary? This paper is an attempt to answer that question with evidence rather than speculation.

## Why this problem matters

Security testing is a high-stakes, trust-sensitive activity: a tester who wanders outside the agreed boundaries of a test ("scope") can cause real damage or legal exposure, and a tester who misses a real vulnerability leaves an organization exposed. If organizations assume that a capable-looking AI tool means they can reduce human oversight, and that assumption is wrong, the fallout shows up as missed vulnerabilities, scope violations, or false confidence in test results. Getting the human/AI division of labor right in this specific, consequential domain is a concrete test case for a much bigger question other industries face too.

## What makes the system agentic

The paper studies LLM-based tools that are already woven into the penetration-testing workflow — analyzing targets, proposing next steps, and generating testing actions — rather than a single question-answering chatbot. Critically, alongside the human-paired conditions, the authors also run a separate **autonomous-agent reference condition**: the same LLM configuration operating completely on its own, independently planning and carrying out a multi-stage penetration test from start to finish without a human directing each step. That autonomous run is explicitly evaluated as an agent (its own findings are scored and compared), which is what anchors this paper in "agentic AI" territory rather than ordinary chatbot use.

## How humans and the AI agent collaborate

The core comparison is between two conditions run on matched pairs of participants: an **LLM-Available** condition, where testers could call on LLM-based tools whenever they wanted during a real testing task, and a **Human-Only** condition, where they could not. A community survey of 167 practitioners supplied a wider, practice-level view of how testers and LLMs currently divide labor in the field, and the researchers additionally analyzed the logged human–LLM interaction and execution traces from the controlled study to see *how* people actually used the tool, not just whether using it helped.

## What role the human plays

In the LLM-Available condition, the human tester stays in charge of the actual engagement: deciding when to consult the LLM, interpreting and validating what it suggests, and bearing responsibility for staying within the authorized scope of the test. In the survey, practitioners reported their real-world habits and opinions — in particular, the large majority who said humans should keep a role even if fully autonomous testing became technically possible.

## What role the AI agent plays

As a collaborator, the LLM acts as an on-demand technical aid — available to analyze aspects of the target and propose testing actions the human can choose to use or ignore. As a stand-alone agent in the reference condition, it is the one deciding what to attack next, executing those steps, and reporting what it found, with no human steering it along the way.

## How control, initiative, and decisions are shared

The human retains initiative in the main comparison: the LLM is a resource the tester pulls in, not a system that pushes work onto the tester. The paper frames its core practical question as how to allocate *decision authority* between humans and LLMs in this setting, and specifically names **evidence validation** and **scope control** as functions that need a human in the mix even as LLM technical capability rises — control is shared, but unevenly, with the human still holding the final say on what gets acted on and where the boundaries are.

## The paper's main idea

The authors' headline argument, captured in the title, is that **automation does not imply autonomy**: an LLM tool becoming more capable at discrete technical tasks does not, by itself, mean the overall activity can or should be run without a human. Capability and appropriate human involvement are separate questions, and this paper treats that gap as the thing worth measuring directly.

## How the approach works

The study combines three strands: (1) a community survey of 167 penetration testers on current LLM use and attitudes toward autonomy; (2) a controlled experiment with 40 participants in 20 matched pairs, split between the LLM-Available and Human-Only conditions on the same testing task; and (3) an analysis of the human–LLM interaction logs and execution traces generated during the controlled study, used to understand *how* assistance changed behavior, not just outcomes. A separate autonomous-agent run using the same LLM configuration was scored as a reference point for what the LLM could do entirely on its own.

## Human study or evaluation design

This is a genuine human-subjects study on two fronts: a large self-report survey of real practitioners, and a controlled, matched-pairs experiment in which real people actually performed penetration-testing tasks (with or without LLM assistance) rather than a simulated or hypothetical scenario.

## Participants and study setting

167 respondents took part in the community survey. The controlled experiment recruited 40 participants, arranged into 20 matched pairs (one member of each pair in the LLM-Available condition, one in Human-Only), who carried out penetration testing in a defined test environment. This session could not confirm further demographic, recruitment, or compensation details, or the exact duration/target systems used, from the sources available.

## Experiments or benchmarks

There is no public, pre-existing benchmark leaderboard involved; this is a purpose-built controlled study comparing the two conditions on the same testing task(s), supplemented by the community survey and the separate autonomous-agent reference run.

## Main results

LLM-assisted (LLM-Available) testers produced **more valid security findings** and achieved **broader penetration** of the target than unassisted (Human-Only) testers — but they also engaged in **more out-of-scope testing**, i.e., actions that strayed beyond the boundaries the engagement was supposed to respect. The survey separately found that LLM-based tools are already in wide use across the testing workflow, that human verification and intervention remain common in practice even where LLMs are heavily used, and that 85% of respondents said humans should stay involved even if fully autonomous testing were technically feasible. The autonomous-agent reference run, left to work alone, produced 22 valid findings and a reported score of 76 — but found nothing at all on the internal parts of the target network, a concrete illustration of where an unsupervised agent's coverage broke down.

## Effects on human performance, trust, workload, safety, or decision quality

The paper's central human-related outcomes are **performance** (more valid findings, broader coverage with LLM assistance) and **safety/scope compliance** (more out-of-scope testing with LLM assistance) — a genuine trade-off, not an unambiguous win. The survey result on attitudes toward autonomy (85% favoring continued human involvement) is a trust/preference finding reported by the authors as self-report data, distinct from the behavioral results of the controlled experiment itself.

## What is genuinely new

The combination is the distinctive contribution: pairing a large practitioner survey about *attitudes* toward LLM autonomy with a controlled, matched-pairs experiment measuring *actual behavioral change* (more findings, more coverage, more overreach) when real testers use LLM assistance on a real task — and anchoring both against an autonomous-agent run that shows concretely where letting the LLM act entirely on its own falls short (the missed internal-network findings).

## Limitations and open questions

By the authors' own apparent framing, as relayed through secondary sources: the controlled study used a single test environment, a single LLM configuration, and (per one secondary summary) an eight-hour testing window, which limits how far the specific numbers generalize to other tools, targets, or longer engagements. This session could not verify the exact statistical tests, effect sizes, or full discussion/limitations section against the primary PDF, and author institutional affiliations beyond the author names themselves are not independently confirmed here.

## Practical implications

For security teams adopting LLM-based testing tools, the clearest takeaway is that these tools are additive, not substitutive, for human judgment right now: they appear to genuinely expand what a tester finds and reaches, but they also appear to loosen the grip on staying inside agreed boundaries. That argues for explicit **evidence-validation** and **scope-control** mechanisms built around LLM-assisted testing — the same technical capability gains that make a tool worth adopting are the ones that make unsupervised scope creep more likely, not less.

## Why you should care

Penetration testing is a sharply-defined, already-regulated activity where "the AI got more capable" and "it's now safe to remove the human" are being treated, in this paper's framing, as two different claims rather than one. That distinction — automation is not autonomy — is likely to generalize well beyond security testing to any domain where organizations are tempted to read rising LLM capability as a green light to pull humans out of the loop.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"Beyond Automation: How LLMs Change Human Penetration Testing"** (arXiv 2611.35470, Nov 26 2026) — **Selected.** Human–AI collaboration relevance 5/5 (the paper's core question is exactly how decision authority, verification, and scope control should be split between human testers and LLM tools/agents). Strength of real human evaluation 5/5 (a 167-respondent practitioner survey *and* a controlled, matched-pairs experiment with 40 real participants performing an actual testing task — not a simulated-user proxy). Agentic AI relevance 4/5 (LLM tools embedded throughout a multi-step technical workflow, plus a separately scored autonomous-agent reference run that independently plans and executes a full multi-stage penetration test; the main human-paired condition leans more "assisted" than "fully autonomous," which is why this isn't scored 5/5). Methodological quality 4/5 (mixed-methods: survey + controlled matched-pairs experiment + interaction-trace analysis, though confined to a single test environment, time window, and LLM configuration). Practical relevance 5/5 (directly actionable for how security organizations should govern LLM-assisted testing today). Recency 3/3 (posted within the last 30 days). Selected because it was the only candidate this run combining a clearly agentic LLM system, a real and fairly large human-participant evaluation, and a central, well-evaluated human–AI collaboration question.
2. **"Evaluating Human Intervention to Mitigate Methodological Homogenization in AI-Assisted Research"** (arXiv 2612.13140, ~Dec 8 2026) — Rejected. Strong agentic relevance (studies AI coding agents such as Codex and Claude Code making autonomous research-methodology decisions) and directly concerns human checkpoints/intervention, but the paper's own stated caveat is that its "human" conditions have **no live researchers** — they apply the recorded past choices of human teams through rules the agent itself applies, not real-time human intervention. This fails the project's real-human-evaluation requirement and is not itself a new human-oversight mechanism, so it does not qualify for the "no human-subject study" exception either.
3. **"Human or AI? Partner identity and social-relational differences in collaboration"** (arXiv 2612.08725, Dec 5 2026) and its companion **"A person-centred approach to human-agent collaboration"** (arXiv 2612.26126, Dec 16 2026) — Rejected. A real, reasonably large human study (241 participants, controlled between-subjects design), but the "AI" is an LLM chatbot partner in a symmetric, purely conversational ranking task (the NASA Moon Survival Task) with no tool use, multi-step planning, or autonomous action — agentic AI relevance is too weak (well under this project's 3/5 minimum) despite the strong human-evaluation component.
4. **"Beyond Better Ideas: How Human-AI Collaboration Shapes Scientific Ideas and Human Perceptions"** (arXiv 2610.30568, Oct 22 2026) — Rejected. A real, longitudinal human study (teams producing and revising research proposals under Human+Human vs. Human+AI conditions), but available sources give no indication the "AI" side involves multi-step tool use or autonomous action rather than a conventional generative-writing assistant; also outside the last-30-days recency window.
5. **"Within the MDT Room: Situated Multidisciplinary-Team-Grounded Agent Debate for Clinical Diagnosis" (MDTRoom)** (arXiv 2603.28393, ~Mar 2026) — Rejected. Genuinely agentic (a multi-agent LLM debate system simulating a clinical multidisciplinary team) and includes a real clinician study (12 participants with relevant clinical backgrounds, measuring control, engagement, and cognitive load), but it is far outside the recency window and its participant count and documented rigor are smaller than this run's winner.
6. **"Sustainable Intervention Points: A Framework for Designing High-Leverage Human Roles in AI Pipelines"** (arXiv 2612.20213, Dec 12 2026) — Rejected. A timely, directly relevant framework for designing human-oversight roles in AI pipelines, but its hypotheses (e.g., that high-leverage interventions outperform low-leverage ones) are presented as proposed, not tested — there is no empirical evaluation, simulated or real, in the available sources, so it cannot compete with a winner that has an actual human study.

The selected paper was chosen because it was the only candidate this run combining (a) an unambiguously agentic LLM system — tools embedded in a real multi-step security workflow plus an independently scored autonomous-agent run, (b) a real, fairly substantial human-subjects evaluation (167-person survey plus a 40-participant controlled experiment), and (c) a central, well-evaluated human–AI collaboration question (how to allocate decision authority, verification, and scope control between human testers and LLM tools) with a genuinely two-sided result — LLM assistance helped testers find more while also making them more prone to scope overreach — rather than a simple "AI helps" story.
