# DiscoveryAgent: A Framework for Scientist-centric Agentic AI

**Authors:** Owen Queen, Ioana Ciuca, Emma Dann, Jean Somalwar, Carine You, Steven Dillmann, Viraj Manwadkar, Evan Gorrell, Harrison G Zhang, Jonathan K Pritchard, Risa H Wechsler, James Zou (per-author affiliations not independently confirmed from the paper itself; secondary sources describe the group as Stanford-led with co-authors at UC Berkeley, UCSF, and SLAC — not independently confirmed)
**Publication date:** 2026-11-16 (arXiv id 2611.21950, v1)
**Venue:** arXiv preprint; the Stanford project page lists it only as a preprint, no peer-reviewed venue confirmed. (Note: a differently-titled paper, "Approval Is Not Discovery: When Can a Model of the Scientist Steer a Discovery Agent?", appears in the NeurIPS 2026 program — this is a related but *separate* work and should not be conflated with the paper summarized here.)
**Paper link:** https://arxiv.org/abs/2611.21950
**Code link:** https://github.com/owencqueen/DiscoveryAgent-code
**Project page:** https://discoveryagent.stanford.edu/
**Date added:** 2026-12-07

> **A note on sourcing:** arXiv.org and the Stanford project page were both unreachable from this research session's network (outbound fetches to those domains are blocked at the network level, confirmed via a direct connection test). This summary is therefore built from web-search-grounded excerpts of the paper's abstract, HTML introduction, and reported results, plus independent third-party summaries (a technical blog, aggregator sites, a GitHub issue discussion). Facts below reflect what those excerpts report; anything not confirmed is marked as such, and numbers that disagreed across sources (for example, two different "error-detection multiplier" figures) are reported with that discrepancy flagged rather than silently resolved. Readers should verify specifics against the full PDF directly.

---

## The problem the paper addresses

AI systems can now write code, run analyses, and generate scientific hypotheses largely on their own. But a fully autonomous "AI scientist" creates an obvious worry: if it runs unsupervised for many steps, how does a human expert know whether its conclusions are actually sound, and how does the expert get to redirect it before it wanders down a wrong path? The paper frames this directly as a central design tension: AI agents can assist scientific research, but balancing autonomous investigation against a scientist's ability to inspect and redirect ongoing work remains unresolved. DiscoveryAgent is the authors' attempt to build a system where neither side wins by default — the agent can work independently, but the scientist retains real, structured points of control.

## Why this problem matters

Scientific claims that turn out to be wrong are costly — in wasted follow-up experiments, retracted papers, and misdirected resources — and an AI system that can generate large volumes of plausible-looking analysis faster than anyone can manually check it makes that risk worse, not better. At the same time, simply forcing a human to review every line of code and every statistical choice an agent makes defeats the purpose of using an agent to accelerate discovery in the first place. Getting the balance right — enough autonomy to be useful, enough oversight to be trustworthy — is exactly the kind of problem that determines whether "AI for science" becomes a reliable research partner or a source of hard-to-catch errors at scale.

## What makes the system agentic

DiscoveryAgent is squarely agentic by the working definition used here: it is built around an LLM-driven research loop that runs over multiple "rounds," in which the system (1) proposes or receives a hypothesis, (2) autonomously writes and executes code, runs statistical analyses, and produces results, (3) maintains a persistent, checkpointed record of its work (a round report, accumulated memory, a checkpoint trace, and the evolving codebase), and (4) is evaluated on real scientific outcomes (benchmark rankings, downstream predictive performance), not on single-turn text output. A separate **audit agent** performs its own multi-step investigation — interrogating the checkpointed trace to trace claims back to their source, reproduce analyses, and surface likely errors — which is itself a second, independent agentic process layered on top of the first.

## How humans and the AI agent collaborate

The system is explicitly structured around a recurring human checkpoint. After each research round, control returns to the scientist, who can accept the agent's current hypothesis, edit it, or replace it before the next round begins — the authors call the version where this happens "DA-Steer." In an alternative "DA-Auto" mode, the system instead picks its own next hypothesis without that human input, which the paper uses as a direct point of comparison. Separately, when scientists need to check an agent's completed research trace for errors, they can do so either by manual review of the code and report alone, or with the help of the audit agent, which flags suspicious claims for the human to verify.

## What role the human plays

The scientist acts in two distinct capacities: as a **director**, choosing, editing, or discarding the agent's proposed hypotheses between rounds rather than letting the system run unchecked for the whole investigation; and as a **reviewer/auditor**, inspecting checkpointed traces (with or without the audit agent's help) to catch errors before they propagate into a claimed finding. The authors describe the appropriate scope of this role with a specific analogy: supervising the agent is like supervising an early-stage graduate student — competent at scoped execution, but needing guidance on high-level direction and occasional correction of its own unwarranted assumptions.

## What role the AI agent plays

