# When a Diagnosis Agent and a Doctor Think Together: Does It Actually Help?

**Paper title:** Human–AI Co-reasoning for Clinical Diagnosis with Evidence-Integrated Language Agent
**Authors:** Zhongzhen Huang, Yan Ling, Hong Chen, Ye Feng, Li Wu, Linjie Mu, Shaoting Zhang, Xiaofan Zhang, Kun Qian, Xiaomu Li (affiliations not independently confirmed from the sources used in this session)
**Publication date:** 2026-03-11 (arXiv v1, cs.CL)
**Venue:** arXiv preprint; peer-reviewed venue not confirmed
**Paper link:** https://arxiv.org/abs/2603.10492
**Code link:** Not available (no maintained public repository found during this session's research)
**Project page:** Not available
**Date added:** 2026-12-23

> **A note on sourcing:** this session's network policy blocked direct access to arxiv.org and to every mirror/aggregator tried (alphaxiv, export.arxiv, ResearchGate, opentrain.ai, etc.), so the primary PDF could not be opened directly. This summary is built from multiple independent secondary sources (search-engine excerpts of the arXiv abstract/HTML, and third-party paper-indexing sites quoting the paper's results) cross-checked against each other. The qualitative picture below — a retrieval-equipped diagnosis agent tested against real physicians of different seniority, in both serial and concurrent collaboration conditions, with an explicit automation-bias warning — was consistent across sources. A few specific numbers conflicted between secondary sources and are flagged as unconfirmed below; please check the paper directly before citing precise statistics.

---

## The problem the paper addresses

Diagnosing a rare or unusual disease is hard, and the people most likely to see such a case first — residents and junior specialists — are also the ones most likely to miss it, because they simply haven't encountered it before. Large language model "diagnosis agents" that can search medical literature and reason over evidence are increasingly proposed to help. But it's one thing to show that an AI agent can diagnose cases well on its own in a benchmark; it's another to show that pairing it with an actual physician, in the ways physicians would really use it (either checking their own guess against it, or consulting it while still forming that guess), measurably helps — without quietly teaching physicians to just defer to the machine.

## Why this problem matters

Misdiagnosis of rare conditions is a well-documented patient-safety problem, and junior physicians carry a disproportionate share of that risk simply through inexperience. If an AI agent can narrow that experience gap, that is a meaningful safety win. But diagnostic AI tools are already known to produce "automation bias" — people start trusting a confident-sounding AI answer even when it's wrong — so any claim of benefit has to be weighed against that risk. This paper tries to measure both sides at once, with real physicians, rather than assuming collaboration is automatically good because the AI's standalone score is high.

## What makes the system agentic

The system, called PULSE, is not a single-shot question-answering model. It pairs a reasoning-oriented large language model with a scientific-literature search tool and uses it to retrieve and integrate external medical evidence into a multi-step diagnostic reasoning process, rather than answering from memorized knowledge alone. That combination — a goal (reach a correct diagnosis), multi-step reasoning, and an external tool-use action (literature retrieval) feeding back into the reasoning — is what makes PULSE an agent in this project's sense, evaluated on diagnostic accuracy as an agent rather than as a plain chatbot.

## How humans and the AI agent collaborate

The paper studies two distinct collaboration workflows rather than just comparing "human alone" to "AI alone":

- **Serial collaboration:** the physician first reaches their own diagnosis independently, then reviews PULSE's output (including its retrieved evidence) and has the chance to revise their answer.
- **Concurrent collaboration:** the physician receives PULSE's assistance while still in the process of forming their initial diagnosis, rather than only afterward.

In both conditions, the physician retains the final call on the diagnosis; PULSE's role is to supply a candidate diagnosis plus the literature evidence behind it, at a different point in the physician's own reasoning process depending on the workflow.

## What role the human plays

Real physicians — a senior specialist, junior specialists, and residents — are the ones making the actual diagnostic decision in every condition. Across the study they diagnose challenging cases on their own, then (in the collaboration conditions) decide how much weight to give PULSE's suggestion and evidence, either before or after they've already committed to a view of their own, and either keep their own answer, revise it, or adopt the agent's.

## What role the AI agent plays

