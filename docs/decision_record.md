# Champion / challenger decision record (Week 7)

Team: T Triple A · Date: November 28, 2026 (decision); confirmed by the cloud pipeline on
December 2, 2026

Sources: `reports/retrain/outcomes.md`, `reports/retrain/comparison.md`,
`reports/retrain/decision.json`, and the cloud pipeline's `models/v6/decision.json`.
Costs are per applicant, in units where rejecting one good applicant costs 1 and approving
one defaulter costs 10. Lower is better.

## 1. What the outcomes showed

| Applicants | n | Default rate | Mean score | AUC | Cost per applicant | Bad rate among approved |
|---|---|---|---|---|---|---|
| validation (before going live) | 1,000 | 8.1% | 0.081 | 0.722 | 0.576 | 4.0% |
| batch 1 (live) | 961 | 9.9% | 0.086 | 0.708 | 0.697 | 6.0% |
| batch 2 (live) | 988 | 16.1% | 0.088 | 0.679 | 0.891 | 9.9% |

Batch 1 was slightly worse than validation (+0.121 per applicant, 121 units per 1,000
applicants). Batch 2 was much worse: +0.315 per applicant, or **315 units per 1,000
applicants**, the same as wrongly rejecting 315 good applicants. The bad rate among approved
loans rose from 4.0% to 9.9%. On batch 2 the model cost more than rejecting everyone (0.839
per applicant). The main cause is that defaults doubled (8.1% to 16.1%) while the model's
mean score barely moved (0.081 to 0.088), so the model badly underestimated risk. AUC fell
from 0.722 to 0.679, which is inside the validation AUC's 95% interval (0.662 to 0.782). The
ranking got only a little worse, but the scores were far too low for this population.

In Week 6 the monitoring said that batch 1 looked like training data, and that batch 2's
only change was EXT_SOURCE_3: missing for 53.6% of applicants instead of 20.0% (PSI 0.540).
It also said the model's output was stable: approval rate 58.3%, mean score 0.0875, score
PSI 0.008. It found the broken data, but it could not show the cost, because a stable score
tells you nothing about defaults. Only the outcomes showed that batch 2 was the expensive
batch.

## 2. The challenger

**Version 2** (`models:/credit-risk@challenger`), trained with exactly the champion's
recipe: hist gradient boosting with the tuned Week 3 settings, isotonic calibration, and the
same 5 features (DAYS_EMPLOYED, OWN_CAR_AGE, EXT_SOURCE_1, EXT_SOURCE_2, EXT_SOURCE_3). It
was trained on **5,436 applicants**: the 4,000 training applicants plus 1,436 labeled
production applicants from batches 1 and 2, with 511 defaults. The other 564 production
applicants were held out as the recent slice. Its threshold, chosen from its own
cross-validated cost curve, is **0.090**; the champion's is 0.075. Its cross-validated AUC is
0.724 ± 0.041; the champion's was 0.738 ± 0.020.

We trained on production applicants because they look like the people the model will see
next. Their default rate is higher, and the champion has never seen it. The risk is batch 2:
EXT_SOURCE_3 went missing because the data feed probably broke, not because the applicants
changed. A model trained on those rows learns that missing EXT_SOURCE_3 is normal, and it
could link it to the higher default rate in that batch. If the feed is fixed, that pattern
no longer holds. We cannot yet tell how much of batch 2's higher default rate comes from the
applicants and how much from the broken feature.

## 3. The comparison

Each model uses its own threshold. Intervals are paired 95% bootstrap intervals of
challenger minus champion.

| Slice | Metric | Champion v1 | Challenger v2 | Difference [95% interval] |
|---|---|---|---|---|
| validation (1,000; 81 defaults) | AUC | 0.722 | 0.722 | −0.000 [−0.015, +0.015] |
| validation | cost | 0.576 | 0.566 | −0.010 [−0.040, +0.027] |
| recent (564; 72 defaults) | AUC | 0.716 | 0.722 | +0.006 [−0.017, +0.029] |
| recent | cost | 0.745 | 0.734 | −0.011 [−0.110, +0.082] |

