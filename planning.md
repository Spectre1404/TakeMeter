# TakeMeter — Planning Document

**Project:** AI201 Project 3 — Text Classifier for Online Discourse Quality
**Community:** r/nba (NBA subreddit comment threads)
**Author:** Shivansh Amba
**Last Updated:** June 23, 2026

A fine-tuned text classifier that evaluates discourse quality in **r/nba** by sorting
comments into three kinds of "take." This document is the spec; it is written before any
labeled data is collected.

---

## 1. Community

**What community did you choose and why?**

**r/nba** — the main NBA subreddit (millions of subscribers), with daily game threads, post-game
threads, and rolling news/discussion threads.

NBA fans argue about basketball constantly, and the community already has an *implicit, shared
vocabulary* for discourse quality — people call each other out for "hot takes," praise "film
breakdowns," and dismiss low-effort "reaction" posts. The distinctions I want to measure are not
invented by me; they map onto how regulars actually talk about each other's comments.

**Why it's a good fit for a classification task.** The discourse is:
- **Text-heavy and varied in quality** — the same thread contains a 200-word tactical breakdown
  with box-score citations, a one-line "LeBron is washed" assertion, and a "LETS GOOOO" reaction,
  often within seconds of each other.
- **Naturally tri-modal in effort** — there is a genuine, recognizable spectrum from *argues with
  evidence* → *asserts without evidence* → *just reacts emotionally*. That spectrum is the
  classification target.
- **Easy to collect at volume** — game threads and post-game threads generate thousands of public
  comments per night, so reaching 200+ labeled examples with reasonable per-label balance is feasible.

---

## 2. Labels

Three labels. They form a deliberate **effort/evidence ladder**: how much reasoning or evidence the
author put behind the basketball claim. A comment belongs to exactly one rung.

### `analysis`
> A comment that makes a **structured basketball argument backed by specific, verifiable evidence** —
> statistics, a named play/matchup, historical comparison, or tactical observation. If you removed the
> opinion, a checkable factual claim would remain.

**Examples:**
1. *"Jokić is shredding their drop coverage — he's 8-of-10 on those midrange pull-ups when the big sits
   back, and they still haven't switched to a hedge. That's the whole game right there."*
2. *"People forget the '04 Pistons had a top-2 defense by points-per-possession three years running. This
   wasn't a fluke title — they were the best half-court defense of that era and it shows in the Finals splits."*

### `hot_take`
> A **bold, confident opinion stated as fact, with little or no supporting evidence.** The claim might be
> true, but the comment *asserts* rather than *argues* — any "evidence" is vague, cherry-picked, or
> decorative rather than load-bearing.

**Examples:**
1. *"LeBron is the most overrated playoff performer of the last decade, full stop. Y'all just don't want to
   admit it."*
2. *"The Wolves are winning the title this year. Easily. It's not even close in the West."*

### `reaction`
> An **immediate emotional response to a moment or event**, with essentially no argument. The comment is
> expressing a feeling — hype, despair, shock, a joke — not making a claim about basketball that could be
> argued with.

**Examples:**
1. *"AHHHH WHAT A SHOT. I'm shaking. Game 7 baby LETS GO."*
2. *"bro I cannot watch this anymore my heart can't take it 😭"*

### Why these distinctions matter to the community
r/nba regulars actively police this ladder: "source?" / "that's just a hot take" / "this is a reaction not
analysis" are common replies. A tool that separates *argued* takes from *asserted* takes from *pure reaction*
captures exactly the quality axis the community already cares about — surfacing analysis, flagging unsupported
hot takes, and filtering noise.

---

## 3. Hard Edge Cases

The taxonomy is an effort ladder, so the dangerous boundaries are between *adjacent* rungs.

### Edge case A — `hot_take` vs. `analysis` (the decorative-stat problem)
**Ambiguous post:** *"LeBron is overrated — he's below .500 against top-seeded opponents."*
This cites a stat, which *looks* like analysis, but the stat is selected for effect and the framing is
accusatory rather than reasoning.

**Decision rule:** Label `analysis` only if the evidence is **specific, verifiable, and load-bearing** —
i.e., it would still support the claim if you stripped the opinion framing away. If the evidence is a single
cherry-picked stat used decoratively to *sound* credible, label `hot_take`. → This example is **`hot_take`**.

### Edge case B — `reaction` vs. `hot_take` (the emotional assertion)
**Ambiguous post:** *"THIS REF IS THE WORST IN THE LEAGUE, that was a clean block!!!"*
It's emotional (reaction-like) but also makes a rankable claim ("worst in the league").