PULSE acts as an evidence-gathering, reasoning partner: it retrieves relevant scientific literature, reasons over the case, and produces a candidate diagnosis together with the supporting evidence trail — the same output regardless of whether it's being consulted before or after the physician's own judgment. It does not have the final say in either workflow; its job is to put a well-evidenced second opinion in front of the physician at a given moment in their reasoning.

## How control, initiative, and decisions are shared

Decision authority stays with the physician throughout — PULSE never overrides a diagnosis. What shifts between the two conditions is *when* the agent's input enters the physician's reasoning: in serial mode it arrives after the physician has already committed to an answer (a check on a formed opinion), while in concurrent mode it arrives while the opinion is still being formed (an input to the process itself). The paper reports that this timing difference matters for how closely the physician's final answer tracks the agent's: concurrent collaboration is associated with a lower correlation between the physician's and the agent's answers than serial collaboration, without a corresponding drop in the physician's accuracy — suggesting physicians in the concurrent condition used the agent's input more as one input among several, rather than either ignoring it or simply copying it.

## The paper's main idea

Rather than asking only "how accurate is the agent," the authors argue the more useful question for real deployment is "how does working with the agent change what the physician actually does with their own reasoning" — and that this answer depends on *when*, in the physician's own reasoning process, the agent's evidence is introduced. A single "human-AI accuracy" number collapses a design choice (serial vs. concurrent) that the authors show behaves differently.

## How the approach works

The authors built a benchmark of 82 diagnostically challenging endocrinology case reports, deliberately including both common and ultra-rare presentations. They had PULSE diagnose all 82 cases on its own, and separately had a senior specialist, eight junior specialists, and eight residents diagnose cases without AI help. They then ran the serial and concurrent collaboration conditions with (a subset of) these physicians to see how access to PULSE's output, at different points in their reasoning, changed their diagnoses relative to their own unaided answers.

## Human study or evaluation design

This is a real-physician comparative study, not a simulated-user benchmark: physicians of three distinct experience levels diagnosed the same case set unaided, and then a subset went through structured serial and concurrent collaboration sessions with the agent on the same or comparable cases, so the paper can compare unaided, agent-alone, and two different human-AI collaboration conditions against each other.

## Participants and study setting

Reported participants: one senior specialist, eight junior specialists, and eight residents (17 real physicians in total), evaluated on 82 endocrinology case reports. This session could not independently confirm their institutional affiliation(s), recruitment process, or the exact subset of physicians who went through the serial vs. concurrent collaboration sessions — those details would need the full paper.

## Experiments or benchmarks

The core artifact is the 82-case endocrinology benchmark itself (built from real case reports spanning common and ultra-rare presentations), used both as a standalone accuracy test (PULSE vs. unaided physicians at each experience level) and as the substrate for the serial/concurrent human-AI collaboration sessions. No separate public leaderboard or external benchmark suite is reported.

## Main results

On standalone (unaided) performance, secondary sources consistently report PULSE reaching 57.32% Top@1 accuracy, well above unaided residents (23.41%) and unaided junior specialists (34.63%), and competitive with the senior specialist's Top@1/Top@4 performance. Accuracy for junior specialists and residents fell further as case rarity increased (one source reports a Spearman correlation of ρ = −0.311, p = 0.0044 for the senior specialist's accuracy against case rarity), while PULSE's accuracy held up better on rarer cases. In the collaboration conditions, AI assistance is reported to have measurably changed physicians' diagnostic reasoning and raised accuracy toward specialist-level performance for less experienced physicians, with concurrent collaboration showing lower agent-physician answer correlation than serial collaboration without a corresponding accuracy loss. **One caveat:** a secondary source also quotes a different, higher set of collaboration-condition accuracy figures (senior specialist ~82.9%, junior specialists ~57.6%, residents ~30.7%) whose exact condition (which collaboration mode, Top@1 vs Top@4) could not be confirmed against the primary text in this session — treat these specific numbers as unconfirmed rather than as this paper's headline result.

## Effects on human performance, trust, workload, safety, or decision quality

