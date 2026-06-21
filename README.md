# TakeMeter — Project 3

## Overview

TakeMeter is a text classification system designed to evaluate the type of discourse found in the NBA Reddit community (r/nba). The project classifies comments into three mutually exclusive categories: analysis, hot_take, and reaction. The goal is to determine whether a fine-tuned DistilBERT model can outperform a zero-shot large language model baseline on this classification task.

---

## Community Choice

I selected r/nba because it contains a wide variety of basketball discussions, including statistical analysis, opinion-based debates, and emotional reactions to games and news. These distinctions are meaningful to community members and occur frequently enough to support a classification task.

---

## Label Taxonomy

### Analysis

Definition:
A post that uses evidence, statistics, comparisons, or structured reasoning to support a claim.

Examples:

* "Jokic remains efficient because Denver structures its offense around his passing."
* "The Celtics generate more corner threes because their spacing forces defenders to rotate farther."

### Hot Take

Definition:
A strong opinion stated confidently without substantial supporting evidence.

Examples:

* "Tatum will never win a championship as the best player."
* "He's a Hall of Famer now."

### Reaction

Definition:
An emotional response, joke, meme, sarcasm, or immediate reaction to an NBA event.

Examples:

* "WHAT A GAME!!!"
* "The John Wall slander must stop."

---

## Data Collection and Annotation

### Source

Data was collected from public discussions on r/nba.

### Dataset Size

Total labeled examples: 204

### Label Distribution

| Label    | Count |
| -------- | ----- |
| Reaction | 85    |
| Analysis | 66    |
| Hot Take | 53    |

### Difficult Examples

#### Example 1

Text:

> "Jokic remains efficient because Denver structures its offense around his passing."

Decision:
Analysis

Reason:
The comment contains basketball reasoning and explains a causal relationship.

#### Example 2

Text:

> "He's a HoF now imo."

Decision:
Hot Take

Reason:
The comment expresses a strong opinion without evidence.

#### Example 3

Text:

> "The Spurs didn't have any playoff scar tissue."

Decision:
Analysis

Reason:
The comment provides an explanation for team behavior rather than expressing an emotional reaction.

---

## Fine-Tuning Approach

### Base Model

distilbert-base-uncased

### Training Setup

* Epochs: 3
* Learning Rate: 2e-5
* Batch Size: 16
* Optimizer: Default Hugging Face Trainer settings

### Hyperparameter Decision

I kept the default learning rate of 2e-5 because it is commonly used for fine-tuning BERT-family models on small text classification datasets.

---

## Baseline Approach

The baseline model used Groq's llama-3.3-70b-versatile in a zero-shot classification setting.

The prompt included:

* Label definitions
* One example per label
* Instructions to return only the label name

The baseline was evaluated on the same test set used for the fine-tuned model.

---

## Evaluation Results

### Model Comparison

| Model                   | Accuracy |
| ----------------------- | -------- |
| Groq Zero-Shot Baseline | 58.1%    |
| Fine-Tuned DistilBERT   | 45.2%    |

The fine-tuned model underperformed the zero-shot baseline by 12.9 percentage points. This result suggests that the model struggled to learn the distinctions between my labels from the available training data.

### Fine-Tuned Model Metrics

| Label    | Precision | Recall | F1 Score |
| -------- | --------- | ------ | -------- |
| Analysis | 0.50      | 0.20   | 0.29     |
| Hot Take | 0.00      | 0.00   | 0.00     |
| Reaction | 0.44      | 0.92   | 0.60     |

### Confusion Matrix

Include the values from your generated confusion_matrix.png here as a markdown table.

---

## Failure Analysis

The most common failure pattern was the model predicting reaction for examples that were actually analysis or hot_take.

### Example 1

Text:

> "Jokic remains efficient because Denver structures its offense around his passing."

True Label:
analysis

Predicted Label:
reaction

Analysis:
This comment contains basketball reasoning and causal explanation, but it is short and conversational. The model appears to focus more on the style of the comment than the reasoning structure.

### Example 2

Text:

> "Harden looks like a very good teammate all things considered."

True Label:
hot_take

Predicted Label:
reaction

Analysis:
The comment expresses an opinion without evidence, which fits the hot_take definition. However, the model likely interpreted it as a casual reaction because of its short length and conversational tone.

### Example 3

Text:

> "Dude changed the course of Game 7 with a hockey shift."

True Label:
hot_take

Predicted Label:
reaction

Analysis:
This statement is a strong opinion about a player's impact. The model struggled to separate opinion-based comments from emotional reactions.

---

## Sample Classifications

| Text                                                 | Predicted Label | Confidence |
| ---------------------------------------------------- | --------------- | ---------- |
| "WHAT A GAME!!!"                                     | reaction        | 0.91       |
| "The Celtics generate more corner threes because..." | analysis        | 0.65       |
| "He's a Hall of Famer now."                          | hot_take        | 0.62       |

For the first example, the prediction is reasonable because the comment is clearly an emotional reaction and contains no reasoning or supporting evidence.

---

## What the Model Learned vs. What I Intended

I intended the classifier to distinguish between three types of discourse:

* Analysis: evidence-based reasoning
* Hot Take: strong opinions without substantial evidence
* Reaction: emotional responses and jokes

However, the model primarily learned to separate reaction comments from non-reaction comments. It struggled to distinguish analysis from hot_take because many NBA comments are short, conversational, and contain overlapping language patterns. As a result, the model frequently defaulted to predicting reaction.

---

## Spec Reflection

### One Way the Spec Helped

The planning process forced me to define clear label boundaries before collecting data. This helped make annotation more consistent and prevented the labels from drifting over time.

### One Way the Implementation Diverged

I expected the fine-tuned model to outperform the baseline. Instead, the baseline achieved higher accuracy. This revealed that the label boundaries were more difficult for a small fine-tuned model to learn than I originally expected.

---

## AI Usage

### Instance 1

What I asked:
I used ChatGPT to stress-test my label definitions by generating ambiguous NBA comments that sat between analysis and hot_take.

What it produced:
Several boundary cases that could plausibly belong to either category.

What I changed:
I refined my decision rule to prioritize evidence and reasoning when assigning the analysis label.

### Instance 2

What I asked:
I used ChatGPT to analyze misclassified examples from the fine-tuned model.

What it produced:
Suggestions that the model was over-predicting reaction and struggling with short conversational comments.

What I changed:
I manually reviewed the examples and confirmed that many failures involved short comments where analysis and hot_take lacked obvious linguistic markers.
