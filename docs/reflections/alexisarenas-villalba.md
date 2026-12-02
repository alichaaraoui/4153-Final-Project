# Individual reflection

Name: Alexis Arenas-Villalba · Team: T Triple A

## What I built

- **Week 1:** the exploratory data analysis notebook.
- **Week 3:** `cross_validate_auc`, isotonic calibration, feature pruning down to 5
  features, and the final model (version 1), which our live service still runs.
- **Week 6:** the model card.
- **Week 7:** the decision record, and minutes 4-6 of the demo (the retrain build and its
  `decision.json`).

## The hardest problem I solved

Cross-validation in Week 3: giving each training applicant a score from a model that never
saw that applicant. Small mistakes break it without an error, like reusing one model object
in every fold instead of a fresh `clone`, or putting scores back in the wrong rows. The
tests helped. One trains on random labels and expects an AUC near 0.5; a higher AUC means
a model saw the rows it scored. Next time I would write a check like that myself before
writing the function.

## Something I understand now that I did not in Week 1

Scores can look fine while the decisions go wrong. In Week 6, batch 2 looked almost normal
to our monitoring: the approval rate was 58.3% and the mean score barely moved. When the
true outcomes arrived in Week 7, its default rate was 16.1%, double the validation rate.
In Week 1 I thought a good validation AUC meant a good model. Now I know a model has to be
checked against real outcomes after it goes live.

## How the team worked

What worked was that, from the beginning, we communicated outside of class and divided and
conquered the work. For future teams, I
would choose a team leader to check that each week's work fits with the weeks before.
