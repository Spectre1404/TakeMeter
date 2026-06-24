# Label Stress-Test (§7a)

**Purpose:** pressure-test the `analysis` / `hot_take` / `reaction` definitions *before* annotating 200 real
comments. These 10 comments are engineered to sit on the adjacent-rung boundaries (analysis↔hot_take and
hot_take↔reaction). Each is classified using the §3 decision rules. **These are synthetic and are NOT added to
the dataset.**

**Decision rules recap:**
- `analysis` — evidence is specific, verifiable, and *load-bearing* (claim survives if you strip the opinion).
- `hot_take` — bold opinion asserted as fact; evidence absent, vague, cherry-picked, or decorative.
- `reaction` — primary function is venting a feeling in the moment; any "claim" is just heat.
- Tie-breaker: arguing → `analysis`, asserting → `hot_take`, feeling → `reaction`.

---

| # | Comment | Boundary | Verdict | Why (rule applied) |
|---|---|---|---|---|
| 1 | "Embiid is washed, he shot like 30% in the 4th quarter all series." | analysis ↔ hot_take | **hot_take** | Single vague stat ("like 30%") used decoratively to back a sweeping insult; not verifiable as stated, not load-bearing. |
| 2 | "Embiid's 4th-quarter eFG% dropped from 58% in the regular season to 41% across these 6 games — the legs clearly aren't there in the playoffs." | analysis ↔ hot_take | **analysis** | Specific, checkable splits that *would* support the conclusion even without the editorializing. |
| 3 | "Refs decided this one. Worst officiated game of the playoffs, period." | hot_take ↔ reaction | **reaction** | Primary function is venting heat in the moment; "worst of the playoffs" is emphasis, not a thesis to debate. |
| 4 | "The officiating standard is inconsistent — they called 22 fouls on one team and 9 on the other with similar drive rates, that's a real problem for the league." | hot_take ↔ reaction | **hot_take** | Advances a standalone, debatable opinion with a gestured stat; the foul counts are cherry-picked support, not a developed argument → asserting, not arguing. *(Borderline; the drive-rate clause nudges toward analysis but it isn't developed.)* |
| 5 | "They keep leaving the corner three WIDE open this is so frustrating!!!" | analysis ↔ reaction | **reaction** | Real observation but undeveloped and wrapped in pure in-the-moment frustration. |
| 6 | "Their entire defense is built on funneling to the corner, which is exactly why they're bleeding 40% from there — it's a structural flaw, not bad luck." | analysis ↔ reaction | **analysis** | Same observation as #5 but *developed*: mechanism + evidence + conclusion. |
| 7 | "SGA is the MVP and it's not close." | hot_take ↔ reaction | **hot_take** | Bold standalone claim asserted as fact, no evidence; meant to be debated, not just felt. |
| 8 | "SGA MVP LETS GOOOO 🔥🔥🔥" | hot_take ↔ reaction | **reaction** | Same opinion as #7 but the function is celebration/hype, not a claim offered for argument. |
| 9 | "This is the best Finals matchup in 15 years." | analysis ↔ hot_take | **hot_take** | Confident superlative with zero support; sounds analytical but nothing is argued. |
| 10 | "Best Finals matchup since '16 — two top-5 offenses meeting two top-5 defenses, which hasn't happened since the Cavs-Warriors series by net-rating." | analysis ↔ hot_take | **analysis** | Superlative is backed by a specific, verifiable historical/statistical comparison that does the work. |

---

## Outcome

**Result: definitions held — all 10 classified cleanly using the existing rules.** The matched pairs
(1/2, 3/4, 5/6, 7/8, 9/10) confirm the rules separate adjacent rungs on the right axis: it's *whether evidence
is load-bearing* (analysis vs. hot_take) and *whether the function is feeling vs. claim* (reaction vs. hot_take),
not surface features like presence-of-a-number or presence-of-caps.

**One soft spot flagged (#4):** comments that gesture at a stat *and* frame a league-level opinion are the
genuinely hard middle. The deciding test that worked: **is the evidence developed into an argument, or just
attached to an assertion?** Attached-but-undeveloped → `hot_take`.

**Action taken:** added an explicit "developed vs. attached" clause to the analysis↔hot_take rule in my
annotation notes (it's already implicit in §3's "load-bearing" language; this just makes it operational). No
change to the label set or the §2/§3 definitions was needed.
