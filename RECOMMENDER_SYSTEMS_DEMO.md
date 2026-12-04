# CMPE 256 - Recommender Systems Presentation Walkthrough

## Our storyline

We use saved quiz results and student preferences to help StudyFlow rank relevant learning resources and next study activities. The system starts with content-based matching and uses collaborative patterns only when enough valid same-catalog interactions exist.

## Demo sequence

1. Start StudyFlow and open the fictional demo account. Select Recommender Systems in Learning Journey.
2. Show Learning signals and weak topics. Point out that accuracy is computed from graded answers.
3. Show Recent Quiz Trend and Topic Accuracy graphs. Explain that these are descriptive and do not imply the algorithm caused improvement.
4. Show the personalized learning resource and the explanation using weak topics and previous feedback.
5. Open Dashboard -> Recommended Learning Resources. Mark a resource Not Helpful. Refresh, and confirm it is filtered. Mark a different resource Helpful to show preference logging.
6. Open Smart Quiz -> Review a submitted attempt. Point out the immutable original citation and the additional TF-IDF/cosine suggested reading. Explain that similarity is not factual certainty.
7. Open Algorithm Lab -> Interactive Lab -> Recommender Systems -> TF-IDF. Select the Coursera catalog and run a top-5 query to demonstrate content ranking without student identities.
8. Choose Cosine Similarity. Explain ranked vector similarity scores.
9. Change dataset to synthetic for Collaborative SVD. Change factor count and compare reconstructed preference values. No Coursera collaborative model is claimed.
10. Choose Hybrid on synthetic resources. Change content and collaborative weights and compare the ranked resource list.
11. Choose Next Best Action. Reduce available minutes and increase weakness weight. Explain the ranking and partial-session capacity rules. The Lab does not edit the real planner.
12. Ask Algorithm Tutor a question about the selected experiment. Explain deterministic and optional local Ollama modes honestly.

## Short speaking script

We built content-based recommendations to work when a new student has very little interaction history. The system matches a student's study needs with resource text and topic metadata. When several real accounts interact with the same resource catalog, collaborative SVD can add another signal. Hybrid ranking combines those signals and student feedback. We measure ranking quality with appropriate held-out metrics on synthetic interactions. We do not assume Hybrid always beats simple popularity. The planner uses explainable rules for deadlines and study capacity, not a magical prediction of a student's future grades.

## Backup plan

Internet retrieval is optional. The app and fixed synthetic Lab dataset work offline. Keep copies of the existing academic notebooks and reproducible result CSVs as backup for the presentation.
