# FlyRank ML Capstone — Ranking Declining Content for Refresh

**Abid Hasan** · 2023200000720@seu.edu.bd · Southeast University CSE (CGPA 4.00) · https://abidhasan27.me

## Recommendation

Refresh the top 20 pages in the ranked queue first; monitor ranks 21–100 and re-score next window. The queue is produced by `work/notebooks/w04_baseline_score.ipynb` and written to `baseline_action_score.csv` (rank, content_id, client_id, action_score, reason_code, action). Do not refresh by impressions alone: that rule wastes about a third of the top-100 slots compared with the model.

## Problem and framing (ML-03)

Content teams cannot refresh everything. The decision is an ordered queue, so the task is ranking implemented as scoring: predicted probability that a page is declining (trend_direction='down', trend_pct<=-20) with enough traffic to matter (impressions_90d>=500). Unit of analysis: one content item for one anonymized client over a 90-day window. Primary metric: Precision@100, because editor capacity is the constraint.

## Data contract (ML-04)

Sample slice: 30,000 rows, 44 columns, 32 anonymized clients, 0 duplicated content_id. Label positives: 9,961 (33.2%). Features are decision-time fields only (search volume, competition, CPC, content type, intent, word/char count, impressions, CTR, position, engagement, scroll, AI traffic, tiers). trend_direction/trend_pct define the label and are excluded from features — the deliberate-leak trap in the ML-04 notebook shows the inflated score when trend_pct is included, and it is removed. Missingness: provider_used ~71.5%, word_count ~25.7%, trend_pct ~11.3%; pipelines impute median/mode. Limits: no calendar dates (seasonality/window overlap unverifiable), no intervention outcome (no causal claim), no query text.

## Baseline and results (ML-07)

Logistic regression (balanced class weight, log transforms for skewed counts, median/mode imputation, one-hot categoricals), validated with a client-grouped split so test clients are unseen (test: 7,115 rows, label rate 22.1%).

| Metric | Model | Naive (impressions) |
| --- | --- | --- |
| ROC-AUC | 0.8559 | — |
| PR-AUC | 0.507 | — |
| Precision@20 | 0.500 (10/20) | — |
| Precision@50 | 0.640 | 0.420 |
| Precision@100 | 0.570 | 0.420 |
| Precision@500 | 0.494 | 0.386 |
| Precision@1000 | 0.503 | 0.397 |

Interpretation: at the capacity that matters (top 50–100), the model finds roughly 15 more true decliners per 100 slots than the impressions rule. About 43 of the top 100 are false positives against the proxy label — that is the honest cost, and why the recommendation is refresh-top-20, monitor-the-rest.

## Signal checks

Two bucket checks with counts are in the ML-07 notebook: CTR-vs-position bands (label concentrates near page one, where CTR headroom exists — confirmed directionally) and impressions-volume quintiles (mixed: volume raises label rate partly by construction, since the label requires >=500 impressions; the model must add signal beyond volume, and Precision@100 vs naive shows it does).

## Leakage controls

No trend fields in features; no future-window or product-flag fields; client-grouped validation with zero client overlap (verified in code); reason codes assigned from observed fields only, never from the label.

## Limitations and next steps

Scores are uncalibrated ranking aids, not probabilities. The label is a defined proxy for decline, not observed refresh success. Next: obtain warehouse access with a Hugging Face READ token to repeat on the full multi-month data with a time-based split; add calibration; A/B the queue against editor judgment on one client before scaling.

## Reproducibility

Notebooks: `work/notebooks/w02_ml_task_framing.ipynb`, `w03_data_contract.ipynb`, `w04_baseline_score.ipynb`, `capstone.ipynb` — each runs top to bottom and loads the public sample from this repository. No client names, queries, or private data are included.
