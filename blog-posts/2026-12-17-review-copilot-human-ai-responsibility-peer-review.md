# Who's Really Responsible for a Peer Review — You or the AI That Helped Write It?

**Paper title:** From AI Reviewers to Evidence Assistants: Quantifying the Human-AI Responsibility Boundary in Peer Review
**Authors:** Zhouyang Wang, Minjun Zhu, and additional co-authors (17 authors total; full author list and affiliations not independently confirmed from the sources used)
**Publication date:** 2026-12-17 (arXiv v1, cs.CL/cs.AI; one secondary source lists 2026-10-21, which could not be reconciled — treat the exact date as approximate pending direct verification)
**Venue:** Accepted to EMNLP 2026 (Main Conference)
**Paper link:** https://arxiv.org/abs/2612.25241
**Code link:** Not available
**Project page:** Not available
**Date added:** 2027-01-01

> **A note on sourcing:** This session's network policy blocks direct access to arxiv.org and its mirrors, so the primary PDF could not be opened directly. This summary is built from several independent web-search passes that surfaced the abstract, methodology, and findings quoted or paraphrased from the paper and from third-party paper-indexing sites, cross-checked against each other for consistency. Some headline statistics (e.g., exact score deltas in the controlled study) could not be retrieved through search and are reported here only in the qualitative form the sources gave; please check the paper directly before citing precise numbers.

---

## The problem the paper addresses

Peer review — the process where experts judge whether a scientific paper is sound enough to publish — is under real strain. There are more paper submissions than ever, and not enough willing, qualified reviewers to go around. So people have started using AI to help write reviews, and some conferences have even experimented with AI reviewers that produce a full review on their own. This paper asks a pointed question: when an AI writes part or all of a peer review, who should actually be accountable for what that review says — the AI, or the human reviewer whose name is on it? And more practically, what should the AI be allowed to do, and what should stay firmly in human hands?

## Why this problem matters

A bad peer review can sink a good paper or wave through a flawed one. If AI quietly writes reviews that look polished and confident but miss real flaws, or if a human reviewer leans too heavily on an AI's judgment without checking it, the quality (and trustworthiness) of the entire scientific publishing system is at stake. The paper argues that before AI is let loose as an autonomous reviewer, the field needs to understand precisely where AI actually helps and where it doesn't — instead of assuming "more AI involvement = better reviews" or, in the opposite direction, banning AI assistance altogether.

## What makes the system agentic

The AI reviewer system in this paper isn't a single-shot "summarize this paper" prompt. According to the sources reviewed, it works through a paper and produces structured, evidence-grounded outputs: it gathers supporting evidence for its claims, organizes candidate concerns about the paper, and synthesizes this into a review-like artifact — the kind of multi-step, goal-directed process (read → gather evidence → identify issues → draft critique) that distinguishes an agentic system from a plain chatbot answer. The authors compare this AI reviewing process directly against real human reviewers at scale, and then build a second system — **Review Copilot** — that puts that same evidence-gathering and critique-drafting machinery inside a human-controlled workflow.

## How humans and the AI agent collaborate

The paper studies collaboration in two complementary ways. First, it's a large-scale comparison: 600 real submissions to ICLR 2026, 2,231 real human reviews, and 3,600 AI-generated reviews of the same papers, analyzed side by side for how useful, well-calibrated, and substantively broad each kind of review was. Second — and this is the part that most directly tests human-AI collaboration rather than just AI capability — the authors built Review Copilot, a workspace where the AI's evidence and candidate critique points are offered to a human reviewer as material to work with, not as a finished product. The reviewer inspects each AI-generated point and can accept it, edit it, or reject it outright before anything goes into the final review.

## What role the human plays

In Review Copilot, the human reviewer stays firmly in charge of the final product: they read the AI's suggested evidence and critiques, decide what's solid and what isn't, revise wording and emphasis as they see fit, and — crucially — enter the review's score and recommendation themselves. The AI never submits a score or a verdict on its own behalf. The human is the one whose judgment the final review reflects, and whose name carries accountability for it.

## What role the AI agent plays

