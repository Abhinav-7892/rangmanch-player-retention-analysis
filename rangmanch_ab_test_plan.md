# Rangmanch: experiment plan (synthetic case study)

## Baseline and assumptions
- The supplied problem states 70% do not come back after day 3. This project operationalizes **return as >=1 session on days 4–7**, which may differ from the business's original definition.
- Synthetic dataset: 100,000 installs, 2,182,620 events; observed simulated D4–D7 return **28.2%**.
- Every reported quit point, model score and uplift hypothesis is **synthetic**; do not interpret as real product evidence.

## Top candidate quit points (first session, mutually exclusive)
- tutorial_step_3: 18,501 players (18.5% of installs).
- level_3_failure: 13,624 players (13.6% of installs).
- post_level_2_ad: 19,435 players (19.4% of installs).

These are exits immediately following simulated friction, not causal estimates. Validate with event sequence views and player interviews.

## Experiment A: level-3 recovery
- **Control:** existing level 3, normal retry.
- **Treatment:** contextual batting hint after first level-3 failure, plus optional one-tap assisted retry.
- **Hypothesis:** reducing repeated failure increases D4–D7 return.
- **Eligibility/randomization:** all new installs; persistent 50/50 user-level assignment before tutorial; intention-to-treat analysis.
- **Primary:** D4–D7 return per randomized install.
- **Secondary:** level-3 clear rate, retries, sessions on D1 and D7.
- **Guardrails:** crashes, purchase conversion, revenue per install, tutorial completion, session latency.

## Experiment B: ad timing
- **Control:** interstitial after level 2.
- **Treatment:** no interstitial until after level 3 is completed; preserve rewarded ads.
- **Hypothesis:** a less interrupted early journey improves D4–D7 return without unacceptable ad-revenue loss.
- **Eligibility/randomization:** all new installs; persistent 50/50 assignment; run separately from A or use a preplanned 2x2 factorial design with interaction analysis.
- **Primary:** D4–D7 return.
- **Secondary:** ad impressions per user, level-3 reach, D1 sessions.
- **Guardrails:** ad revenue per install (predefine acceptable loss, e.g. no worse than -5%), purchase conversion, crashes.

## Sample size and execution
- Baseline p0 = 0.2822; assumed detectable **absolute** lift +3 percentage points to p1 = 0.3122.
- Two-sided alpha = 0.05, power = 80%, equal allocation, independent player outcomes. Normal approximation yields **3,642 installs per arm**, **7,284 total per experiment** (before attrition or variance inflation).
- Count every assigned install in the denominator. Wait until each enrolled player has a complete 7-day observation window before final analysis. Do not repeatedly peek and stop on nominal p<0.05.
- Estimate absolute risk difference and 95% confidence interval; report relative lift as secondary. Use a pre-registered fixed horizon, or a sequential design with valid boundaries.
- If running both tests simultaneously without factorial design, split traffic into non-overlapping populations; recalculate calendar duration and power. For multiple primary comparisons, control family-wise error (e.g., Holm) or pre-register separate experiments.
- Inspect channel, platform and install-date balance; use stratified reporting as exploratory unless powered and pre-registered.
- Ship only if primary retention effect is positive and guardrails stay within agreed bounds; otherwise iterate or roll back.

## Instrumentation and SQL sketch
Events: `session_start`, `tutorial_step`, `tutorial_complete`, `level_start`, `level_fail`, `level_retry`, `level_complete`, `ad_impression`, `purchase`, `session_end`. Keys: player_id, day, session_id, level, step, ad_type, amount_usd. In production add event timestamp, install timestamp, build version, experiment assignment and event UUID.

```sql
WITH player_return AS (
 SELECT player_id, MAX(CASE WHEN day BETWEEN 4 AND 7 AND event_name='session_start' THEN 1 ELSE 0 END) AS returned_d4_d7
 FROM events GROUP BY player_id
)
SELECT AVG(1.0 * returned_d4_d7) AS retention_d4_d7 FROM player_return;
```

## Synthetic data construction
- Seed: 42; 100,000 player IDs; simulated channels/platforms and latent skill/patience.
- Day 0: tutorial steps 1–4; injected exits at tutorial step 3, level-3 failure and post-level-2 ad.
- Days 1–7: probabilistic sessions, levels, retries, ads and occasional purchases.
- Churn label is whether there is any session on days 4–7. Return probability depends on first-session friction and latent attributes.
- `rangmanch_players.csv` contains simulator-only exit labels and return outcome; **do not use simulator ground truth as an online model feature**. Notebook uses inferred flags which in real logs must be derived from inactivity windows.
- The dataset is synthetic and intentionally simplified: one session per day at most after day 0, no timestamps, no censoring or bots, no true experiments, no verified monetization model.