**Decision rule:** If the comment's primary function is **venting a feeling in the moment** and the "claim"
is just heat, label `reaction`. If it advances a **standalone opinion meant to be debated** (even angrily),
label `hot_take`. → This example is **`reaction`** (the "worst in the league" is venting, not a thesis).

### Edge case C — `analysis` vs. `reaction` (the in-the-moment observation)
**Ambiguous post:** *"They keep leaving the corner three WIDE open, this is so frustrating!!"*
There's a real tactical observation, but it's wrapped in pure emotion and isn't developed.

**Decision rule:** `analysis` requires the observation to be **developed into an argument** (why it matters,
evidence, a conclusion). A bare in-the-moment observation attached to a feeling, with no development, is a
**`reaction`**. → This example is **`reaction`**.

**General tie-breaker:** when genuinely torn, ask *"what is this comment primarily doing?"* — arguing →
`analysis`; asserting → `hot_take`; feeling → `reaction`.

### 3.1 Real hard cases encountered during annotation (Milestone 3)

These are three actual comments from the dataset that gave genuine pause, the boundary they sat on, and the
call made. All three live on the `analysis`↔`hot_take` line — by far the most contested boundary in practice.

1. **"I always thought Becky was qualified to say that … because she herself was a scrappy undersized guard
   who was a perennial all star but not a 1A championship guard."** (`id 11`)
   *Boundary:* `analysis` vs `hot_take`. It's framed as an opinion, but it rests on a **specific, verifiable
   biographical fact** (Hammon's actual playing career).
   *Decision → `analysis`.* The fact is load-bearing: strip the opinion and a checkable claim remains. Contrast
   with `id 19` ("…starting 5 all not drafted by the Knicks, mind you"), where a verifiable fact is *decorative*
   rather than load-bearing → that one was labeled `hot_take`. The split between these two defines the boundary.

2. **"Giannis wants off the bucks because he wants to be on a winning team, so he goes to a team that won 43
   games last season, and lost the play ins to the hornets?"** (`id 68`)
   *Boundary:* `analysis` vs `hot_take`. Posed as a skeptical rhetorical question (hot-take energy), but it
   cites **two verifiable facts** (43 wins; play-in loss to the Hornets) that do the argumentative work.
   *Decision → `analysis`.* The facts are load-bearing support for the claim that Miami isn't a "winning team,"
   even though the tone is snarky. Tone doesn't override evidence.

3. **"It was a plan I think. OG wasn't guarded on the inbound so he was free to the rim."** (`id 152`)
   *Boundary:* `analysis` vs `hot_take` (and nearly `reaction`, given its brevity).
   *Decision → `analysis`.* It's short, but it's a genuine **tactical observation** explaining *why* a play
   worked (an unguarded inbounder). Length is not the criterion — a one-sentence load-bearing tactical point is
   still `analysis`. This case set the rule that short comments aren't auto-demoted to `reaction`.

---

## 4. Data Collection Plan

**Source.** Public comments from r/nba, pulled from a mix of thread types to get quality variety:
- **Post-game threads** (skew `analysis` + `hot_take`)
- **Live game threads** (skew `reaction`)
- **Daily discussion / news threads** (mix of all three)

**Method.** Collect comments via Reddit's public JSON endpoints / a read-only API (e.g. PRAW or the
`.json` suffix on thread URLs), scraping comment bodies plus minimal metadata (thread type, score). No
personal data beyond the public comment text is retained. I'll over-collect raw comments (~400–500) and
down-select to a labeled set.

**Target size & balance.** **≥ 200 labeled comments**, aiming for a roughly balanced distribution with a
hard floor of **≥ 20% per label** (the project guidance). Practical target: ~33% each, i.e. ~70 per label.

**Splits.** Stratified by label: **70% train / 15% validation / 15% test** (~140 / ~30 / ~30). Stratification
keeps each label present in every split. Test set is locked before training and never inspected during tuning.

**If a label is underrepresented after 200 examples** (likely `analysis`, which is rarer than reaction in
live threads): I will **targeted-collect** more from the thread types that skew toward that label (post-game
threads for `analysis`) rather than rebalance by deleting examples from over-represented labels — deleting
shrinks the dataset and throws away signal. If a label still can't clear the 20% floor after targeted
collection, I'll reconsider whether that label is too narrow and document the decision.

---

## 5. Evaluation Metrics