The AI's job, in the authors' framing, is to be an "evidence assistant" rather than an autonomous reviewer: it reads the paper, pulls together supporting evidence for potential concerns, and drafts candidate critique points for the reviewer to consider. It does the labor-intensive first pass of combing through a paper for possible issues, but it doesn't get the final word on whether those issues actually matter or how severe they are.

## How control, initiative, and decisions are shared

This is a clearly human-led design, not an equal partnership: the AI can propose, but only the human can dispose. Every piece of AI-generated content in Review Copilot passes through an explicit accept/edit/reject gate before it can influence the review that gets submitted. The paper's title — "quantifying the human-AI responsibility boundary" — captures this directly: the authors aren't just building a tool, they're trying to measure exactly how much of the intellectual work in a "human+AI" review actually traces back to the human versus the AI, and whether that division produces a better result than either working alone.

## The paper's main idea

The authors argue that AI should support peer review by collecting evidence and organizing concerns under human control, not by acting as an autonomous reviewer that hands down independent scores and recommendations. Their large-scale comparison finds that while AI-generated reviews can be professional and immediately actionable, they fall short of independent human judgment in some important ways: their severity ratings track system-specific quirks rather than the paper's actual issues, they don't add much real diversity of perspective across a review panel, and their critiques still need a human to adjudicate whether they're actually valid. The fix the authors propose isn't "use less AI" — it's to redesign the collaboration so the AI does the evidence-gathering and the human does the judging.

## How the approach works

1. **Large-scale archival comparison:** The authors gathered 600 ICLR 2026 submissions along with 2,231 real human-written reviews and generated 3,600 AI reviews of the same papers, then measured each set on how usable the feedback was, how well-calibrated the numerical ratings were, how much breadth of perspective a whole review panel provided, and how well claims were grounded in actual evidence from the paper.
2. **Identifying AI reviewers' weaknesses:** From this comparison, the authors characterize where AI reviews look good on the surface (professional tone, concrete and actionable-sounding points) but fall short in ways that matter (inconsistent score calibration across AI "systems," limited added diversity of opinion, critiques that need independent verification).
3. **Building Review Copilot:** Based on these findings, they designed a workflow that keeps AI confined to the evidence-gathering and candidate-critique role, and routes every AI output through human review before it can affect the final review text, score, or recommendation.
4. **Controlled reviewer-in-the-loop study:** They then tested Review Copilot with real, experienced reviewers to see whether this human-gated design actually produces better reviews than either unaided human reviewing or standalone AI reviewing.

## Human study or evaluation design

The key human-AI collaboration evidence comes from a controlled study in which real, experienced AI-conference reviewers used Review Copilot to produce reviews, compared against standalone baselines (reviews without this AI-assisted, human-gated workflow). This is a genuine human-subject evaluation of a working system, not a simulation or a survey about a hypothetical tool — reviewers actually used Review Copilot to review real papers and produced real reviews that the authors then scored.

## Participants and study setting

According to the clearest sources found, the controlled study recruited **10 anonymized, experienced AI-conference reviewers**, each of whom completed four reviews using Review Copilot, producing 40 "Human+AI" reviews in total for comparison against baseline conditions. (One secondary aggregator reported a much larger figure — "275 reviewers across 411 papers" — but this could not be reconciled with the more detailed and internally consistent 10-reviewer/40-review description, and may conflate this controlled study with the separate 600-submission archival comparison; treat the larger figure as unconfirmed.)

## Experiments or benchmarks

There isn't a public, named benchmark here — the "dataset" is the authors' own collection of 600 real ICLR 2026 submissions with their accompanying real human reviews and generated AI reviews, plus the 40 reviews produced in the controlled Review Copilot study. No public release of this dataset or the Review Copilot code was found in the sources used.

## Main results

- Across the large-scale comparison, AI-generated reviews could be professional and immediately actionable on the surface, but their severity/quality ratings were tied to which underlying AI system produced them rather than to the paper's actual merits, they contributed limited extra diversity of perspective to a review panel, and their critiques still needed a human to check before being trusted.
- In the controlled study, reviews produced through Review Copilot (human + AI evidence assistant, human-gated) scored higher on actionability, evidence support, and professionalism than standalone baseline reviews, according to the authors — while the human reviewer still authored the actual score and recommendation in every case.
- The authors frame this as evidence that the productive division of labor is "AI gathers and organizes evidence, human judges and decides" rather than "AI reviews independently."