Two agent roles are distinguished in the system. The **research agent** autonomously executes a scientific investigation round: writing code, running statistical tests, and producing a hypothesis-driven analysis, continuing on its own between human checkpoints. The **audit agent** performs a separate, independent check: given a checkpointed trace, it re-traces claims, attempts to reproduce the analyses behind them, and flags likely errors for the human to inspect — described by the authors as a mechanism for "scalable oversight," i.e., letting a human get useful error-detection coverage without re-deriving every result by hand.

## How control, initiative, and decisions are shared

Initiative is split round by round rather than continuously: the agent has full execution control *within* a round (writing code, running analyses without step-by-step human approval), while the human's initiative is concentrated at the boundaries between rounds (steering the next hypothesis) and at review time (deciding whether to trust a result, optionally with audit-agent assistance). This is a coarse-grained, checkpointed form of shared control — closer to periodic course-correction than to constant supervision — and the paper's own comparison between scientist-steered (DA-Steer) and fully autonomous (DA-Auto) runs is designed specifically to measure what that human initiative is worth.

## The paper's main idea

**Claim by the authors:** scalable, trustworthy AI-driven science requires neither full autonomy nor exhaustive manual review, but a combination of (a) structured scientist steering of hypotheses between research rounds and (b) a checkpointing-plus-audit-agent mechanism that gives human reviewers a scalable way to catch errors in an agent's completed work. The paper presents DiscoveryAgent as an implementation of both pieces together, tested across several real scientific domains and backed by both automated benchmarks and a human study of the audit mechanism.

## How the approach works

Each research round begins with a hypothesis (either scientist-selected/edited, or in autonomous mode, proposed by a hypothesis-generation agent). The research agent then investigates it — writing and running code, producing results — and the round's output is checkpointed: a report, the agent's accumulated memory, a full execution trace, and the current codebase are all preserved. Control then returns to the scientist, who can steer the next round. Independently, the audit agent can later interrogate any checkpointed trace — tracing specific claims back through the recorded steps and attempting to reproduce the underlying analysis — to surface claims that don't hold up, without requiring the human reviewer to manually redo the work from scratch.

## Human study or evaluation design

**Demonstrated in the paper (per available excerpts), in two parts:**
1. **Domain case studies with scientist steering:** real scientific investigations were run in astronomy (a variable-star classification task, and a separate extragalactic astronomy case), economics, functional genomics, and protein variant-effect prediction, comparing scientist-steered (DA-Steer) against autonomous (DA-Auto) runs where applicable.
2. **A controlled audit-agent study:** according to a third-party summary (not independently confirmed against the paper itself), scientists were split into two small groups — a "Code" group given only code and a report to review manually, and an "Audit" group additionally given access to the audit agent — and asked to find deliberately inserted errors in research traces within roughly a one-hour session.

## Participants and study setting

The domain case studies involved real domain scientists (astronomer, economist, geneticist) steering the system on genuine research questions in their fields — described in the paper's introduction and in secondary case-study write-ups, though exact headcounts per domain are not available from the sources used here. For the audit-agent comparison, a third-party summary reports a small sample of scientists split into two four-person groups (eight total); this headcount is **not independently confirmed** from the arXiv paper itself and should be verified against the full text. No further demographic detail (seniority, institutional affiliation, discipline mix) is available from the sources used for this summary.

## Experiments or benchmarks

- **StarEmbed** (astronomy): used to evaluate DiscoveryAgent's variable-star classifier against other baselines, reportedly in autonomous mode.
- **ProteinGym**: a large published benchmark of protein variant-effect prediction baselines, used to position DiscoveryAgent's scientist-steered protein model against prior methods, including other AI-scientist systems.
- **Economics and functional-genomics case studies**: real open-ended research questions in each domain, run under scientist steering, with specific documented failure modes (see Limitations below) rather than a single pass/fail metric.
- **Synthetic error-injection audit test**: 50 claims drawn from research traces produced by three different AI-scientist systems, with 25 deliberately corrupted, used to test the audit agent's ability to detect injected errors (an automated test of the audit agent, separate from the human study).

No public dataset release beyond the linked code repository is confirmed from the sources used here.

## Main results

**Demonstrated in the paper (per available excerpts):**
- DiscoveryAgent's autonomous run reportedly produced the best variable-star classifier among the baselines evaluated on StarEmbed.
- With scientist steering, DiscoveryAgent's protein variant-effect predictor was outperformed by only 1 of 106 reported ProteinGym baselines — i.e., it ranked at or near the top of a large, established benchmark, ahead of other AI-scientist systems included in the comparison.
- The paper's introduction states that expert-steered DiscoveryAgent (DA-Steer) outperforms an autonomous run of DiscoveryAgent (DA-Auto) — direct evidence, per the authors, that human steering added value over full autonomy in their tests.
- The automated audit-agent test reportedly reached an F1 of about 0.965 at identifying synthetically injected errors specifically within DiscoveryAgent's own traces (performance against the other two systems' traces is not confirmed from the sources used here).
- On the human side: a third-party summary reports that scientists given access to the audit agent found valid errors at several times the rate of scientists doing manual review alone — one source cites roughly 9×, another cites 14× — a discrepancy that is **flagged, not resolved**, pending a direct read of the paper's results section.

