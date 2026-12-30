# 🏏 Rangmanch Player Retention Analysis

**A reproducible, synthetic product analytics case study** investigating first-week churn in a casual cricket mobile game.

## The challenge

Rangmanch has approximately **8 lakh installs**, and the challenge states that **70% of players do not return after day 3**. The goal is to identify early friction points, predict churn by the end of day 1, and propose experiments to improve retention.

> **Important:** This repository uses **synthetic data**, not Rangmanch's actual player events. All quit-point counts and model results are outputs of the simulation, not verified findings about the live game. The challenge's 70% figure is provided context.

## Project at a glance

| Item | Result |
|---|---|
| Synthetic players | 100,000 |
| Event records | 2,182,620 |
| Simulated return on days 4–7 | 28.22% |
| Simulated non-return on days 4–7 | 71.78% |
| Day-1 churn classifier | Logistic regression |
| Held-out accuracy | 78.83% |
| Held-out ROC-AUC | 0.7854 |
| Majority-class accuracy baseline | 71.78% |

**Retention definition:** A player is counted as returning if they have **at least one `session_start` event on days 4–7** after install (install day = day 0). This is an operational definition for the case study and may differ from the game's actual retention KPI.

## Three simulated first-session quit points

| Friction point | Players | Share of 100,000 installs |
|---|---:|---:|
| Interstitial ad after level 2 | 19,435 | 19.44% |
| Tutorial step 3 | 18,501 | 18.50% |
| Failure at level 3 | 13,624 | 13.62% |

These are **mutually exclusive simulator-generated exit categories**, not causal proof that an ad, tutorial screen, or level made a real player quit. In a live product, validate event sequences, inactivity windows, and qualitative feedback before concluding causality.

## Proposed improvements

### Experiment A: Help players recover from level-3 failure

- **Control:** Current level and retry flow.
- **Treatment:** Contextual hint after the first failure and optional assisted retry.
- **Primary metric:** Share of randomized installs with a session on days 4–7.
- **Guardrails:** Crashes, purchase conversion, revenue per install, tutorial completion.

### Experiment B: Delay the early interstitial ad

- **Control:** Interstitial after level 2.
- **Treatment:** First interstitial after completing level 3.
- **Primary metric:** Share of randomized installs with a session on days 4–7.
- **Guardrails:** Ad revenue per install, purchases, crashes.

**Illustrative sample-size estimate:** With a baseline return rate of 28.22%, a minimum detectable **absolute** lift of 3 percentage points, 80% power, and a two-sided 5% significance level, the normal approximation gives **3,642 installs per arm (7,284 per experiment)**. This is a planning assumption, not a measured uplift. See the full [A/B test plan](rangmanch_ab_test_plan.md).

## Repository files

| File | Purpose |
|---|---|
| [`rangmanch_events.csv.gz`](rangmanch_events.csv.gz) | Compressed synthetic event log (100,000 players) |
| [`rangmanch_players.csv`](rangmanch_players.csv) | Player-level simulator exit labels and retention outcomes |
| [`rangmanch_analysis.ipynb`](rangmanch_analysis.ipynb) | Cohort analysis, quit-point summary, and churn model |
| [`rangmanch_ab_test_plan.md`](rangmanch_ab_test_plan.md) | Hypotheses, metrics, randomization, sample size, SQL sketch, limitations |
| [`rangmanch_metrics.json`](rangmanch_metrics.json) | Reproducible summary metrics |

## How to run

1. Download or clone this repository.
2. Install Python 3 and the dependencies:

   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```

3. Keep the CSV files and notebook in the **same folder**. Do not decompress the `.csv.gz` file; pandas reads it directly.
4. Launch Jupyter:

   ```bash
   jupyter notebook rangmanch_analysis.ipynb
   ```

5. Run all notebook cells in order. The notebook reads the included datasets and prints retention and model metrics.

## Analytical approach

1. **Generate a synthetic event log** with sessions, tutorial steps, level attempts and failures, retries, interstitial ads, and purchases.
2. **Measure first-week activity** using session-start events and channel cohorts.
3. **Summarize simulated quit points** from the player-level simulator labels.
4. **Predict D4–D7 non-return** from day-0 and day-1 behavioural signals, using a stratified 75/25 player-level train/test split.
5. **Design two randomized experiments** with retention as the primary outcome and monetization/quality guardrails.

### Model results

| Metric | Held-out result |
|---|---:|
| Accuracy | 78.83% |
| ROC-AUC | 0.7854 |
| Precision | 83.90% |
| Recall | 87.25% |

The accuracy should be read against the **71.78% majority-class baseline**, not in isolation. The notebook is a reproducible demonstration, not a production-ready prediction system.

## Limitations and next steps

- Friction patterns were **injected into the simulation**. They cannot establish real-world causes of churn.
- The data does not include timestamps, build versions, or actual experiment assignment. Production instrumentation should add these fields and unique event IDs.
- The dataset is a single synthetic install cohort, so the cohort view is mainly by activity day and acquisition channel rather than calendar install week.
- Player-level simulator labels are for audit and analysis. Production exit flags must be inferred from observed sequences and inactivity windows, not assumed known at session end.
- Validate the model on a **later real-world cohort**, examine calibration and platform/channel performance, and evaluate live A/B tests before making product decisions.

## Skills demonstrated

**Product analytics · Gaming analytics · Python · Pandas · NumPy · Scikit-learn · Funnel analysis · Cohort analysis · Churn prediction · A/B testing · SQL**

---

*Created as a synthetic case-study submission for the Rangmanch retention challenge.*