The task is **multi-class** and I care about quality on *every* rung, including the rarer `analysis` class —
so accuracy alone is misleading (a model that always predicts the majority class could score deceptively well).

| Metric | Why it's needed here |
|---|---|
| **Overall accuracy** | Headline number; required for the fine-tuned vs. baseline comparison. |
| **Per-class precision, recall, and F1** | The core metric. I specifically need **per-class recall on `analysis`** — missing real analysis is the most costly error for a "surface good takes" tool — and **per-class precision on `analysis`** — calling hot takes "analysis" undermines trust. |
| **Macro-averaged F1** | Treats all three classes equally regardless of frequency, so a neglected minority class is penalized. This is my primary single-number score. |
| **Confusion matrix (3×3)** | Shows *which* rungs the model confuses. I expect the adjacent-rung confusions from §3 (analysis↔hot_take, hot_take↔reaction) and want to see them explicitly. |

**Baseline.** Same test set scored by zero-shot `llama-3.3-70b-versatile` on Groq, reported with the identical
metric set so fine-tuning's actual lift (or lack of it) is honest and measurable.

---

## 6. Definition of Success

**Reference points.**
- Random guessing across 3 balanced classes ≈ **33%** accuracy.
- Majority-class-only ≈ the largest class share (~33–40%).

**Thresholds I commit to up front:**

| Level | Criterion |
|---|---|
| **Minimum bar (project is meaningful)** | Fine-tuned model **beats both** the majority baseline and the zero-shot Groq baseline on **macro-F1**, by a margin clearly larger than test-set noise (~±5 pts on ~30 examples). |
| **Good enough to be useful** | **Macro-F1 ≥ 0.70** and **per-class recall ≥ 0.60 on every class** (no class is being ignored), with the confusion matrix showing errors concentrated on the *genuinely* adjacent boundaries from §3 rather than scattered randomly. |
| **Deployment-grade for a real community tool** | **Macro-F1 ≥ 0.80**, **`analysis` precision ≥ 0.75** (when it flags a take as analysis, it's usually right), and confidence scores that are at least roughly calibrated (a stretch goal). |

**Honesty guardrail:** if the fine-tuned model scores **> 0.95** on this subjective task, I will treat it as a
red flag for train/test leakage or labels that are too easy, and re-audit the split before trusting the number.

---

## 7. AI Tool Plan

This is a data/annotation project, not an implementation project, so AI tools are used at three specific points
— each with a disclosure/verification rule.

### 7a. Label stress-testing — **done**
Before annotating, I gave an LLM the §2 definitions and §3 edge cases and asked it to **generate boundary
comments** sitting on the analysis↔hot_take and hot_take↔reaction lines. All classified cleanly under the
decision rules; one soft spot (a gestured-stat + league-opinion comment) was resolved with a "developed vs.
attached evidence" test. Full run recorded in `label_stress_test.md`. (Synthetic comments are **not** added
to the dataset.)

### 7b. Annotation assistance — **will do, with disclosure & human review**
I'll use an LLM to **pre-label** batches of collected comments (suggesting analysis / hot_take / reaction). Every
pre-label is then **reviewed and corrected by me** — the LLM proposes, I dispose. Tracking: the dataset CSV
carries a `prelabeled_by_llm` boolean, an `llm_suggested_label` column, and a `final_label` column so it's
transparent which rows were machine-suggested, and I'll report the human override rate in the README's AI-usage
section. The LLM never sets the final label unreviewed.

### 7c. Failure analysis — **will do, with verification**
After evaluation, I'll hand the list of **wrong predictions** (text + true label + predicted label + confidence)
to an AI tool and ask it to **propose systematic error patterns** (e.g., "misreads sarcasm as reaction," "calls
short comments hot_take," "confuses decorative stats for analysis"). I will then **verify each proposed pattern
against the actual confusion matrix and example comments** before writing it up — claims that don't hold against
the data get dropped. The stretch "error pattern analysis" feature builds on this.

---

## 8. Stretch Features (decided up front, revisited before starting each)

- **Inter-annotator reliability** — *planned*: have one other person independently label 30+ comments; report
  Cohen's κ + percentage agreement and analyze disagreements (likely on the §3 boundaries).
- **Confidence calibration** — *planned*: bucket predictions by confidence and check whether high-confidence
  predictions really are more accurate.
- **Error pattern analysis** — *planned*: see §7c.
- **Deployed interface** — *maybe*: a small script/UI that takes a new comment and shows label + confidence.

I'll update this section and the relevant planning sections before starting any stretch feature.
