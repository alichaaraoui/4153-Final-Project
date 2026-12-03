<!-- PROVIDED: copy this file to docs/runbook.md and fill in every placeholder.
     Written for a teammate who is woken up at 3 am: exact commands, no theory. -->

# Runbook: credit-risk service

Team: T Triple A · Service: credit-risk-api (https://credit-risk-api-685424255950.us-central1.run.app/) · Project: credit-risk-ttriplea · Bucket: gs://credit-risk-models-credit-risk-ttriplea

## Who and where

* Service: Cloud Run, credit-risk-api

* Region: us-central1

* Current production model: Version 1

* Health check: https://credit-risk-api-685424255950.us-central1.run.app/health

* Model information: https://credit-risk-api-685424255950.us-central1.run.app/model-info

Useful locations:

* Cloud Run service: Google Cloud Console → Cloud Run → credit-risk-api

* Logs: Google Cloud Console → Logging → Logs Explorer

* Drift alerts: search for drift_alert in Logs Explorer

* Cloud Build: Google Cloud Console → Cloud Build → History

* Model artifacts: Cloud Storage → project bucket → models/
## 1. A drift alert fires

A drift alert indicates that incoming production applicants are beginning to differ from the reference data used to train the model.

Start by checking the drift report and the corresponding prediction logs.

From the project directory:

* python run.py monitor

Review the generated reports in:

* reports/monitoring/

**First three checks**

1. Check which features changed.

Pay particular attention to the five model features:

* EXT_SOURCE_1

* EXT_SOURCE_2

* EXT_SOURCE_3

* DAYS_EMPLOYED

* OWN_CAR_AGE

2. Check PSI (Population Stability Index).

Compare the production feature distributions against the training/reference distributions. Identify which features have the largest PSI values and whether they exceed the configured alert thresholds.

3. Check missing-value shares.

Determine whether missing values have increased unexpectedly. Check whether the upstream data pipeline changed its schema, stopped providing a feature, or introduced a different representation for missing values.

**Before taking action, distinguish between:**

* Upstream data bug: A feature disappeared, changed format, or is being populated incorrectly.

* Real applicant population change: The incoming applicant population has genuinely changed.

* Temporary anomaly: A small or unusual batch produced an isolated change.

Do not retrain simply because PSI increased. First verify the data source and the affected features.

**Retraining decision**

* Allow retraining only after confirming that the incoming data is valid and representative of the population the model should serve.

* Stop retraining if there is an upstream schema problem, missing or corrupted data, an unexplained distribution change, or insufficient evidence that the new data is appropriate.

* Never replace the serving model until the candidate has passed evaluation and validation.

Notify the project/model owner and the on-call teammate. Record the affected features, PSI values, missing shares, and the decision to proceed or stop.

## 2. The service is slow or failing

**Check service health**

Run:
```
curl https://credit-risk-api-685424255950.us-central1.run.app/health
```

Expected response:

{
  "status": "ok",
  "model_loaded": true,
  "model_version": "1"
}

Check the currently serving model:
```
curl https://credit-risk-api-685424255950.us-central1.run.app/model-info
```
**Check Cloud Run**

Open Google Cloud Console → Cloud Run → credit-risk-api.

Inspect:

* Request latency (especially p95).
* Request count and HTTP error rate.
* Container instance count.
* CPU and memory utilization.
* Container startup and restart events.

Slow response definition: p95 latency above 76.45 ms

Check logs

Open Logs Explorer and filter for:
```
resource.type="cloud_run_revision"
resource.labels.service_name="credit-risk-api"
```
Look for Python exceptions, failed requests, model-loading errors, and container startup failures.

**Common causes and actions**

1. Cold starts

Symptoms:

* First request after inactivity is slower.
* Subsequent requests return to normal latency.

Actions:

* Check instance startup time and request latency.
* Check whether the model takes unusually long to load.
* If cold starts are responsible, consider a minimum instance configuration.

2. Bad model bundle

Symptoms:

* Service fails to start.
* Model-loading exceptions appear in the logs.
* /health reports that the model is not loaded.

Actions:

* Check the deployed model directory and its files.
* Check that the model and metadata belong to the same version.
* If the bundle is broken, follow Section 3 to roll back.

3. Instance limit or resource exhaustion

Symptoms:

* Increased latency, failed requests, or resource utilization near configured limits.

Actions:

* Inspect Cloud Run instance limits, CPU, and memory.
* Check whether instances are restarting or reaching concurrency limits.
* Increase resources or instance limits only after identifying the bottleneck.

Do not repeatedly redeploy the service without identifying the cause.

## 3. A bad model is serving: roll back

The goal is to restore the last known-good model version.

Step 1: Identify the previous version

Check the available model artifacts in the Cloud Storage bucket:
```
gs://BUCKET_NAME/models/
```
Identify the previous known-good version.

Current serving version: 1

Step 2: Roll back locally

From the project root, activate the virtual environment and run:
```
python run.py rollback --version N
```
Replace N with the previous known-good model version.

Step 3: Restore the Cloud Run model

Open Google Cloud Shell and run the deployment update command using the previous model's folder.
```
gcloud run services update credit-risk-api \
  --region us-central1 \
  --update-env-vars MODEL_DIR=gs://BUCKET_NAME/models/VERSION
```
IMPORTANT: Confirm the actual environment variable name and folder structure against docs/deployment.md before executing this command.

Step 4: Verify the rollback

Check service health:
```
curl https://credit-risk-api-685424255950.us-central1.run.app/health
```
Check model information:
```
curl https://credit-risk-api-685424255950.us-central1.run.app/model-info
```
Confirm that:

* The service reports status: ok.
* model_loaded is true.
* model_version matches the previous known-good version.
* /model-info reports the expected model metadata.

Do not consider the rollback complete until the deployed version has been verified.

## 4. After an incident

Record the incident in the project incident log.

Include:

* Date and time the incident started and ended.
* What triggered the incident.
* Affected model version and service revision.
* Relevant PSI values and missing-value shares, if applicable.
* Cloud Run errors and relevant log entries.
* Root cause, if identified.
* Actions taken and commands executed.
* Whether a rollback or retraining was performed.
* Previous and restored model versions.
* Time required to restore service.
* Follow-up actions to prevent recurrence.

Save supporting reports and evidence in the project repository under the appropriate reports/ directory.

Notify the project owner and the rest of the team when the service is healthy and the incident is resolved.
