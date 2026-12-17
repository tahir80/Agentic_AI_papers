**Paper title:** How Many Human Approvals Can an LLM Guardrail Save? A Case Study on Production Agent Logs
**Authors:** Ryoto Miyamoto, Itsunori Watanabe (one secondary source associates the authors with Waseda University and Portus AI; this affiliation could not be independently confirmed from the arXiv abstract page itself in this session)
**Publication date:** 2026-12-14 (arXiv v1, cs.HC)
**Venue / status:** arXiv preprint; a secondary aggregator reports acceptance at the AAAI-27 Workshop on Human-AI Collaboration, which could not be independently confirmed from the arXiv listing itself
**Paper link:** https://arxiv.org/abs/2612.21585
**Code link:** Not available (one aggregator mentions associated Hugging Face artifacts, but this could not be confirmed)
**Project page:** Not available
**Date added:** 2026-12-17

> Note on sourcing: this session's network policy blocks direct access to arxiv.org and third-party mirrors, so the arXiv PDF could not be fetched directly. The summary below is built from the paper's abstract and from multiple independent secondary write-ups that quote the same headline figures (33.2% / 13.1%). Any detail not corroborated across sources is marked "Not available" or flagged as unverified, and should be checked against the full paper before being treated as final.

---

# Should an AI Decide Which of Its Own Actions Need a Human's Okay?

## The problem the paper addresses

Many companies now let AI agents take real actions — sending messages, editing records, making changes in internal systems — but only after a person clicks "approve." As agents get used more, that approval queue grows, and a human has to sit there reviewing a stream of requests, most of which turn out to be harmless. The paper asks a very concrete question: could another AI — a "guardrail" model — look at each request first and auto-approve the obviously safe ones, so the human only has to review what's actually risky?

## Why this problem matters

Human review is the main safety net keeping agentic systems from quietly causing damage, but it's also a bottleneck. If every single action needs a person's sign-off, the agent is barely faster than a human doing the work directly, and reviewers can get fatigued and start rubber-stamping requests without really checking them — a well-documented risk in human-oversight research. If a smart filter could soak up the easy decisions, people could focus their limited attention on the requests that actually need it. But if that filter makes mistakes, it could silently wave through exactly the actions a human would have blocked. This paper tries to measure that trade-off with real data instead of guessing.

## What makes the system agentic

The subjects of the study are agents running on a real, deployed "production agent platform" — systems that don't just answer questions but take tool actions in the world (the exact action types are not detailed in the sources used here, but the setup is one where agent-proposed actions must pass a human approval gate before they execute). That gate-before-execution structure — plan, propose an action, pause, get a decision, then act — is what makes this an agentic-AI setting rather than a simple chat exchange: the LLM guardrail under study is itself making a multi-step judgment call (assess the request, weigh its risk, decide approve/escalate) about another AI system's real-world actions.

## How humans and the AI agent collaborate

This is a human-oversight relationship, not a back-and-forth conversation. In the live platform, humans are the ones who decide whether each agent-proposed action may proceed; the paper is specifically about replaying those real historical decisions to ask how many of them a second AI (the guardrail) could have made safely, and how many it would have gotten wrong.

## What role the human plays

The humans in this study are the real operators of a production agent platform, in their actual job of approving or declining the agent's proposed actions. Their past decisions on 1,540 real approval requests are treated as the "ground truth" — the standard the guardrail model is measured against.

## What role the AI agent plays

Two AI systems are involved: (1) the underlying production agent, whose proposed actions generated the approval requests in the first place, and (2) the LLM guardrail under test, which is shown each request after the fact and asked to judge its risk — essentially simulating "would I have approved this myself, without bothering a human?" The authors tested guardrails built from several different commercial and open LLM families and sizes (specific model names are not confirmed in the sources used for this summary).

## How control, initiative, and decisions are shared

In the real platform being studied, the human holds the final approval authority over every logged action; the agent cannot act until a person says yes. The paper's experiment is about where that line could move — how much of that approval authority could be reassigned to an automated guardrail — without the trade-off becoming unacceptable. It's a study of adjustable autonomy at the approval-gate level, not of moment-to-moment shared control during task execution.

## The paper's main idea

The authors frame the problem as a trade-off, not a free lunch: any guardrail that saves a meaningful number of human approvals will also let through some requests that a human would have declined (a "false negative"). Refusing to ever make that mistake means barely saving any approvals at all. The paper's contribution is quantifying exactly where on that curve current LLMs land, using real historical human decisions rather than synthetic or hypothetical risk scenarios.

## How the approach works

The authors took 1,540 real approval requests that humans had already decided on a production agent platform, together with the human's original approve/decline decision for each. They replayed every request through several LLM guardrails — commercial and open models of different families and sizes — each prompted to judge the request's risk and decide whether it could be auto-approved. Comparing each model's decision against the logged human decision lets the authors compute, for every model, both how many approvals it would have skipped and how many of the human's declines it would have overridden.

