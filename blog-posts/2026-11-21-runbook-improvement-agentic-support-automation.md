---
title: "Human-in-the-Loop Runbook Improvement with Agentic Support Automation"
authors: "Rocker D'Antonio, Harry Xie (Amazon Web Services; D'Antonio also affiliated with Mississippi State University — affiliations as listed in secondary sources, not independently confirmed from the primary PDF)"
publication_date: "2026-11-21 (arXiv v1, cs.SE/cs.AI cross-list not confirmed); originally presented at IEEE CogMI 2025, Pittsburgh, PA, USA, November 12–14, 2025 (DOI: 10.1109/cogmi67134.2025.00046, pp. 341–351)"
venue: "IEEE International Conference on Cognitive Machine Intelligence (CogMI) 2025; arXiv preprint posted 2026-11-21"
paper_link: "https://arxiv.org/abs/2611.28441"
code_link: "Not available"
project_page: "Not available"
date_added: "2026-12-02"
---

# When the AI Fixing Your Outage Also Rewrites the Manual

## The problem the paper addresses

When something breaks in a piece of production software — a server falls over, a service starts timing out — the people who respond are usually following a "runbook": a step-by-step troubleshooting guide written by whoever dealt with a similar problem before. The trouble is that runbooks rot. Systems change, new failure modes appear, and the person on call at 3 a.m. is often the one who discovers that the written instructions no longer match reality. Fixing the runbook afterward is valuable, but it's also the first thing that gets skipped when the incident is over and everyone wants to go back to sleep.

## Why this problem matters

This isn't a niche concern — it is a universal pattern in any organization that runs software at scale. Runbooks are the institutional memory of how to fix things, and documentation that silently goes stale is a well-known source of wasted time, longer outages, and repeated mistakes. If an AI system could watch incidents happen, help resolve them, and then flag exactly where the written guidance fell short, it could keep that institutional memory current without anyone having to remember to do the chore.

## What makes the system agentic

The system described in the paper is not a chatbot that just answers questions. It is built around a large language model that:

- reads a corpus of existing runbooks and uses system-specific tools to pull in live information about the incident;
- actively guides a human operator step-by-step through mitigating a live production incident;
- afterward evaluates whether the mitigation actually worked; and
- proposes concrete edits to the runbook when it finds a gap between what was written and what actually needed to happen.

That is a multi-step, tool-using, goal-directed loop — observe, assist, evaluate, propose changes — rather than a single text response, which is why this counts as agentic AI rather than "just" an LLM assistant.

## How humans and the AI agent collaborate

The operator and the agent share the same artifact — the runbook — as their common ground. The agent doesn't act unilaterally on production systems; it coaches the human through the mitigation steps in real time, using the runbook as the shared reference point. After the incident is resolved, the agent turns critic: it checks whether its own guidance (and the existing documentation) actually matched what happened, and if not, it drafts a specific edit. According to secondary summaries of the paper, these proposed edits can be turned into a pull request a human can review, rather than being applied automatically.

## What role the human plays

The human operator is the one actually responding to the live incident — making the real decisions and taking the real actions on production systems. The agent's suggestions are advice and documentation review, not autonomous control of the infrastructure. Humans remain the ones who approve or discard proposed runbook changes, which is the paper's explicit design choice to keep the loop "explainable" and separable from the underlying agent system.

## What role the AI agent plays

The agent is a real-time coach during the incident (drawing on the runbook corpus and tools to walk the operator through mitigation) and a retrospective auditor afterward (comparing outcomes against documentation and proposing fixes). It is explicitly scoped to support and critique, not to take independent action against production systems.

## How control, initiative, and decisions are shared

