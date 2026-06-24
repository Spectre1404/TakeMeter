# TakeMeter

A fine-tuned text classifier that scores discourse quality in **r/nba** by sorting comments into
three kinds of "take": **`analysis`**, **`hot_take`**, and **`reaction`**.

See [`planning.md`](./planning.md) for the full spec (community rationale, label definitions, edge-case
decision rules, evaluation plan, and success criteria).

> **Headline result (be honest up front):** On the held-out test set, the **zero-shot Groq baseline
> scored 0.75 accuracy** while the **fine-tuned DistilBERT scored 0.50** — fine-tuning made it *worse*.
> The fine-tuned model collapsed into predicting `reaction` for **every** input. This is a direct
> consequence of an undersized, imbalanced dataset (156 examples, only 7% `analysis`), and the bulk of
> this README is an honest analysis of *why*. See [Evaluation Report](#evaluation-report).

---

## Labels (summary)

An **effort/evidence ladder** — how much reasoning the author put behind the basketball claim.

| Label | One-line definition |
|---|---|
| `analysis` | Structured argument backed by specific, verifiable evidence (stats, named play, history, tactics). |
| `hot_take` | Bold opinion asserted as fact with little/no load-bearing evidence. |
| `reaction` | Immediate emotional response to a moment; essentially no argument. |

Tie-breaker when torn: *is the comment primarily arguing (`analysis`), asserting (`hot_take`), or feeling (`reaction`)?*

Full definitions, examples, and the edge-case decision rules are in [`planning.md`](./planning.md) §2–§3.

---

## Data: collection, labeling, distribution

**Where it came from.** Public comments copied from three r/nba threads (June 2026):
1. A **discussion thread** — fans arguing about a Becky Hammon pundit take on Jalen Brunson (meta-discourse).
2. A **breaking-news thread** — the Giannis Antetokounmpo → Miami Heat blockbuster trade.
3. A **live game/highlight thread** — OG Anunoby's game-winning tip-in vs. the Spurs.

Comments were collected by manual copy-paste from the browser (Reddit blocks anonymous API/scraping). UI
cruft (vote counts, "X more replies", ads) was stripped; two off-topic personal posts and the moderator/OP
news reposts were excluded as not fitting the taxonomy.

**Labeling process.** Each comment was pre-labeled by an LLM (Claude) using the exact `planning.md`
definitions, then the author reviewed the labels — with focused attention on the **25 borderline cases**
explicitly flagged in the `notes` column (see [AI usage](#ai-usage) for disclosure). Labels follow the
effort/evidence ladder and the §3 decision rules.

**Label distribution (156 examples):**

| Label | Count | Share |
|---|---:|---:|
| `reaction` | 79 | 50.6% |
| `hot_take` | 66 | 42.3% |
| `analysis` | 11 | 7.1% |
| **Total** | **156** | |

> ⚠️ **Known shortfall vs. project targets.** The brief asked for **≥200 examples** and **≥20% per label**.
> This dataset is **156 examples** and `analysis` is **7.1%**, far under the 20% floor. The cause is
> structural: r/nba threads are dominated by hype and snap opinions, and genuine evidence-backed `analysis`
> is rare — the three threads collected were reaction/hot_take factories. Rather than fabricate `analysis`
> examples (which would corrupt the learning signal), the dataset was left honest and undersized. **This
> shortfall is the primary driver of the results below**, and is treated as a finding, not hidden.

**Three genuinely hard-to-label examples** are documented in [`planning.md`](./planning.md) §3.1, with the
boundary they sat on and the decision made.

### Dataset schema (`data/takemeter_dataset.csv`)

| Column | Type | Description |
|---|---|---|
| `id` | int | Stable row id. |
| `text` | string | The raw comment body. |
| `thread_type` | enum | `discussion` / `news` / `gamethread` — collection context. |
| `label` | enum | Ground-truth label: `analysis` / `hot_take` / `reaction`. **Training target.** |
| `prelabeled_by_llm` | bool | `true` if the label was LLM-suggested before review (all rows: `true`). |
| `llm_suggested_label` | enum | The LLM's pre-label, kept for transparency. |
| `notes` | string | Annotator note; rows starting with `HARD:` are the flagged borderline cases. |

The notebook auto-splits the single CSV 70/15/15 (stratified), so no pre-split files are stored.

---

## Fine-tuning

- **Base model:** [`distilbert-base-uncased`](https://huggingface.co/distilbert-base-uncased) (HuggingFace),
  with a 3-class sequence-classification head.
- **Training approach:** Standard HuggingFace `Trainer` fine-tuning on the 70% train split (109 examples),
  validating on 15% (23) each epoch, evaluating on the locked 15% test split (24). Max sequence length 256;
  `DataCollatorWithPadding`. Run on a Colab T4 GPU.
- **Hyperparameters:** `num_train_epochs=3`, `learning_rate=2e-5`, `per_device_train_batch_size=16`,
  `weight_decay=0.01`, `warmup_steps=50`, best-model-by-validation-accuracy.

**Key hyperparameter decision (and its limits).** I kept `learning_rate=2e-5` and `num_train_epochs=3` — the
standard, well-tested starting point for BERT-family models on small (100–500 example) datasets; a higher LR
risks unstable updates on so few examples, and more epochs risks overfitting. **In hindsight, hyperparameters
were not the bottleneck — data was.** No learning-rate or epoch setting can teach the `analysis` class from 8
training examples. The more impactful change would have been a *class-weighted loss* to counteract the 79/66/8
imbalance (see [What I'd do differently](#what-id-do-differently)).

---

## Baseline

A zero-shot baseline using Groq's **`llama-3.3-70b-versatile`**, prompted with the label definitions and
one example per label (copied from `planning.md`), instructed to output only the label name. Evaluated on the
**same 24-example test set** as the fine-tuned model. All 24 responses parsed cleanly (0 unparseable).

---

## Evaluation Report

Both models evaluated on the identical locked test set (24 examples: 12 `reaction`, 10 `hot_take`, 2 `analysis`).

### Overall accuracy

| Model | Accuracy |
|---|---:|
| Zero-shot baseline (Groq `llama-3.3-70b`) | **0.750** |
| Fine-tuned DistilBERT | **0.500** |
| **Fine-tuning effect** | **−0.250 (regression)** |

### Per-class metrics

**Zero-shot baseline (Groq):**

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| `analysis` | 0.67 | 1.00 | 0.80 | 2 |
| `hot_take` | 0.83 | 0.50 | 0.62 | 10 |
| `reaction` | 0.73 | 0.92 | 0.81 | 12 |
| **macro avg** | **0.74** | **0.81** | **0.75** | 24 |

**Fine-tuned DistilBERT** (derived from the confusion matrix — predicts `reaction` for all 24):

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| `analysis` | 0.00 | 0.00 | 0.00 | 2 |
| `hot_take` | 0.00 | 0.00 | 0.00 | 10 |
| `reaction` | 0.50 | 1.00 | 0.67 | 12 |
| **macro avg** | **0.17** | **0.33** | **0.22** | 24 |

### Confusion matrix (fine-tuned model)

![Fine-tuned confusion matrix](./confusion_matrix.png)

Every true class is predicted `reaction`. There is no diagonal structure — the model never predicts
`analysis` or `hot_take` at all. Macro-F1 of 0.22 is what "always guess the majority class" looks like.

```
            pred: analysis  hot_take  reaction
true analysis        0         0         2
true hot_take        0         0        10
true reaction        0         0        12
```

### Three wrong predictions, analyzed

All fine-tuned errors share one cause (majority-class collapse); these three show its range:

1. **Text:** *"For comparison, no team has won a championship with a star over 7'2". … only one guy over
   7'2" was even a rotation player on a championship team. Wemby gotta prove us doubters wrong."*
   **True:** `analysis` · **Predicted:** `reaction` (conf 0.36).
   *Why:* This is the cleanest `analysis` in the test set — a specific, verifiable historical/statistical
   claim. The model ignored it entirely. With only 8 `analysis` examples in training, it never formed any
   representation of "evidence-backed argument," so even an unambiguous case defaults to the majority class.

2. **Text:** *"This is a huge haul from Miami for a not super clear fit in Miami with Giannis."*
   **True:** `hot_take` · **Predicted:** `reaction` (conf 0.37).
   *Why:* A confident evaluative opinion ("huge haul", "not super clear fit") with no evidence — textbook
   `hot_take`. The model can't distinguish an asserted opinion from an emotional reaction because it didn't
   learn the `hot_take` boundary either; everything funnels to `reaction`.

3. **Text:** *"I think Giannis is still elite when he's healthy. … the health of Giannis is a real issue
   and will be the ultimate factor … whether the Heat are adequately built around a healthy Giannis."*
   **True:** `analysis` · **Predicted:** `reaction` (conf 0.36).
   *Why:* A multi-point structured argument (health, roster fit, playmaking/spacing) — exactly what
   `analysis` is meant to capture. Predicting `reaction` here at 0.36 confidence (≈ 1/3, random over three
   classes) confirms the model isn't reasoning about content at all; its output distribution is nearly flat.

**The confidence tell:** every wrong prediction sits at **~0.36–0.38 confidence** — barely above the 0.333
you'd get from random guessing across three classes. The model isn't *confidently wrong*; it has learned
almost nothing and is defaulting to the most frequent label with near-uniform uncertainty.

### What the model learned vs. what I intended

**I intended** the model to learn the effort/evidence ladder — to tell an evidence-backed argument from a
bare assertion from an emotional reaction.

**What it actually learned** was the dataset's base rate: *"`reaction` is the most common label (51%), so
predict `reaction` and be right half the time."* It learned the *prior*, not the *task*. This is the central
gap of the project — a model can only learn what the labels and their distribution actually teach, and a
distribution of 79/66/**8** teaches "ignore the rare classes."

Two honest sub-findings:
- **The baseline's strength is also instructive.** A 70B model with *zero* task-specific training (0.75)
  crushed a fine-tuned model (0.50), because it brings broad world knowledge and can actually parse the
  prompt's definitions — whereas fine-tuning on 109 tiny, imbalanced examples *destroyed* useful prior
  knowledge in DistilBERT and replaced it with a base-rate heuristic. Fine-tuning is not automatically better;
  it is only better with enough well-balanced data.
- **The baseline's per-class numbers partly confirmed my pre-registered hypothesis** (in `planning.md` and my
  notes): I predicted the zero-shot LLM would *over-predict* `analysis`. It did — `analysis` precision was
  0.67 (one false positive among the comments it called analysis). But its *bigger* weakness was `hot_take`
  **recall = 0.50**: it missed half the hot takes, most likely sorting the short/emotional ones into
  `reaction`. That `hot_take`↔`reaction` confusion was *not* my main hypothesis and is the more actionable
  error pattern.

> **Caveat on statistical weight.** The test set has **2 `analysis` examples**. The baseline's `analysis`
> F1 of 0.80 rests on getting 2 comments right — it is not trustworthy. The reliable, repeatable findings are
> the *fine-tuned majority-class collapse* and the *baseline's low `hot_take` recall*, both of which hold
> regardless of the small `analysis` support.

### Did it meet the success criteria?

From `planning.md` §6: the **minimum bar** was "fine-tuned model beats both the majority and zero-shot
baselines on macro-F1." **It failed this bar** — fine-tuned macro-F1 (0.22) is below both the majority
baseline (≈0.22, identical because the FT model *is* the majority baseline) and the zero-shot baseline (0.75).
The "good enough" (macro-F1 ≥ 0.70) and "deployment-grade" tiers were not approached. **The honest verdict:
fine-tuning failed on this dataset, and the diagnosis is data volume + class imbalance, not the pipeline.**

---

## What I'd do differently

1. **Fix the imbalance, not the hyperparameters.** The single highest-leverage change is more `analysis`
   data (toward the 20% floor) and ≥200 total — from r/nba **post-game threads** and strategy posts where
   evidence-backed argument actually concentrates, or the analysis-dense r/nbadiscussion sub.
2. **Class-weighted loss.** Even on this data, weighting the loss inversely to class frequency would have
   stopped the collapse to `reaction` and forced the model to attempt the minority classes.
3. **More epochs once balanced.** With a real signal to learn, 5–8 epochs would likely help; on the current
   data it only memorizes the prior faster.

---

## How this maps to the milestones

- **M1** — community + 3-label taxonomy chosen (r/nba).
- **M2** — `planning.md` spec + `label_stress_test.md`.
- **M3** — 156 labeled comments in `data/takemeter_dataset.csv` (**under the 200 target — disclosed above**).
- **M4** — DistilBERT fine-tuned on Colab; `confusion_matrix.png`, `evaluation_results.json` exported.
- **M5** — Groq zero-shot baseline + this evaluation report.

---

## Repository contents

| Path | What it is |
|---|---|
| `planning.md` | Project spec + hard-case documentation. |
| `label_stress_test.md` | Synthetic boundary comments used to pressure-test the definitions. *(Not part of the dataset.)* |
| `data/takemeter_dataset.csv` | The 156 labeled comments. |
| `evaluation_results.json` | Metrics export from Colab. |
| `confusion_matrix.png` | Fine-tuned model confusion matrix (test set). |

---

## AI usage

Per the `planning.md` §7 plan:

- **Label stress-testing (done):** synthetic boundary comments generated to pressure-test the definitions
  before annotating — see `label_stress_test.md`. No changes to the label set were needed.
- **Annotation assistance (done, disclosed):** **all 156 comments were pre-labeled by an LLM (Claude)** using
  the `planning.md` definitions; `prelabeled_by_llm=true` and `llm_suggested_label` record this for every row.
  The author reviewed the labels with focused attention on the 25 `HARD:`-flagged borderline cases. Because the
  author largely accepted the LLM's suggestions, this dataset should be understood as **LLM-labeled with human
  review**, not independent human annotation — a limitation for any inter-annotator-reliability claims.
- **Failure analysis (done):** the LLM proposed the "majority-class collapse" and "baseline under-detects
  `hot_take`" patterns; both were **verified against the actual confusion matrix and per-class report** before
  being written up here.

## Reproducing

1. Open the Colab notebook, set runtime to **T4 GPU**.
2. Run Sections 1–2; upload `data/takemeter_dataset.csv`.
3. Section 3–4: fine-tune and evaluate.
4. Section 5: add `GROQ_API_KEY` (Colab Secrets), paste the classification prompt, run the baseline.
5. Section 6: export `evaluation_results.json` and `confusion_matrix.png`.

> Note: the committed `evaluation_results.json` / `confusion_matrix.png` are from the 156-example run
> documented above.
