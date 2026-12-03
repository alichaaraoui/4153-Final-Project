# Individual reflection

Name: Ali Chaaraoui · Team: Ali Chaaraoui, Timothy Lin, Addison, Alexis Arenas-Villalba

## What I built

In Weeks 1 and 2 I set up the repository and wrote the data foundations: `load_split`,
`clean_application`, the evaluation functions, the feature pipeline with validation, and the
leakage table. In Week 3 I added a boosting variation and fixed undersampling. In Week 4 I wrote the unit, data and model tests and
connected the Cloud Build trigger. In Week 5 I deployed the live Cloud Run service and
measured its latency (p95 of 76 ms). In Week 6 I built the drift report from the live
prediction log and wrote sections 1 to 4 of the monitoring report. In Week 7 I did the
outcomes and rollback practice, built the drift reference, fixed the retrain pipeline so it
ran in Cloud Build, and presented the drift check and alert in our demo.

## The hardest problem I solved

The retrain pipeline worked on my laptop but failed in Cloud Build. The `data` step reads
which model folder the live service is using, and the provided code did that with a small
`python3` command. The Cloud SDK image the step runs in does not include Python, so the step
crashed before the retrain even started. I found the cause by reading the build log line by line. I replaced the Python command with plain shell
(`grep` and `sed`) so the step needs nothing beyond what the image already has. Next time I
would test each build step in the exact image it runs in before merging, not only on my
laptop, where everything is installed.

## Something I understand now that I did not in Week 1

Scores can look fine while the inputs are broken. In batch 2, a data source stopped sending
EXT_SOURCE_3 for many applicants: its missing share jumped from about 20% to 54%, a PSI of
0.54. Yet the model's score PSI was only 0.008, and the approval rate barely moved.
In Week 1 I would have looked at the scores and said everything was fine. Now I understand
why our drift check watches the model's input features and their missing shares, not only
its outputs: by the time the outputs move, or the defaults arrive months later, the damage
is already done.

A related lesson came on demo day. The provided demo lowers applicants' incomes, but our
final model uses only five features and income is not one of them, so that drift could
never reach it. A monitoring plan has to match the model you actually ship.

## How the team worked

What worked: every change went through a branch and a pull request, so the main branch
always passed the quality gate, and we split each week's steps between us so work happened
in parallel. What did not work as well was coordinating the shared cloud on demo day.
Several of us ran steps in the same project within the same hour without telling each other:
an extra batch of normal traffic diluted the drift I was about to show, and an earlier drift
check had already started a retrain, so my first take only showed the cooldown. I also ended
up sending the drifted batch myself because the teammate who planned to was not available.
It cost us a retake. In a future team I would agree at the start of
each week who owns each cloud step, and keep a shared setup note so anyone can run the
system, not just the person who set it up.
