# Model Performance Results

This section presents the quantitative evaluation of the **High-Precision NLP Pipeline**, focusing on its ability to accurately distinguish between disaster-related tweets and non-emergency content.

## 1. Primary Classification Metrics
The model was evaluated on a dedicated test set using the following key performance indicators:

| Metric | Score | Definition |
| :--- | :--- | :--- |
| **Precision** | **~0.82** | The ratio of correctly predicted disaster tweets to the total predicted disasters. |
| **Recall** | **~0.70** | The ratio of correctly predicted disaster tweets to all actual disaster tweets. |
| **F1-Score** | **~0.75** | The weighted average (harmonic mean) of Precision and Recall. |
| **Accuracy** | **~0.80** | The overall percentage of correct predictions across both classes. |

## 2. Confusion Matrix Analysis
The confusion matrix reveals the model's strengths in minimizing **False Positives** (False Alarms), which is a core objective of this "High-Precision" pipeline.



* **True Positives (TP):** High count indicates reliable detection of actual emergencies.
* **False Positives (FP):** Kept minimal to ensure that emergency responders are not distracted by irrelevant data.

## 3. Evaluation Summary
By utilizing **Logistic Regression** paired with **TF-IDF vectorization**, the model achieves a precision score that exceeds 80%. This ensures that when the system flags a tweet as a "Disaster," there is a high statistical probability that the event is genuine. The trade-off between Recall and Precision was intentionally skewed toward Precision to prioritize data quality over quantity.