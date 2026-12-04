# Threat detection in online comments


## Introduction

This repo makes use of multiple types of text classifers to predict whether a comment is threatening or non-threatening. It compares the performance of multiple different classifiers, such as RNN and Logistic Regression against each other to determine which model is the best at threat classification.

This dataset makes use of the ThreatCore dataset. This dataset combines and reclassifies multiple publically available threatening-commentary datasets, as well as synthetically generated threatening comments under a single unified definition of threat. Comments in this dataset are classified between explicit threats, implicit threats and non-threats. This provides a consistent benchmark for threat detection.

This line of inquiry has real world motivation. There are many instances of violent incidents which have been preceded by the attacker making threatening comments online, but went unnoticed and unreported beforehand. A machine learning model that can detect threatening comments without human supervision would be a valuable step in detecting concerning behavior online from individuals.

In the online space, many users make threatening comments on various social media platforms. A majority of these comments go unnoticed and unreported. More concerningly, there are multiple real life cases of violent incidents that were preceded by threatening commentary online, but went unnoticed beforehand. 

The full analysis is in [ThreatIdentifier.ipynb](ThreatIdentifier.ipynb).


## Data Exploration and Preprocessing

Examining the original dataset revealed the following statistics:

![alt text](images/threat_distribution.png)

I combined the implicit and explicit threat labels together. As we are primarily concerned with threat detection, whether the threat is explicit or implicit doesn't matter. Threats account for approximately 57% of the stratified test set. 

Using pandas, I filtered missing and empty text, normalised Unicode and whitespace, and removed duplicate comments. I then lowercased the text and stripped most punctuation. I made the decision to retain stopwords, so that overall context and negation were preserved.


## Model Training, Testing and Evaluation

I used a stratified split with a fixed random seed of `2026`: 72% of comments for training, 8% for validation and 20% for testing. Both models used the same comments in each split. The TF-IDF vectoriser and the RNN tokenizer learned their vocabularies from the training comments.

| Model | Training approach |
|---|---|
| TF-IDF + logistic regression | A scikit-learn pipeline represents comments using individual words and adjacent word pairs. It retains terms appearing in at least two training comments, applies sublinear term-frequency scaling and fits a logistic regression classifier. |
| SimpleRNN | A Keras model processes sequences padded or truncated to 300 tokens using a 10,000-token vocabulary limit, a 16-dimensional embedding and a 64-unit recurrent layer. I compared batch sizes of 16, 32 and 64 using validation loss. Early stopping restored the weights from the epoch with the lowest validation loss. |

For the model comparison, I classified comments as threats at a balanced score of 0.5. Threat precision measures the share of alerts that are labelled threats. Threat recall measures the share of labelled threats detected. I also calculated average precision to assess how well each model ranked threats across thresholds.

An earlier SimpleRNN run on the 4,353-comment test set correctly classified 3,785 comments (86.95% accuracy), with 399 missed threats and 169 false alerts. That run preceded the change to fitting the tokenizer on training text alone. The comparison below uses the revised workflow and reports validation results for both models.

## Model Comparison

| Model | Threat precision | Threat recall | Threat F1 | Average precision | Missed threats | False alerts |
|---|---:|---:|---:|---:|---:|---:|
| TF-IDF + logistic regression | 0.888 | 0.893 | 0.890 | 0.943 | 107 | 112 |
| SimpleRNN | 0.901 | 0.851 | 0.875 | 0.944 | 149 | 93 |

**TF-IDF + logistic regression caught 42 more threats at the cost of 19 additional false alerts.** Its 4.2-percentage-point advantage in recall also gave it the higher threat F1 score. Due to the nature of this task, we care more about threat recall than false alerts, as a missed threat could have a much greater real world impact than a false alert. Currently, at this threshold, logistic regression is the more suitable model for catching and detecting threats. While the SimpleRNN produced fewer false alerts and had higher precision, this came at a cost of more missed threats.
