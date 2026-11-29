# Real performance of the live model

Model version 1, threshold 0.075. Batches: the predictions the live service logged, joined with the true outcomes. Written by python run.py outcomes.

| Applicants | n | Default rate | Mean score | AUC | Cost per applicant | Approval rate | Bad rate among approved |
|---|---|---|---|---|---|---|---|
| validation (before going live) | 1000 | 8.1% | 0.081 | 0.722 | 0.576 | 60.7% | 4.0% |
| batch 1 (live) | 961 | 9.9% | 0.086 | 0.708 | 0.697 | 60.5% | 6.0% |
| batch 2 (live) | 988 | 16.1% | 0.088 | 0.679 | 0.891 | 58.3% | 9.9% |

## What the monitoring said in Week 6 (before the outcomes)

| Batch | Approval rate | Mean score | Score PSI | Features with major drift |
|---|---|---|---|---|
| 1 | 60.5% | 0.086 | 0.009 | 0 |
| 2 | 58.3% | 0.087 | 0.008 | 1 |
