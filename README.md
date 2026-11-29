# Multi-Class News Headline Classification

**A comparative study of text preprocessing, representation, and model complexity**

Undergraduate course project | CSE440: Natural Language Processing | BRAC University

## Research Overview

This study explores how text preprocessing, feature representation,
and model architecture affect news headline classification.

## Research Questions

- How does text preprocessing influence classification performance?
- How do TF-IDF and Word2Vec-based models compare?
- Does increased model complexity improve prediction accuracy?
- Which topic categories are more difficult to distinguish?

## Dataset

The dataset contains news headlines from four categories:

- Science and Technology
- Business
- Sports
- World News

The training set is imbalanced, while the test set contains
12,000 samples, with 3,000 samples per category.

![Class Distribution](figures/class_distribution.png)

*Class distribution before duplicate removal.*

The original datasets were provided by the course instructor.
Only sample data is included in this repository.

## Experimental Methodology

| Component | Experimental variants |
|---|---|
| Preprocessing | None, extreme, balanced |
| Text representation | TF-IDF, Word2Vec (Skip-gram) |
| Classical ML | Logistic Regression |
| Feedforward network | DNN |
| Recurrent networks | SimpleRNN, GRU, LSTM |
| Bidirectional networks | Bi-RNN, Bi-GRU, Bi-LSTM |
| Evaluation metrics | Accuracy, Precision, Recall, Macro F1 |

TF-IDF used unigram and bigram features with up to 20,000
features. Word2Vec used 100-dimensional embeddings.

## Results

### Preprocessing Comparison

Validation results using TF-IDF and Logistic Regression:

| Preprocessing | Accuracy | Macro F1 |
|---|---:|---:|
| None | 91.11% | 91.15% |
| Extreme | 91.19% | 91.26% |
| **Balanced** | **91.31%** | **91.34%** |

### Model Comparison

| Representation | Model | Accuracy | Macro F1 |
|---|---|---:|---:|
| Word2Vec | **Bi-LSTM** | **91.71%** | **91.71%** |
| TF-IDF | Logistic Regression | 91.53% | 91.53% |
| Word2Vec | GRU | 91.42% | 91.40% |
| Word2Vec | LSTM | 91.41% | 91.39% |
| Word2Vec | Bi-GRU | 91.15% | 91.14% |
| TF-IDF | DNN | 90.04% | 90.04% |
| Word2Vec | SimpleRNN | 87.81% | 87.80% |
| Word2Vec | Bi-RNN | 85.97% | 86.02% |

![Model Performance Comparison](figures/model_comparison.png)

*Test metrics were recalculated from the saved confusion matrices
and supersede the original notebook's summary table.*

### Classification Error Analysis

| TF-IDF + Logistic Regression | Word2Vec + Bi-LSTM |
|:---:|:---:|
| ![LR](figures/lr_confusion_matrix.png) | ![Bi-LSTM](figures/bi_lstm_confusion_matrix.png) |

Sports was relatively easy to classify, while greater confusion
occurred between Business, Science and Technology, and World News.

## Key Findings

- Balanced preprocessing performed best, although differences 
  between the three strategies were relatively small.

- Bi-LSTM achieved the highest test accuracy (91.71%), while 
  Logistic Regression achieved comparable performance (91.53%), 
  indicating limited benefits from increased model complexity.

- TF-IDF remained competitive with Word2Vec, suggesting that 
  lexical features are useful for topic classification.

- GRU and LSTM outperformed SimpleRNN, suggesting that gating
  mechanisms contributed to more effective sequence modeling.

- Additional contextual modeling using bidirectionality did 
  not consistently improve predictions.

## Limitations

- Representation and architecture were not independently controlled.
- Word2Vec embeddings were trained on a task-specific corpus.
- Generalization to other datasets was not evaluated.
- Results across multiple random seeds were not reported.

## Future Directions

- Controlled comparison of sparse, static, and contextual representations.
- Ablation studies of individual preprocessing operations.
- Analysis of prediction errors, ambiguity, and model confidence.
- Evaluation of robustness under noisy or incomplete textual inputs.

## Collaboration

This project was conducted collaboratively by three team members, with shared contributions to problem formulation, literature review, methodology, implementation, experimental analysis, and report preparation.
