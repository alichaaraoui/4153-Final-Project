# Individual reflection

Name: Addison Amadi · Team: T Triple A

## What I built

I worked on pieces of the credit-risk project from the feature table through monitoring. In Week 2 I worked on aggregating the previous-application data and defining the feature schema. In Week 3 I worked on the model definitions, tuning, and threshold selection. In Week 4 I added feature tests and implemented checks for when the model fails the quality gate. In Week 6 I worked on prediction logging and the function that explains an applicant's score. In Week 7 I implemented the outcome performance calculations and the function that determines which drift alerts fire for a window. I also practiced the Cloud Run rollback for the demo.

## The hardest problem I solved

The rollback was the part I had to work through most carefully. At first I was unsure where to check the model version. Cloud Shell was where I ran the update, and `/model-info` was the URL I needed to open in a browser. I listed the model folders in Cloud Storage, checked that the version 3 bundle had the expected files, and pointed the service at it. Seeing version 3 in the API response made the process click for me. I then pointed the service back to the version 1 folder. Next time I would write down the starting folder, open the verification page before changing anything, and time the drill from the command to the response that confirms the original version is serving.

## Something I understand now that I did not in Week 1

At the start I mostly thought about how well a model scored on validation. I now understand why a stable score distribution can hide a real performance problem. In our second replay batch, the model's average prediction was about 8.8%, even though 16.1% of the applicants had payment difficulties. The approvals still looked fairly normal, but the cost per applicant had gone up. The missing external score gave us an early warning, and joining the predictions to outcomes told us how much performance had changed. That made it easier for me to see what each kind of monitoring is actually measuring.

## How the team worked

Splitting the project by week helped us work on separate parts and gave us something concrete to integrate each time. By the end, the pieces depended heavily on one another. An alert depended on what we logged, and a retrain depended on which model the service was actually loading. In a future team project, I would rehearse those handoffs together earlier. I would also keep one short shared record of the serving version, the latest gate decision, and the commands for verifying both. That would make changes easier to review and the final demo easier to explain.