The clearest, best-corroborated human-related finding is a **decision-quality** one: less experienced physicians (junior specialists, residents) benefited more from AI assistance than the senior specialist did, and the benefit depended on *how* the AI was consulted — concurrent exposure to the agent's reasoning changed physicians' own process (lower agent-physician correlation) without costing them accuracy, which the authors read as evidence the agent was being used as an input to reasoning rather than a replacement for it. Set against that, the authors explicitly flag **automation bias** as a real risk surfaced by the collaboration conditions — physicians's trust in a confident AI output is not free of the danger of over-reliance, even though the measured accuracy effects in this study were positive. The paper does not report a separate instrument for workload or subjective trust beyond this qualitative risk framing, as far as this session's sources show.

## What is genuinely new

Most AI-diagnosis papers report a single number for "AI + human" accuracy. This paper's distinctive contribution is isolating *when* the AI's input enters the physician's reasoning (before vs. after the physician's own initial judgment is formed) as its own variable, showing that this timing choice changes how much physicians rely on the agent's answer (measured via agent-physician correlation) even when it doesn't change their accuracy — a more structural, human-reasoning-process-aware way of studying human-AI diagnostic collaboration than an aggregate accuracy comparison.

## Limitations and open questions

By the authors' own apparent framing, as relayed through the secondary sources checked: the benchmark covers a single medical specialty (endocrinology) and a modest number of cases (82) and physicians (17 total), which limits how far the findings generalize to other specialties or larger physician samples. This session could not fetch the primary PDF, so exact statistics for the collaboration conditions, the full study protocol (how physicians were assigned to serial vs. concurrent sessions, whether within- or between-subjects), and the authors' own stated caveats could not be independently verified — and one set of headline collaboration-accuracy figures found in secondary sources could not be reconciled with others, so those specific numbers should be checked against the paper before being cited. Open questions the paper appears to flag include how to design collaboration workflows that capture the "concurrent" condition's apparent benefit (more independent-looking reasoning without an accuracy cost) while actively guarding against automation bias.

## Practical implications

For anyone building or deploying diagnostic-support agents in clinical settings, the practical takeaway is that *how* the tool is slotted into a clinician's workflow — consulted while still forming a view, versus consulted only to check an already-formed view — is not a minor UX detail. It appears to change how independently the clinician actually reasons, which matters for both the upside (catching what the clinician alone would miss) and the downside (automation bias) of these tools. The paper also suggests such tools may do the most good for less experienced clinicians on rarer presentations, which is where diagnostic error risk is already concentrated.

## Why you should care

This paper studies exactly the kind of human-AI collaboration this project tracks: a real tool-using reasoning agent, real physicians of different experience levels, two genuinely different collaboration designs (not just "with AI" vs. "without"), and a result that is neither a simple "AI helps" nor "AI hurts" story — it is a specific, mechanism-level finding about *how* the moment of AI consultation shapes human reasoning, accuracy, and reliance, including an explicit warning about automation bias. That is a more useful and more honest kind of evidence than a single human+AI accuracy number for anyone deciding how to actually deploy such a system.

---

### Candidate comparison and selection rationale

