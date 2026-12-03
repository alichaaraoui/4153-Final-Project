# Final report: a production credit-risk system

Team T Triple A · Addison Amadi, Alexis Arenas-Villalba, Timothy Lin, and Ali 
[Repository](https://github.com/alichaaraoui/4153-Final-Project) · Submission tag `week7` pending · [Cloud Run service](https://credit-risk-api-685424255950.us-central1.run.app/model-info)

## 1. The problem and the decision

We built a course demonstration of a credit-risk system for an underwriting team reviewing consumer loan applications. Given an applicant ID, the system estimates the chance of payment difficulties and returns an approve or reject recommendation. In the proposed workflow, an underwriter would review declines, borderline scores, and missing inputs. The historical target describes payment difficulties on early installments, so we use “default” as shorthand for that label.

We assigned 10 cost units to approving an applicant who later defaults and one unit to rejecting an applicant who would repay. This made the decision threshold a business choice. We measured expected cost per applicant against approve-all and reject-all rules, and used AUC to assess ranking, calibration to assess the probabilities, and approval and error rates to see who would be affected. The 10:1 ratio is a classroom assumption. A lender would need to estimate costs that reflect loan amounts, losses, and the capacity for manual review. [Problem statement](problem.md) · [Data card](data_card.md)

## 2. The system

The project followed one applicant from an application in the Kaggle dataset to a prediction in Cloud Logging. The final stage fed observed drift and delayed outcome labels back into training so that a new model could be evaluated against the one serving.

| Week | Stage | Command or service | Evidence |
| --- | --- | --- | --- |
| 1 | Download the Home Credit data, build a reproducible 5,000-applicant sample, and establish a logistic baseline | `python run.py sample`, `summary`, `baseline` | [Data card](data_card.md) |
| 2 | Aggregate credit histories before joining and validate the one-row-per-applicant feature table | `python run.py features`, `compare` | [Features](feature_dictionary.md) · [Leakage review](leakage_table.md) |
| 3 | Compare model families, track experiments, tune boosting, calibrate scores, and register the selected model | `python run.py train --all`, `tune`, `threshold`, `final` | [Modeling report](modeling_report.md) · [Experiment notes](experiment_notes.md) |
| 4 | Test data and model behavior and check performance before accepting changes | `python run.py testreport`, `evaluate`, `gate`; Cloud Build PR checks | [Test findings](test_findings.md) · [CI report](ci_report.md) |
| 5 | Export the model, metadata, and feature store and serve predictions from a container | `python run.py export`, `serve`, `latency`; Artifact Registry, Cloud Storage, Cloud Run | [API](api.md) · [Deployment](deployment.md) |
| 6 | Send replay traffic, log predictions, measure drift, and examine explanations and fairness | `python run.py pool`, `send`, `monitor`, `explain`, `fairness` | [Monitoring](monitoring_report.md) · [Fairness](fairness_analysis.md) |
| 7 | Join delayed outcomes, train a challenger, and evaluate and register it before any promotion | `python run.py outcomes`, `retrain`, `champion`, `reference`; Cloud Scheduler, drift-check function, Cloud Build | [Decision record](decision_record.md) · [Cloud automation setup](cloud_shell_week7_wednesday.md) |

## 3. The model

Logistic regression gave us a baseline. Aggregating the history tables let us compare additional information without changing the unit of prediction or duplicating applicants. We compared tree models with the baseline and tuned histogram gradient boosting with Optuna. The serving model uses five selected features, three external risk scores, employment duration, and vehicle age. We used isotonic calibration and chose the 0.075 cutoff from out-of-fold training predictions under the 10:1 cost assumption.

On the 1,000-applicant validation set, version 1 had an ROC-AUC of 0.722 (95% CI 0.662–0.782) versus 0.710 for the logistic baseline. With just 81 observed defaults, the estimates leave substantial uncertainty about the improvement. At the chosen cutoff, the model approved 60.7% of applicants and cost 0.576 per applicant under our assumptions, compared with 0.810 for approving everyone and 0.919 for rejecting everyone. Its mean predicted risk and observed default rate were both 8.1% on validation, with weaker agreement in the highest-risk bins. Version 1 was the serving champion at the documented December 2 check. [Modeling report](modeling_report.md) · [Model card](model_card.md)

## 4. Running it in production

Cloud Run serves the API. `/health` reports whether a model loaded, `/model-info` gives the serving version and threshold, and `POST /predict` uses the feature store to look up an applicant and return a score and recommendation. The serving image loads its bundle from private Cloud Storage. On the recorded 100-request live benchmark, median latency was 68.4 ms, p95 was 76.4 ms, and there were zero errors. The first request took 170.1 ms in that run. [API](api.md) · [Latency results](../reports/latency.json)

Cloud Build checks lint, tests, and the model quality gate on pull requests. The gate checks an AUC floor, the allowed AUC drop, a cost ceiling, and model-test failures. Prediction logs then provide the input for monitoring. The batch analysis checks feature drift, missingness, and the score and approval distributions. In batch 2, `EXT_SOURCE_3` was missing for 53.6% of requests versus 20% in training. Its PSI reached 0.540, while score PSI was just 0.008. A check that only looked at scores would have missed the input change. [CI report](ci_report.md) · [Monitoring report](monitoring_report.md)

Joining known labels to predictions from the replay exposed the performance impact. Cost rose from 0.576 on validation to 0.697 in batch 1 and 0.891 in batch 2. Batch 2 had an observed payment-difficulty rate of 16.1%, while mean predicted risk was 8.8%. The local challenger, v2, included 1,436 labeled replay applicants in training and reserved another 564 for recent evaluation. Its recent cost was 0.734 versus 0.745 for v1, but the paired confidence interval included zero. Its validation cost of 0.566 failed the configured 0.537 ceiling. The cloud run registered the equivalent challenger as v6 and logged `KEPT`, leaving v1 in service. [Replay outcomes](../reports/retrain/outcomes.md) · [Decision record](decision_record.md)

The scheduled drift check examines the preceding hour and requires at least 100 predictions. Feature PSI of at least 0.25, a missingness increase of at least 10 percentage points, or score PSI of at least 0.10 can trigger a retrain, subject to a six-hour cooldown. Cloud Build loads the serving bundle and prepared training data and labels, trains and evaluates a challenger, and writes a versioned bundle and decision to Cloud Storage. Only a promote decision updates the Cloud Run model folder. We practiced switching the service to v3 and back to v1. Checking `/model-info` shows which model actually loaded after a revision change. [Cloud automation setup](cloud_shell_week7_wednesday.md) · [Pipeline definition](../cloudbuild_retrain.yaml)

## 5. Responsible AI

SHAP helped us see which features contributed to an individual score. For example, a low external score, a missing score from a different provider, and short employment duration all contributed to the score of one declined applicant. A reviewer should check missing or incorrect inputs before acting on an explanation. The external providers’ methods are opaque to us, and employment duration and external scores may carry information related to age or gender.

Among validation applicants who repaid, the model would have declined 67.7% of those ages 18–29 and 15.3% of those 60 and older. We also observed differences by gender and substantial uncertainty in some groups with few defaults. The input list excludes age and gender, yet a proxy model predicted gender from the five inputs with an AUC of about 0.69. Before any lender use, we would require independent fairness and compliance review, secure handling of applicant data and logs, a human decision and appeals process, and evaluation in shadow mode where scores have no effect on decisions. [Fairness analysis](fairness_analysis.md) · [Model card](model_card.md)

## 6. What went wrong, and what we learned

- **The retraining build assumed a tool was available.** The pipeline needed to read the service's current `MODEL_BUCKET` value. A version of the data step relied on Python, which was unavailable in the Cloud SDK image used for the step. The fix read the value using commands available in that image. We learned to test the handoff between pipeline steps in the same container images used by the build. [Build configuration](../cloudbuild_retrain.yaml)
- **Steady predictions hid worse outcomes.** Batch 2's approval rate and score distribution looked close to the reference even as an external score went missing and labeled performance worsened. We learned to watch missingness and outcomes independently. The replay shows the signals can diverge, while the evidence leaves the cause of the higher default rate open. [Monitoring report](monitoring_report.md) · [Replay outcomes](../reports/retrain/outcomes.md)
- **A cost gate outlived its baseline.** We set the 0.537 ceiling using the 164-feature model. The five-feature champion costs 0.576 on the same validation basis, so even the serving model would fail. We kept the gate in place for the recorded decision. Future gate changes should be reviewed before evaluating the next candidate and should document the model and data used to set the benchmark. [Decision record](decision_record.md)
- **The initial container build stalled.** The Docker build stalled in Cloud Shell while downloading the base image. Building and pushing through Cloud Build let us use the same Dockerfile and finish deployment. We learned to separate network and build-environment failures from application failures when diagnosing deployment. [Deployment notes](deployment.md)

## 7. Next steps

In another month, we would first investigate the external-score feed and set aside affected data until we can establish what changed. We would then evaluate the champion and challengers on a larger, clean, more recent labeled holdout. We would compare calibration and cost alongside approval and false-decline rates by group, and document uncertainty where samples are small. This would help us judge whether a challenger improves the decisions people actually see.

We would also review the gate against the serving baseline, add human approval before deployment, and practice restoring the previous version after a failed rollout. Finally, we would design a shadow evaluation with access and retention rules for prediction logs and a process to join outcomes as they mature. This would give a reviewer evidence about performance and fairness before any model recommendation influences an application.
Team: T Triple A (Ali Chaaraoui, Timothy Lin, Addison, Alexis Arenas-Villalba) ·
Repository: https://github.com/alichaaraoui/4153-Final-Project (tag `week7`) ·
Service: https://credit-risk-api-685424255950.us-central1.run.app

## 1. The problem and the decision

A consumer lender's underwriting team receives loan applications and must approve, reject, or
send them for manual review. Our model gives each applicant an estimated probability of
*payment difficulties* (Home Credit's `TARGET = 1`, which we call "default" for short) after
the application is collected and before any loan is issued. It supports the decision; it does
not make it alone (`docs/problem.md`).

The two mistakes do not cost the same. Approving someone who defaults loses principal and
collection costs; rejecting someone who would repay loses one customer's profit. With no
real figures in the data, we assumed a **10:1 ratio**: one approved defaulter costs 10 units,
one rejected good payer costs 1. Under that ratio the cheapest rule rejects once the risk
passes about 1 / (1 + 10) ≈ 0.09, far below 0.5.

We measure success by **expected cost per applicant** at the chosen threshold, which turns
the model into money, and report **ROC-AUC**, average precision and KS for ranking. Accuracy
is useless here: approving everyone is 92% "accurate" and catches no defaults. Every number
comes with an interval, because the validation set holds only 81 defaulters.

## 2. The system

| Part | Week | What runs it |
|---|---|---|
| Sample of 5,000 applicants from Kaggle (seed 42), fixed 4,000 / 1,000 split | 1 | `python run.py sample`, `config/split_ids.csv` |
| Cleaning, history-table aggregation, validation, leakage table, 164 features | 2 | `src/` feature pipeline, `docs/feature_dictionary.md`, `docs/leakage_table.md` |
| Baseline, trees, boosting variations, Optuna tuning, feature pruning, calibration, threshold, MLflow registry | 3 | `python run.py train / tune / prune / final`, `mlflow.db` |
| Unit, data and model tests; quality gate; CI on every pull request; branch protection | 4 | `pytest`, `scripts/quality_gate.py`, Cloud Build trigger `pr-checks` |
| FastAPI service in Docker on Cloud Run, model loaded from a private bucket, latency measured | 5 | `api/`, `Dockerfile`, Cloud Run `credit-risk-api` |
| Prediction logging, drift report, SHAP explanations, fairness analysis, model card | 6 | Cloud Logging, `python run.py monitor / explain / fairness` |
| Outcomes, challenger, champion/challenger comparison, decision, rollback | 7 (Mon) | `python run.py outcomes / retrain / champion / rollback` |
| Hourly drift check, alert, automated retrain pipeline, version registry in the bucket | 7 (Wed) | Cloud Scheduler `drift-check` → function `drift-check` → Cloud Build `retrain` → `models/vN/` |

The full automated loop, with identities and permissions, is in `docs/automation.md`.

## 3. The model

**Baseline.** A logistic regression on the 164 features reached a validation AUC of 0.710
(average precision 0.169, KS 0.356).

**Trees and boosting.** An unlimited decision tree overfit badly (train AUC 1.000, CV 0.539);
a tuned tree (depth 5) reached CV 0.697. Histogram gradient boosting with default settings
reached CV 0.725. We tried class weights, undersampling, L2 regularisation and a lower
learning rate (`docs/experiment_notes.md`): no single change beat the cross-validation
noise. Optuna (30 trials) found settings with a CV AUC of 0.748 on all 164 features.

**Pruning.** `python run.py prune` keeps the fewest features whose CV AUC stays within one
standard deviation of the best. It kept **5**: `EXT_SOURCE_1`, `EXT_SOURCE_2`,
`EXT_SOURCE_3`, `DAYS_EMPLOYED` and `OWN_CAR_AGE`. Fewer inputs means less to explain, less
to monitor, and, as our Week 4 tests showed, no gender or income in the model at all.

**Calibration and threshold.** Isotonic calibration made the scores behave like
probabilities (mean predicted 0.081 against a real default rate of 0.081; Brier 0.070). The
threshold, **0.075**, was chosen on calibrated out-of-fold training scores, never on
validation, and sits close to the theoretical 0.09.

**Final numbers (validation, 1,000 applicants):** ROC-AUC **0.722** [95% CI 0.662, 0.782],
average precision 0.204, KS 0.359. Cost per applicant **0.576** against 0.810 for approving
everyone, a 29% saving, at the price of rejecting 39% of applicants. The AUC interval is
wider than the gap to the baseline, so we **cannot claim it beats the baseline by more than
chance**. We also report honestly that the same model on all 164 features had a lower
validation cost (0.528); we did not choose by validation, but the pruning may have a cost.

**The champion today** is version 1 (`models:/credit-risk@staging`, bucket folder
`models/v1/`), threshold 0.075, serving since November 16, 2026.

## 4. Running it in production

**The API.** `POST /predict` takes an applicant id (and optional overrides), looks up the
five features, and answers with the probability and decision; `/health` and `/model-info`
report the loaded version. It runs on Cloud Run (1 vCPU, 1 GiB, min 0 and max 2 instances)
as its own service account, which can only read the model bucket. Measured from Cloud
Shell: **p50 68 ms, p95 76 ms**, no errors in 100 requests (`docs/api.md`).

**CI and the quality gate.** Every pull request to `main` runs the `pr-checks` Cloud Build
trigger: lint, unit, data and model tests, and the gate (`config/gate.yaml`: AUC at least
0.700, cost at most 0.537, AUC drop at most 0.051 against the registered model, no failing
model tests). Branch protection blocks the merge if it fails. We proved it by pushing a
deliberately weakened model, which the gate blocked.

**Monitoring and batch 2.** Every prediction is logged with its exact feature values. In
Week 6, batch 1 looked like the training data (every PSI below 0.03). In batch 2,
`EXT_SOURCE_3` was **missing for 53.6% of applicants instead of 20%** (PSI 0.54), most likely
a broken upstream feed. The model's output hardly moved (approval rate 58.3% against 60.7%,
score PSI 0.008): it filled in the gap silently and answered with the same confidence.

**The real performance.** When the outcomes arrived (`docs/decision_record.md`), batch 1 cost
0.697 per applicant and batch 2 **0.891**, against 0.576 on validation: 315 extra units per
1,000 applicants, and more than rejecting everyone. Defaults doubled (8.1% to 16.1%) while
the mean score barely rose (0.081 to 0.088). AUC fell only to 0.679, so the ranking held up;
the problem was that the scores were far too low for this population. The monitoring found
the broken data, but only the outcomes showed the cost.

**Champion and challenger.** The challenger used the champion's recipe, trained on the 4,000
training applicants plus 1,436 labeled production applicants, with 564 held out as a recent
slice. It was slightly better on three of four numbers (recent-slice cost 0.734 against
0.745), but every 95% interval of the difference contained zero. The gate failed it on cost
(0.566 above 0.537), so the rule said **keep version 1**, and we followed it. We also found a
flaw: the 0.537 ceiling came from the 164-feature model we never deployed, and even our
serving champion (0.576) fails it.

**The automated loop.** Cloud Scheduler calls the private `drift-check` function every hour.
It reads the last hour of prediction logs and the training bins from the bucket, computes
PSI and missing shares, and runs our alerts (`config/alerts.yaml`: feature PSI ≥ 0.25,
missing share +10 points, score PSI ≥ 0.10, at least 100 predictions). When one fires it
writes a `drift_alert` warning and starts the `retrain` Cloud Build trigger, at most once
every 6 hours. The build retrains, compares, applies the gate and our `decide` rule,
registers `models/vN/`, and deploys only on "promote". On demo day (December 2) replayed
batch-2 traffic fired `EXT_SOURCE_3: missing 20% -> 37%`, and the function started build
`01e722db` with no human involved. It registered version 6 and decided **keep**, for the same
gate reason. The live service still answers `"version": "1"`.

## 5. Responsible AI

**Explanations.** SHAP shows the model relies mostly on the three external credit scores and
time in the current job. `python run.py explain` turns each decline into plain reasons ("external
credit score 2 is 0.344, typical 0.564"). Two of three example declines included "score is
missing", which the applicant cannot fix, so a reviewer must check missing data before
declining (`docs/model_card.md`).

**Fairness.** Neither gender nor age is a model input, yet the decisions differ by both
(`docs/fairness_analysis.md`). Applicants under 30 are approved 29% of the time against 84%
for those over 60, and **two in three young applicants who would have repaid are declined**,
against one in seven of the oldest; the intervals do not overlap. Men are approved 11 points
less often than women, and good payers among men are declined more often (43% against 34%,
suggestive but not proven). Part of each gap matches real differences in default rates.

**Proxies.** A small model can guess gender from our five inputs with an AUC of 0.69;
`EXT_SOURCE_1` and `DAYS_EMPLOYED` carry the most, and `DAYS_EMPLOYED` also tracks age
(pensioners have it missing). Removing a column does not remove the information.

**Before a real lender used it** we would require: human review of every decline and of
every application with a missing external score; an investigation of the age gap with other
feature sets; review by legal and compliance staff (the Equal Credit Opportunity Act covers
sex and age in the US); a formal appeal process; and live fairness monitoring with governed
access to age and gender.

## 6. What went wrong, and what we learned

1. **A wrong assumption about income.** Our first fallback model used all 164 features. The
   Week 4 model test `test_higher_income_does_not_raise_risk` failed: raising income by 50%
   made 139 applicants *riskier*. A second test showed gender changed scores. The pruned
   5-feature model fixed both. We learned that model tests catch behaviour that AUC never
   shows. The same choice surprised us again in Week 7: the provided demo lowers incomes,
   but our model never sees income, so that drift could not reach it; we replayed batch 2,
   the drift our model can see.
2. **A bug that only appeared in the cloud.** The retrain pipeline ran on a laptop but failed
   in Cloud Build: its first step parsed the service's settings with `python3`, which the
   Cloud SDK image does not contain. Reading the build log line by line found it; plain
   `grep` and `sed` fixed it. Lesson: test each step in the image it actually runs in.
3. **A gate that could never pass.** We set the cost ceiling from the 164-feature model's
   metrics in Week 4, then deployed a different model. Nobody noticed until Week 7, when the
   gate rejected every challenger, including ones as good as the champion. A gate's limits
   must be tied to the model that actually serves, and re-checked when it changes.
4. **A slow step.** `docker build` in Cloud Shell stalled for a long time on downloading the
   base image in Week 5. Building with Cloud Build instead took minutes. When a step is slow,
   move it to where the network and machines are.
5. **Small numbers.** Many of our conclusions (model against baseline, challenger against
   champion, fairness catch rates) rest on fewer than 100 defaulters. Reporting intervals kept
   us from claiming improvements that were only noise.

## 7. Next steps

With another month we would:

- **Fix the gate** so the cost limit is relative to the serving champion, in its own reviewed
  pull request, then rerun the comparison.
- **Fail safe on broken inputs:** send applications with a missing external score to manual
  review while the missing-value alert is active, instead of letting the model guess.
- **Retrain on outcomes, not on drift alone,** and exclude rows from known feed outages
  (batch 2's EXT_SOURCE_3) from training.
- **Add a human approval step** before any promotion, and a canary that sends 10% of traffic
  to a new model first.
- **Send alerts to people** (email or chat through a log-based alerting policy), with a named
  on-call owner.
- **Study the age gap** with other feature sets, and add fairness metrics to the live
  monitoring.
- **Recalibrate on recent applicants:** batch 2 showed the scores were too low when the
  default rate doubled, even though the ranking held.