## Effects on human performance, trust, workload, safety, or decision quality

The paper's central human-related outcome is about **decision quality and accountability structure**, not about speed or workload in the sources reviewed: human-gated AI assistance (Review Copilot) produced reviews judged more actionable, better evidence-supported, and more professional than unassisted standalone baselines, while keeping the human reviewer as the sole author of scores and recommendations — i.e., preserving clear human accountability for the judgment calls even as the AI did supporting work. The sources used did not report a quantified workload measure (e.g., time-on-task or a NASA-TLX-style scale) or a trust-calibration metric for this specific controlled study; those may exist in the full paper but could not be confirmed here.

## What is genuinely new

- A large, directly comparable dataset of real human reviews and AI reviews of the *same* real conference submissions (rather than AI reviews of papers nobody human actually reviewed), used to characterize concretely where AI reviewing falls short of human judgment (score calibration, panel diversity, need for adjudication).
- Reframing the design question from "should AI review papers?" to "exactly which parts of reviewing should be AI's job and which must stay human?" — and building a system (Review Copilot) around that specific division of labor rather than around full AI autonomy.
- Empirically testing that human-gated division of labor with real experienced reviewers doing real reviewing work, rather than only studying AI-only review quality in isolation.

## Limitations and open questions

- The controlled reviewer study (the part that most directly tests human-AI collaboration) used a comparatively small number of real reviewers — about 10, by the clearest source found — completing 40 reviews; this is a modest sample for strong generalization.
- Exact statistical results (effect sizes, significance tests) for the "actionability, evidence support, and professionalism" improvements could not be retrieved through the searches used for this summary; the qualitative direction of the finding is reported by the authors, but precise magnitudes should be checked in the paper directly.
- No workload, time-cost, or trust-calibration measurement for the Review Copilot condition was found in the sources used, even though these are natural questions for a human-in-the-loop tool meant to be adopted in practice.
- The paper does not appear to test whether this division of labor holds up outside peer review (e.g., other expert-judgment settings with similar "evidence vs. verdict" structure) — that's a natural follow-up.
- Code and data release status is unconfirmed from the sources used; reproducibility for other researchers is currently unclear.

## Practical implications

For conference organizers and publishers experimenting with AI-assisted reviewing, this paper offers a concrete design principle rather than a blanket "for" or "against" AI in peer review: route AI toward the evidence-gathering, paper-combing, and candidate-critique-drafting work it's reasonably good at, and keep the human reviewer as the one who edits, accepts, rejects, and ultimately signs their name to the score and recommendation. That's a very different product design than either "fully automated AI reviewer" or "AI completely banned," and it's backed by a real comparison showing where full AI autonomy currently falls short.

## Why you should care

If you've ever wondered whether "an AI helped write this review" means the AI is secretly making the call on whether your paper gets in, this paper is a direct, evidence-based answer for one well-studied case: in the system the authors built and tested, it's explicitly designed so the AI can't make that call — it can only hand a human reviewer better raw material to make it well. Whether that division of labor generalizes to other high-stakes expert-judgment settings (grant review, hiring, medical second opinions) is exactly the kind of question this paper's method — measure the gap, then engineer the division of labor around it — could be reused to answer.

---

*Claims distinguished in this summary:* the 600-submission/2,231-human-review/3,600-AI-review archival comparison and its qualitative findings (AI reviews professional/actionable but with calibration, diversity, and adjudication weaknesses) are the authors' documented methodology and reported findings; the Review Copilot system design (AI as evidence assistant, human as final decision-maker) is the authors' documented system; the ~10-reviewer/40-review controlled study and its direction of improvement (actionability, evidence support, professionalism) are the authors' reported experimental results, with exact statistics not independently confirmed here; the "275 reviewers/411 papers" figure from one secondary aggregator is flagged as unreconciled and not relied upon; the framing of this as a genuine test of human-AI collaboration (rather than AI capability alone) is this summary's own interpretation, based on the human-gated accept/edit/reject workflow the authors describe.