Candidates compared in this run (scored 0–5 unless noted, per this project's rubric: Human–AI collaboration relevance / Strength of real human evaluation / Agentic AI relevance / Methodological quality / Practical relevance / Recency 0–3):

1. **"Human–AI Co-reasoning for Clinical Diagnosis with Evidence-Integrated Language Agent"** (arXiv 2603.10492, submitted 2026-03-11) — **Selected.** Human–AI collaboration relevance 4/5 (two distinct collaboration workflows — serial and concurrent — are deliberately designed and compared, with the physician retaining the decision and the agent's evidence entering reasoning at a varied point; this is a studied collaboration mechanism, not just a side-by-side accuracy table). Strength of real human evaluation 4/5 (17 real physicians across three experience levels — senior specialist, junior specialists, residents — diagnosing real case reports both unaided and in collaboration conditions; sample is modest and single-specialty). Agentic AI relevance 4/5 (a literature-retrieval tool integrated into multi-step diagnostic reasoning, evaluated as an agent on diagnostic accuracy, not a single-shot chatbot). Methodological quality 4/5 (controlled comparison across experience levels and case rarity, with correlation statistics reported; full protocol and some headline numbers could not be independently verified due to this session's network restrictions). Practical relevance 5/5 (speaks directly to a live patient-safety question — does AI assistance help the physicians most likely to miss rare diagnoses — and flags automation bias as a concrete deployment risk). Recency 1/3 (submitted March 2026, roughly nine months before this run; no stronger-scoring, more recent candidate with a comparable real-human-collaboration study was found despite an extensive search). Selected as the strongest candidate that clears both this project's minimum bars (collaboration relevance ≥4/5, agentic relevance ≥3/5) while combining a genuinely agentic tool-using system with a real, multi-condition physician study.
2. **"From Tool to Teammate: A Randomized Controlled Trial of Clinician-AI Collaborative Workflows for Diagnosis"** (medRxiv/npj Digital Medicine, 2026) — Rejected despite an excellent human evaluation (a randomized controlled trial with 70 real clinicians comparing AI-first vs. AI-second diagnostic workflows against traditional resources). The system is a custom GPT engaging in conversational diagnostic synthesis; no confirmed evidence of multi-step tool use, external actions, or an agentic architecture beyond conversational exchange was found, so agentic AI relevance (~2/5) did not clear this project's minimum bar.
3. **"What to Delegate, What to Preserve: Human Preferences for Agentic AI Across Everyday Life and Work"** (arXiv 2611.09730, Nov 2026) — Rejected. Recent and squarely about delegation preferences, but it is a preference-survey study (what people say they would want to delegate), not an evaluation of people actually working with a built agentic system — agentic AI relevance and the "real collaboration, not hypothetical preference" bar are both too weak (~1-2/5).
4. **"Following Delegation Traces to Study Human Oversight in Interaction with Multimodal AI"** (arXiv 2610.21948, XAI.it 2026 workshop paper) — Rejected. On-topic (delegation and human oversight) but its empirical setting is Video Question Answering — judging a single AI output — rather than oversight of a multi-step, tool-using agent acting in an environment; agentic AI relevance is borderline (~3/5) and it is an early-stage workshop paper without confirmed quantitative collaboration results.
5. **"Principled Human-AI Collaboration in Agentic Workflows"** (arXiv 2611.01566, submitted 2026-11-01) — Rejected. A genuinely agentic setting (generate-verify workflows with statistical delegation rules) and strong methodological contribution, but the "human evaluation" is expert grading used only to calibrate a verifier threshold before deployment — humans serve as annotators/calibrators, not as studied collaborators — which this project's rubric explicitly excludes from counting as a real human–AI collaboration evaluation (~2/5).
6. **"Cooperation Bench: Tools Are Easy, People Are Hard"** (arXiv 2612.15271, Dec 2026) and **"RealCLI: Toward a Unified Evaluation of Human-Agent Collaboration for CLI Agents"** (arXiv 2610.22507, Oct 2026) — Rejected. Both are recent, well-built benchmarks explicitly about human-agent collaboration, but both use a scripted/simulated "user" rather than real human participants, which this project's rubric explicitly excludes.
7. **"A person-centred approach to human-agent collaboration: User heterogeneity and the role of partner identity"** (arXiv 2612.26126, Dec 2026) — Rejected. A real, well-powered controlled experiment (N = 241) with real participants, but the task is a single conversational group-discussion/ranking exercise (NASA Moon Survival Task) with an LLM chatbot rather than a system that plans and takes multi-step actions or uses tools — agentic AI relevance too weak (~1-2/5) despite strong recency and human-evaluation quality.

The selected paper was chosen because, among the candidates found and checkable this run, it uniquely combined (a) a genuinely agentic, tool-using diagnostic system, (b) a real, multi-condition study with real physicians across experience levels, and (c) a finding that speaks directly to this project's core interest — not just whether AI assistance helps, but how the design of the collaboration (serial vs. concurrent) shapes human reasoning, reliance, and risk. Its main weaknesses are a small, single-specialty physician sample, a publication date outside the preferred last-30-days window (no stronger recent alternative was found despite comparing well over a dozen candidates), and this session's inability to fetch the primary PDF to verify every figure, which left one set of secondary-sourced numbers unreconciled.
