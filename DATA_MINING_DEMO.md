# CMPE 255 - Data Mining Presentation Walkthrough

## Our storyline

We developed StudyFlow AI to understand how students interact with learning materials and to analyze performance patterns. We show data preparation, unsupervised learning, supervised classification, frequent-pattern mining and their limitations.

## Demo sequence

1. Open `START_STUDYFLOW_DEBUG.cmd`, use fictional demo account and show Dashboard.
2. Open Learning Journey -> Recommender Systems or Data Mining. Show topic accuracy and quiz trend charts. Explain that these use real saved quiz attempts in the current account and descriptive rules, not trained risk probabilities.
3. Open Algorithm Lab -> Interactive Lab -> Data Mining -> EDA. Select `OULAD - 1500 historical enrolments`. Run with feature index 1 and explain the actual distribution.
4. Choose Preprocessing. Change imputation and standardization. Explain input, transformation and output. Note that sample fields may have no missing values, so an unchanged missing count is valid.
5. Choose K-Means. Set K=2, run, then K=5 and run again. Compare inertia and silhouette. Explain why forcing more clusters can reduce inertia without improving meaningful separation.
6. Choose DBSCAN. Change epsilon and minimum samples. Explain dense groups, noise, and why silhouette can be undefined.
7. Choose PCA. Try one and two components. Explain how explained variance changes.
8. Choose Random Forest with the historical OULAD sample. Show holdout F1 and accuracy. Explain that only early course metadata was used and the model is not deployed to real StudyFlow users.
9. Choose Apriori on Synthetic Data. Show 48 fictional students and 461 student-week baskets. Change min_support from 0.075 to 0.3 and explain why fewer patterns normally remain.
10. Open Ask Algorithm Tutor in the Lab and ask, `What does confidence mean in Apriori?` Show current computed metrics and an offline explanation.

## Short speaking script

We chose an adaptive learning use case because the same student activity can support both learning analysis and recommendations. We keep generated demonstration interactions separate from historical OULAD records. First, we explore and clean the data. Next, K-Means and DBSCAN show different ways of discovering groups. PCA reduces numeric features and explains retained variation. Random Forest evaluates a historical result label only in an isolated experiment. Finally, Apriori finds patterns in activity baskets. These results are statistical observations, not proof of causal learning improvement.

## Backup plan

If internet or optional Ollama is unavailable, all core experiments and the deterministic Algorithm Tutor still work locally. If browser setup fails, show the saved notebook evaluations with their labeled data provenance rather than claiming an untested live result.
