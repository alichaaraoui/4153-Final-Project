# The automated loop (Week 7)

Team: T Triple A (Ali Chaaraoui, Timothy Lin, Addison, Alexis Arenas-Villalba)

| Part | Value |
|---|---|
| Drift-check function URL | https://drift-check-qw5gfidolq-uc.a.run.app (Cloud Run function, gen 2, us-central1, private: `--no-allow-unauthenticated`) |
| Function's service account and roles | `drift-check@credit-risk-ttriplea.iam.gserviceaccount.com`: Logs Viewer (project), Cloud Build Editor (project), Storage Object Admin on the bucket `credit-risk-models-credit-risk-ttriplea`, Service Account User on the build account |
| Schedule | Cloud Scheduler job `drift-check`, `0 * * * *` (minute 0 of every hour), us-central1, calls the function with an OIDC token as `drift-check@...` |
| Retrain trigger | `retrain`, id `e1b57bc8-9426-498b-a1c2-db95a8878f0a`, manual invocation on `main`, file `cloudbuild_retrain.yaml`, `_BUCKET=credit-risk-models-credit-risk-ttriplea`, service account `cloud-build-ci@credit-risk-ttriplea.iam.gserviceaccount.com` (the same as our Week 4 `pr-checks`) |
| A finished retrain build | https://console.cloud.google.com/cloud-build/builds;region=global/01e722db-1ec8-449a-8425-310a3722b5d0?project=credit-risk-ttriplea (December 2, 2026, 20:19 UTC, started by the drift-check function, SUCCESS) |
| What that build decided | Registered version 6 in `models/v6/`; decision **keep**: the gate failed on cost (0.566 above the ceiling 0.537). The `deploy` step printed `KEPT` |
| The version serving now | Version 1, threshold 0.075 (`/model-info`, December 2, 2026); the service loads `gs://credit-risk-models-credit-risk-ttriplea/models/v1` |

The registry holds `models/v1/` (the champion) and the challengers `v3/` to `v6/`, one per
successful retrain build: two started by hand on November 30 while we wired the pipeline, and
two started by drift alerts on December 2 (20:01 and 20:19 UTC). Every one of them was kept,
for the same reason.

## Our alert thresholds, and why

All values are in `config/alerts.yaml` and were copied into
`reports/monitoring/drift_reference.json` by `python run.py reference`. The numbers come from
our Week 6 monitoring of batch 1 (normal) and batch 2 (the broken EXT_SOURCE_3 feed).

- **`psi_alert: 0.25`.** The usual "major drift" line, as in Week 6. It catches batch 2's
  EXT_SOURCE_3 (PSI 0.54) with room to spare, and it stays far above normal noise: in batch 1
  the largest feature PSI was 0.022. A lower line such as 0.1 would still be quiet on batch 1,
  but with only 100 to 1,000 predictions per hour the PSI moves more from chance, so we kept
  the alert for changes that are clearly real.
- **`missing_increase: 0.10`** (10 points). Batch 2's EXT_SOURCE_3 went from 20% to 54%
  missing (+34 points); in batch 1 no feature's missing share moved by more than about 3
  points (EXT_SOURCE_1: 57% to 54%). A broken data feed shows up first as missing values, and
  this alert is more sensitive to it than the PSI: on demo day the hour held about 1,000
  normal and 1,000 batch-2 predictions, so EXT_SOURCE_3's PSI was only 0.15 (no PSI alert),
  but its missing share was 37% (+17 points), and this alert fired.
- **`score_psi_alert: 0.10`.** A change in the scores means the decisions are already
  changing, so this line is lower than the feature line. It is a backstop for changes we do not
  watch directly (a wrong bundle, a changed threshold, a new population). It would **not**
  have caught batch 2: the score PSI was 0.008. That is why we watch the inputs too.
- **`min_requests: 100`.** Below about 100 predictions a PSI over 10 bins is mostly noise. The
  01:00 UTC check on December 3 saw only 2 requests and computed a score PSI of 7.6 and a
  DAYS_EMPLOYED PSI of 8.6, nonsense numbers that would have started a retrain without this
  rule. It returned no alerts, as it should.
- **`window_minutes: 60`.** The same length as the schedule, so every prediction is judged
  exactly once.
- **`cooldown_hours: 6`.** A retrain takes about 3 to 10 minutes, but drift does not go away
  when the build finishes: the next hourly check would see the same bad data and start another
  build. Six hours gives a person time to look before a second one. On demo day the first
  check after an earlier alert answered `skipped: one started at 20:01 (cooldown)`, as
  designed.