## Effects on human performance, trust, workload, safety, or decision quality

**Demonstrated in the paper (per available excerpts):** scientists equipped with the audit agent detected substantially more deliberately inserted errors than scientists doing unaided manual review of the same code and reports — a direct, outcome-based measure of how a collaboration mechanism (audit-agent assistance) changed human error-detection performance, not just a self-reported preference. **Also reported:** in real case studies, scientist steering changed what the system actually produced (DA-Steer outperforming DA-Auto), and audit review caught substantive scientific errors — such as a biologically meaningless grouping of genes in the genomics case, and an overreach into causal-style claims in the economics case — that were not visible while the analysis was running and only surfaced under review. **Not demonstrated in the available excerpts:** no quantified trust, workload (e.g., NASA-TLX), or satisfaction instrument is reported; the human evaluation is centered on objective error-detection outcomes rather than subjective experience measures. **Our interpretation:** this is one of the more concrete, outcome-based demonstrations in the broader "human oversight of agentic science" literature — it measures what oversight-with-tooling actually catches, rather than only how people say they feel about an agent — but the small reported sample (on the order of single digits per group) and the reliance on a controlled, time-boxed task limit how far the error-detection multiplier should be generalized to open-ended, higher-stakes research review.

## What is genuinely new

- A system that puts **scientist steering between research rounds** and **a separate audit agent for post-hoc review** together as two distinct oversight mechanisms, rather than relying on either constant human monitoring or a single end-of-task approval step.
- A direct empirical comparison of **scientist-steered versus fully autonomous** runs of the same underlying system on real scientific tasks, rather than only comparing an agent against a human baseline.
- An outcome-based measurement of oversight value — how many actual errors a human scientist catches with versus without audit-agent assistance — instead of a purely qualitative or preference-based evaluation of a human-AI interface.
- Real domain case studies (astronomy, economics, functional genomics, protein biology) that surface concrete, documented failure modes of agentic science (a biologically meaningless gene grouping; an unwarranted slide from descriptive to causal-style claims), which grounds the paper's oversight argument in specific, inspectable examples rather than abstract risk.

## Limitations and open questions

- The headline "scientists collaborating with audit agents identify Nx more valid errors" claim is reported inconsistently across secondary sources (9× in one place, 14× in another); this summary cannot resolve the discrepancy without a direct read of the paper's results section.
- The audit-agent human study appears to involve a very small number of participants (on the order of four per group, per a third-party summary not independently confirmed) over a short, roughly one-hour session — a useful proof of concept, but not evidence of effects at the scale or diversity of real-world peer review.
- No quantified trust, workload, or subjective-experience measure is reported for the human participants; the human evaluation is outcome-only (errors found), so it is silent on, for example, whether audit-agent assistance changes reviewer confidence calibration or effort.
- The paper's own case studies document the system overstepping appropriate scientific inference (e.g., veering into causal-inference-style claims in the economics case) and making crude, meaningless groupings (the genomics paralog-family example) — the authors present these as evidence *for* the need for their oversight mechanisms, but they are also evidence that the underlying research agent's judgment is not yet reliable without that oversight.
- No peer-reviewed venue is confirmed; this is currently an arXiv preprint, and a separately titled NeurIPS 2026 paper on a related topic ("Approval Is Not Discovery") should not be confused with this work.
- This summary relies on secondary, search-indexed excerpts rather than a direct read of the full PDF, because arXiv and the project's own site were both unreachable from this session's network; readers should verify specifics (exact participant counts, exact result figures, full author affiliations) against the paper directly.

## Practical implications

For teams building AI systems meant to assist real scientific or technical research, this paper offers a concrete design pattern: separate "doing the work" from "checking the work" into two different agentic roles (a research agent and an audit agent), checkpoint everything so review doesn't require re-deriving results from scratch, and give the human expert a defined, recurring point of control (between rounds) rather than either constant babysitting or a single rubber-stamp approval at the end. The reported error-detection gains from audit-agent assistance — however the exact multiplier is eventually confirmed — suggest that tooling built specifically to help humans *audit* agentic research output, rather than tooling that only helps the agent *produce* it faster, may be an undervalued investment for anyone deploying agentic AI in consequential, correctness-sensitive domains.

## Why you should care

As agentic AI systems move from writing code to actually running scientific investigations — proposing hypotheses, executing analyses, and reporting findings — the question of whether a human expert can meaningfully stay in control stops being theoretical. This paper is a recent (November 2026), concrete attempt to answer that question with real scientists, real research domains, and a real (if small) measurement of how much an oversight mechanism actually helps catch errors, rather than just asserting that "a human will supervise it." The results so far are promising specifically because they are outcome-based rather than purely attitudinal — but the small human sample and some unresolved figures mean this is better read as an early, encouraging data point than a settled case for how AI-assisted science should be governed.
