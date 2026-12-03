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