The challenger is slightly better on three of the four numbers, but **every interval
contains zero**. None of the differences is reliable: all could be chance. On the recent
slice, the cost interval runs from 110 units cheaper to 82 units more expensive per 1,000
applicants. Approval rates differ too: on validation the challenger approves 63.9% (champion
60.7%), and on the recent slice 58.7% (champion 59.6%). Its bad rate among approved is 6.9%
on the recent slice (champion 7.1%).

Each model uses its own threshold because the threshold is part of the model. Each model's
scores are calibrated on its own training data, and its threshold minimises cost on those
scores. The challenger's scores are higher on average (mean 0.090 vs 0.081 on validation). A
shared threshold would be wrong for one of them, and we would be comparing the threshold
rather than the model.

## 4. The gate

Our Week 4 gate (`config/gate.yaml`) judged the challenger on the validation slice, with the
champion as the model it must not fall behind:

| Rule | Limit | Challenger | Result |
|---|---|---|---|
| AUC floor | at least 0.700 | 0.722 | pass |
| Cost limit | at most 0.537 | 0.566 | **fail** |
| AUC drop against the champion | at least 0.722 − 0.051 = 0.671 | 0.722 | pass |
| Model tests | 0 failures allowed | 4 passed, 0 failed, 0 xfail | pass |

No model test failed, and none passed unexpectedly. The four tests (minimum AUC, weekday
does not change the score, gender does not change the score, higher income does not raise
risk) all passed. There are no xfail tests, so none could pass unexpectedly.

The gate failed on cost. But **the champion would fail the same rule** (0.576 > 0.537). We
set the 0.537 limit from the cost of the 164-feature model in `reports/gate_metrics.json`,
not from the 5-feature model that serves. As written, the gate can only accept a model
cheaper than one we never deployed.

## 5. The decision

**Decision:** KEEP version 1

We followed our rule (`decision.json`): the gate failed, so the decision is keep. We did not
overrule it. Even without the gate failure, the challenger's advantage was too small to
justify a switch: about 0.01 per applicant on both slices, with intervals that include zero.
It was also partly trained on batch 2, whose EXT_SOURCE_3 values we believe came from a
broken feed. Our `decide` rule would have promoted it if the gate had passed (recent cost
0.734 ≤ 0.745 + 0.0), so the gate made the decision.

What would change our mind: (1) the EXT_SOURCE_3 feed is repaired and a challenger trained on
clean data beats the champion; (2) more labeled batches make the recent slice large enough
that the cost interval no longer contains zero; (3) we revise the cost limit to be relative
to the serving champion rather than the 164-feature model. We would make that change on its
own, in a reviewed pull request, not to let this challenger through.

## 6. What we did

Commands, on a laptop:

```
python run.py outcomes     # reports/retrain/outcomes.md
python run.py retrain      # challenger = version 2, alias challenger
python run.py champion     # compare, gate, decide -> KEEP
```

Because the decision was keep, we did not run `python run.py promote`, export, upload, or a
service update for version 2. Version 1 stays the champion (alias `staging`,
`reports/champion.json`).

On Wednesday the automated pipeline repeated the decision in the cloud. Cloud Build run
[01e722db](https://console.cloud.google.com/cloud-build/builds;region=global/01e722db-1ec8-449a-8425-310a3722b5d0?project=credit-risk-ttriplea)
(December 2, 2026) loaded the champion from `models/v1`, trained the challenger on the same
5,436 applicants, and registered it as **version 6** in `models/v6/`. Its `decision.json`
has the same numbers as above: gate failed on cost 0.566, decision keep. The `deploy` step
printed `KEPT`, so the service was not changed.

**The version serving now:** `curl -s https://credit-risk-api-685424255950.us-central1.run.app/model-info`
returned `"version":"1"`, `"threshold":0.075` on December 2, 2026.

**Rollback.** A rollback is the promotion done in reverse: point the service at an earlier
version's folder. No new image is built.

- Laptop: `python run.py rollback --version 1` moves the alias `staging` back and exports
  that bundle. We practised it on November 28, 2026; `reports/champion.json` records the
  rollback (back to version 1).
- Cloud Shell:

  ```
  gcloud run services update credit-risk-api --region=us-central1 \
      --update-env-vars=MODEL_BUCKET=gs://credit-risk-models-credit-risk-ttriplea/models/v1
  curl -s $URL/model-info     # check "version":"1"
  ```