- **Watched features.** The top 20 SHAP features, which for our model are all 5 of its inputs
  (EXT_SOURCE_2, EXT_SOURCE_3, DAYS_EMPLOYED, EXT_SOURCE_1, OWN_CAR_AGE), plus
  `extra_features: [EXT_SOURCE_3]`, the feature our batch 2 diagnosis found. It is already in
  the top 5, so listing it is a safeguard in case the SHAP ranking changes. We do **not** watch
  income: our model does not use it, so it is not in the prediction log, and the function can
  only judge what the service logs. **Note for the grader:** `python run.py check` reports
  "the drift check does not watch ['AMT_INCOME_TOTAL']". We did list it at first, but
  `python run.py reference` refuses it ("extra_features ['AMT_INCOME_TOTAL'] are not model
  features"), because our pruned model dropped income in Week 3 (and our Week 4 test
  `test_higher_income_does_not_raise_risk` is one reason). For our model, batch 2's change
  that reaches the model is EXT_SOURCE_3, which we watch.

## The loop, end to end

1. **Traffic.** The service (`credit-risk-api`, Cloud Run, running as `credit-risk-api@...`)
   answers each `/predict` and writes one `prediction` log entry with the exact 5 feature values,
   the probability and the decision.
2. **The schedule.** At minute 0 of every hour, Cloud Scheduler calls the drift-check function
   with an OIDC token for `drift-check@...`. Nobody else can call the function, except project
   owners with `gcloud auth print-identity-token`.
3. **The check.** The function, running as `drift-check@...`, reads
   `monitoring/drift_reference.json` from the bucket (bin edges and training shares only, no
   applicant rows) and the last 60 minutes of `prediction` entries from Cloud Logging. It
   computes each watched feature's PSI and missing share and the scores' PSI, and asks our
   `alerts` function (`functions/drift_check/drift.py`) which alerts fire.
4. **The record.** It always writes `monitoring/last_check.json` to the bucket. If an alert
   fires, it also writes a `drift_alert` log entry with severity WARNING (Logs Explorer query
   `jsonPayload.event="drift_alert"`).
5. **The retrain.** If an alert fires and no retrain started in the last 6 hours, the function
   runs the `retrain` trigger through the Cloud Build API and records the build id in
   `monitoring/state.json`. It cannot deploy anything itself: it can only start that build.
6. **The pipeline.** Cloud Build runs `cloudbuild_retrain.yaml` as `cloud-build-ci@...`:
   - `data` copies the training data from the bucket's private `training/` folder and reads
     which model folder the service loads now (the champion);
   - `retrain` (`src/cloud_retrain.py`) trains the challenger on the training applicants plus
     the labeled production applicants, compares it with the champion on the validation and
     recent slices, runs our Week 4 gate and our `decide` rule, and registers it as
     `models/vN/` (bundle files and `decision.json`);
   - `deploy` points the service at `models/vN/` only if the decision is "promote", using its
     Cloud Run Developer role and Service Account User on `credit-risk-api@...`. Otherwise it
     prints `KEPT`.
7. **Serving.** On "promote", Cloud Run starts a new revision that loads the new folder, and
   `/model-info` shows the new version. On "keep", nothing changes.

**Where a person can stop it:**

- Pause the schedule: `gcloud scheduler jobs pause drift-check --location=us-central1`
  (`resume` to restart).
- Cancel a running build: **Cloud Build → History →** the build **→ Cancel**, or
  `gcloud builds cancel <build id>`.
- Block a promotion: every decision goes through the gate in `config/gate.yaml`, which changes
  only through a reviewed pull request.
- Undo a promotion: point the service back at the previous folder (`docs/runbook.md`, section
  3).

## What we would change for a real lender

1. **Retrain on outcomes, not on drift.** A drift alert says the inputs changed, not that the
   model got worse. The retrain should wait until the outcomes of the drifted period are known.
   Batch 2 is the warning case: its EXT_SOURCE_3 values came from a broken feed, so a model
   retrained on it learns that a broken feed is normal.
2. **A person approves every promotion.** The pipeline would register the challenger and open
   a review request, and a risk owner would sign off before `deploy` runs, with the comparison
   and the fairness numbers by age and gender in front of them.
3. **Alerts that reach people.** Today the alert is a log entry. A log-based alerting policy
   should send it to email or a team chat, with the on-call person named in the runbook.
4. **Fix the gate's cost limit.** The 0.537 ceiling came from the 164-feature model we never
   deployed. Even our serving champion (0.576) fails it, so no challenger can pass. The limit
   should be relative to the serving champion.
5. **Canary releases.** Send 10% of traffic to a promoted model for a few days, compare, and
   only then move everyone, using Cloud Run's traffic splitting.
6. **Fail safe on broken inputs.** When a watched feature's missing share jumps, send the
   affected applications to manual review instead of letting the model fill in the gap.