Initiative is split in a clear, time-phased way: during the incident, the human retains execution control while the agent offers step-by-step guidance (a form of real-time, advisory human oversight); after the incident, the agent takes the initiative to flag documentation gaps, but the human retains the final say over whether a suggested runbook edit is adopted. This is a form of mixed-initiative collaboration with the runbook document itself acting as the shared "contract" between person and agent — a theme that echoes other papers in this collection (like TaskVM's editable task contract) but applied to long-lived documentation rather than a single task.

## The paper's main idea

The central idea is that you can use an LLM agent to close the loop on a chronic organizational problem — stale documentation — by having the same agent that helps fix the incident also be the one that notices when the fix didn't match the instructions, and drafts the correction. Keeping a human-reviewable runbook as the intermediary, rather than letting the agent act or rewrite documentation unilaterally, is presented as the key design choice for keeping the system trustworthy and auditable.

## How the approach works

Based on the available summaries, the system operates as a pipeline: (1) an incident triggers the agent, which retrieves relevant runbook sections and system-specific tool outputs; (2) the agent walks the human operator through the suggested mitigation steps conversationally; (3) once the incident is marked resolved, the agent evaluates the actual resolution path against the runbook it used; (4) if there's a mismatch — a missing step, an outdated command, an incorrect assumption — the agent drafts a specific runbook edit for human review.

## Human study or evaluation design

This is a real-world, uncontrolled field deployment rather than a lab experiment. The authors did not report a randomized control group; it is best described as a longitudinal case study of the system embedded in live operations over an extended period.

## Participants and study setting

The study ran for 17 weeks and covered 232 real production incidents handled by actual operators at the company (reported as Amazon Web Services based on the authors' affiliations). Exact operator headcount and demographics were not available from the sources this session could access.

## Experiments or benchmarks

There is no public benchmark release tied to this paper. The "experiment" is the live field deployment itself, tracked over the 17-week window with metrics around agent response latency, incident cost, and downstream effects on mean time to resolve (MTTR) and runbook revision behavior. A related companion paper by two of the same authors plus Xuan Guo, "Operational Runbooks as Living Documents" (DocEng '26), separately analyzes the resulting pattern of runbook revisions using linguistic and structural signals, and explicitly notes that the uncontrolled field setting "precludes causal attribution" — a caution that applies to this paper's findings as well.

## Main results

According to the authors (as relayed in secondary, search-indexed summaries — this session could not independently verify the primary PDF's exact wording or tables):

- The agent responded quickly during incidents: a reported median time to its first comment of about 36 seconds (95th percentile around 65 seconds).
- A reported mean per-incident cost of roughly $0.012, suggesting the approach is operationally cheap to run at scale.
- The authors describe a downward trend in MTTR associated with the system's use, but explicitly characterize their metrics on runbook-update frequency and quality as **not conclusive** — they did not find a clear, statistically confirmed improvement in how often or how well operators updated runbooks.
- Operators reportedly gave **positive anecdotal feedback**, saying the system improved on their prior workflow, though no structured trust/workload survey instrument was reported in the sources available.

## Effects on human performance, trust, workload, safety, or decision quality

The paper's own claims here are modest and worth stating precisely: the authors do **not** claim a validated, statistically significant improvement in runbook quality or update behavior — they explicitly flag that result as inconclusive. The suggestive evidence is a directional (not confirmed) reduction in MTTR and informal, qualitative positive feedback from operators. No structured workload (e.g., NASA-TLX) or trust-scale measurement was reported as part of this study based on available sources.

## What is genuinely new

The novel contribution is the **closed loop** itself: using the same agent that assists with live incident response to also audit and propose fixes to the documentation that guided that response, with a human-reviewable runbook as the shared, explainable artifact connecting the two roles. Most prior human-in-the-loop coding/ops agent work focuses on either real-time assistance or after-the-fact documentation review — rarely both, tied together through the same system and the same incident.

## Limitations and open questions

The authors themselves caution that this is an uncontrolled, single-organization field study: there's no control group, no randomization, and MTTR is affected by many factors outside the agent's control, so causal claims can't be made. The headline finding on runbook-update quality is explicitly inconclusive by the authors' own account. This session also could not fetch the arXiv PDF directly (network restrictions in this environment blocked access to arxiv.org and several mirror sites), so exact figures, operator counts, and direct quotations rely on third-party, search-indexed excerpts rather than the primary source — readers should treat specific numbers here as indicative, not verified verbatim.

## Practical implications

For engineering and DevOps/SRE teams, the design pattern here is concrete and reusable even without the specific numbers: route an LLM agent's post-incident critique through the same living document (the runbook) that it used to help during the incident, and keep a human in the approval loop for any documentation change, rather than letting the agent silently rewrite your operational knowledge base.

## Why you should care

This paper is a useful, honest data point for anyone wondering whether LLM agents embedded in real operations teams actually deliver measurable wins yet. The authors don't oversell it — they report fast, cheap agent assistance and positive anecdotal operator reaction, but are upfront that the core "does this make documentation better" question remains statistically unresolved after four months of real production use. That kind of transparency about a genuinely mixed result is itself informative for anyone evaluating similar systems.

---

*Disclosure on sourcing: this session's network access blocked direct retrieval of the arXiv PDF and several mirror sites, so this summary was assembled from third-party, search-indexed excerpts of the paper and a related companion paper rather than a full read of the primary text. Readers who need exact figures or direct quotations should consult the arXiv record directly.*