## Human study or evaluation design

This is not an interactive study with people using the guardrail in real time. It is a retrospective, data-driven evaluation: real human approval/decline decisions, already recorded during actual use of a production agent platform, are used as a reference standard against which different LLM guardrails are scored. The "human-AI collaboration" being measured is the oversight relationship that already existed in production — the paper studies whether an AI could safely take over part of that existing human role.

## Participants and study setting

The "participants" are the real human operators of a production agent platform, captured indirectly through their logged decisions — not recruited lab participants and not crowdworker annotators labeling data for training. Demographic details, the platform's domain, and the number of distinct human decision-makers are not available from the sources used for this summary.

## Experiments or benchmarks

There is no pre-existing public benchmark reused here; the dataset is 1,540 real approval requests drawn from one production agent platform's logs, with the paper's own contribution being the evaluation protocol applied to that data. It is not confirmed whether this dataset has been publicly released.

## Main results

According to the paper's abstract and corroborating secondary summaries:
- The strongest guardrail model tested would have auto-approved (skipped human review on) **33.2%** of the 1,540 requests.
- In doing so, it would also have let through **13.1%** of the requests that humans had actually declined — i.e., actions a human reviewer judged risky enough to block.
- If a guardrail is tuned to make zero such mistakes (never overriding a human decline), it saves almost no approvals at all — the authors describe this as the two goals being fundamentally in tension.
- One secondary summary reports that close to half of the strongest model's mistaken approvals were a single recurring category — routine daily client reports — that the prompt had instructed the model to treat as ordinary external communication, suggesting some of the errors trace to how the guardrail was instructed rather than to a fundamental model limitation. **This detail is from a secondary source and could not be independently verified against the paper's own text.**

## Effects on human performance, trust, workload, safety, or decision quality

The paper's framing is about workload and safety, not a measured change in human behavior over time (no before/after test of human reviewers is reported in the sources used here). Its finding is that reducing human approval workload by roughly a third is achievable with current LLMs, but not for free: it comes bundled with a real, measured safety cost (13.1% of a human's actual "no" decisions being silently overridden). The authors appear to treat this as a design-time trade-off for anyone deploying such a guardrail, rather than as evidence that any specific operating point is safe — a question practitioners would still need to decide based on how costly a missed decline is in their own setting.

## What is genuinely new

As far as the sources used for this summary indicate, the novel contribution is using real human approval decisions from an actual deployed agent platform — rather than synthetic risk scenarios or crowd-sourced labels — as the ground truth for evaluating LLM guardrails, and explicitly quantifying the savings-versus-false-negative trade-off across multiple models. This grounds a question that is usually discussed abstractly (how much oversight can we safely automate?) in a concrete, measured number from production data.

## Limitations and open questions

- The data comes from a single production platform's logs, so the specific percentages may not generalize to other domains, action types, or organizations.
- This is a retrospective replay, not a live deployment — it doesn't test whether a guardrail would hold up under adversarial pressure, distribution shift, or changing agent behavior over time.
- Full details on the models tested, the platform's domain, and the dataset's public availability are not confirmed in the sources used for this summary; these should be checked against the full paper.
- Because this session could not fetch the arXiv PDF directly, the above figures rely on the abstract and on secondary write-ups rather than a verified read of the paper's own tables and appendices.

## Practical implications

For teams building or operating agent platforms with human-approval gates, this paper offers a concrete way to think about the question "can we automate some of this review?" — not as a binary yes/no, but as a tunable trade-off between review-workload savings and the rate of overriding a human's actual safety judgment. It also hints that some of a guardrail's mistakes may stem from how its prompt defines what counts as "safe," which suggests prompt and policy design — not just model choice — is part of the safety story.

## Why you should care

As more organizations put LLM agents in charge of real actions, "who approves what" is becoming one of the most consequential design decisions in applied AI safety. This paper puts a real number on a question that's usually debated in the abstract: today's best LLM guardrails can take a meaningful bite out of human review workload, but only by accepting that roughly one in eight of a human's actual "no" decisions would get silently overturned. That is exactly the kind of concrete, human-grounded evidence that should inform — and temper — decisions about how far to automate human oversight of agentic AI.

---

*Author's note on claims vs. evidence: the "main results" section states quantitative figures (33.2%, 13.1%) that are directly attributed to the paper's abstract and corroborated by multiple independent secondary sources. The characterization of the prompt-wording issue behind some of the model's errors is explicitly flagged above as coming from a single secondary source and is not independently verified. The "practical implications" and "why you should care" framing are this summary's own interpretation of what the finding could mean for practitioners, not a claim the paper itself makes about any specific deployment decision.*
