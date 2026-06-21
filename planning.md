# TakeMeter Planning

## Community

I selected r/nba because it contains a wide variety of basketball discussions, including statistical analysis, opinion-based debates, and emotional reactions to games and news. These distinctions are meaningful to community members and occur frequently enough to support a classification task.

---

## Labels

### Analysis

Definition:
A post that uses evidence, statistics, comparisons, or structured reasoning to support a claim.

Examples:

* "The Celtics generate more corner threes because their spacing forces help defenders to rotate farther."
* "Jokic's efficiency remains high because Denver structures its offense around his passing."

### Hot Take

Definition:
A strong opinion stated confidently without substantial supporting evidence.

Examples:

* "Tatum will never win a championship as the best player."
* "This team is the most overrated team in the league."

### Reaction

Definition:
An emotional response to a game, trade, injury, or event.

Examples:

* "WHAT A GAME!!!"
* "I can't believe they traded him."

---

## Hard Edge Cases

Example:
"LeBron is overrated because his playoff win rate against top-seeded teams is below .500."

Possible labels:

* Analysis
* Hot Take

Decision rule:
If evidence is the primary focus and supports a reasoned argument, label Analysis. If the evidence mainly supports a bold opinion, label Hot Take.

---

## Data Collection Plan

I will collect at least 200 public comments and posts from r/nba.

Target distribution:

* Analysis: ~70
* Hot Take: ~70
* Reaction: ~60

If one label is underrepresented, I will collect additional examples from game threads, post-game discussions, and opinion posts until the distribution is more balanced.

---

## Evaluation Metrics

I will evaluate the classifier using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

Accuracy alone is insufficient because it does not show which labels are being confused. Precision, recall, and F1 provide class-level performance, while the confusion matrix helps identify common classification mistakes.

---

## Definition of Success

The project will be considered successful if:

* Overall accuracy is at least 75%
* Per-class F1 score is at least 0.70
* The fine-tuned model outperforms the Groq baseline on overall accuracy and at least two labels

---

## AI Tool Plan

### Label Stress Testing

I will use ChatGPT to generate ambiguous posts that sit between Analysis and Hot Take. If I cannot classify them consistently, I will refine my label definitions.

### Annotation Assistance

I may use ChatGPT to pre-label a small batch of examples. All labels will be manually reviewed and corrected before being included in the dataset.

### Failure Analysis

After training, I will provide misclassified examples to ChatGPT and ask it to identify patterns. I will verify any suggested patterns manually before including them in my evaluation report.
