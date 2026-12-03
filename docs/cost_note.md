# Cost note

Team: T Triple A · Project: `credit-risk-ttriplea` · Period: November 4 to December 2, 2026
(from the first Cloud Build trigger to demo day)

**How we got these numbers.** We measured what the project used with `gcloud`
(builds and their minutes, stored image and bucket sizes, prediction log entries) and priced it
at Google Cloud's list prices and free tiers. Our billing account is shared, so these are
**estimates from usage**; the figures in Billing → Reports for this project should match them
to within a few cents.

## What we spent

| Service | Cost so far | What used it |
|---|---|---|
| Cloud Run | ≈ $0.00 | the API (about 5,900 logged predictions plus health and latency checks, about 70 ms each) and the drift-check function (hourly calls for about 3 days). Far inside the free 180,000 vCPU-seconds and 2 million requests a month |
| Cloud Build | ≈ $0.00 | 26 `pr-checks` CI builds (79 minutes), 7 `retrain` builds (22 minutes), 2 manual builds (2 minutes): 103 build-minutes, inside the free 2,500 a month |
| Artifact Registry | ≈ $0.00 | the API images (384 MB) and the function's image (50 MB): 434 MB, inside the free 0.5 GB |
| Cloud Storage | ≈ $0.00 | the model bundles `v1` to `v6` and the training data (5 MB), plus the build and function sources: far inside the free 5 GB |
| Cloud Logging | ≈ $0.00 | about 5,900 prediction entries of about 1 KB each (≈ 6 MB), plus build and function logs: inside the free 50 GiB a month |
| Cloud Scheduler | ≈ $0.00 | one job, `drift-check`; 3 jobs per billing account are free |
| Total | **≈ $0.00 to $1.00** | out of the $300 credit. The upper end covers small items we cannot measure without billing access (network egress, storage operations) |

## What it would cost per month

**As it is now** (hourly checks, about 4 retrains, a few batches of 1,000 predictions):

- Drift check: 24 × 30 = 720 calls × about 10 s × 1 vCPU = 7,200 vCPU-seconds: free.
- Retrains: 4 × about 3 minutes = 12 build-minutes; CI: about 30 × 3 = 90 minutes: free.
- Predictions: 3,000 × 0.07 s = 210 vCPU-seconds: free.
- **≈ $0 a month.** Every part fits inside the free tiers.

**For a real lender with 10,000 applications a day** (300,000 a month), without free tiers:

| Cost | Grows with traffic? | Estimate |
|---|---|---|
| Cloud Run compute for `/predict`: 300,000 × 0.07 s = 21,000 vCPU-seconds × $0.000024, plus 21,000 GiB-seconds × $0.0000025 | yes | ≈ $0.55 |
| Cloud Run requests: 0.3 million × $0.40 per million | yes | ≈ $0.12 |
| Prediction logs: 300,000 × 1 KB ≈ 0.3 GiB × $0.50 per GiB | yes | ≈ $0.15 |
| Drift check: 720 calls; reads up to 10,000 log entries per call (about 420 an hour at this traffic) | slowly | ≈ $0.20 |
| Retrains: 4 × 10 minutes × $0.006 per minute | no | ≈ $0.24 |
| Images and bundles: about 2 GB kept × $0.10 per GB | no | ≈ $0.20 |
| Scheduler | no | $0.10 |
| **Total** | | **≈ $1.50 a month** |

The **largest cost would be a decision to remove cold starts**: `--min-instances=1` keeps one
1 vCPU / 1 GiB instance running all month, about 2.6 million seconds × ($0.000018 per
vCPU-second + $0.000002 per GiB-second) ≈ **$52 a month**, more than 30 times everything else.
Our measured p95 was 76 ms with `--min-instances=0`, so we do not need it at this traffic. At
real-lender scale the cloud bill stays small; the real costs are people (reviewers, on-call)
and the 10:1 cost of wrong decisions, not compute.

## How we kept it cheap

- **Min instances 0, max instances 2** (`autoscaling.knative.dev/maxScale: 2`): the service
  costs nothing when nobody calls it, and a mistake (a loop sending requests) cannot scale it
  past two instances.
- **The drift check needs no data download:** it reads 60 minutes of logs and a small summary
  file (`drift_reference.json`), not the training data.
- **A 6-hour cooldown** on retrains, so a drifted afternoon starts one build, not six.
- **Small images and bundles:** 5 features, a 396 KB model, and one bucket folder per version
  instead of an MLflow server running all day.
- **A budget alert:** the billing account owner should set one on this project (for example
  $10 with alerts at 50%, 90% and 100%). We could not confirm it from our accounts, because
  budgets live on the billing account, not the project.

**The one change that would save the most:** an Artifact Registry cleanup policy that keeps
only the last 3 API images. Each deploy adds an image of about 380 MB; without cleanup, storage
grows with every release, and it is the only cost here that grows on its own while the system
sits idle.
