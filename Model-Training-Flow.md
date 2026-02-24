# Model Training Flow

This section details the internal mechanics of the `Disaster-Tweet-Classification` pipeline, covering text vectorization, model selection, and performance evaluation based on the project's source code.

## 1. Vectorization Strategy
The pipeline utilizes **TF-IDF (Term Frequency-Inverse Document Frequency)** to transform raw text into numerical features, which is essential for machine learning models to process natural language.
* **N-gram Range:** (1, 2) — Captures both individual words and two-word phrases to maintain contextual meaning.
* **Max Features:** Optimized to reduce dimensionality while retaining the most significant predictors.

## 2. Machine Learning Algorithm
The core classifier is built using **Logistic Regression**, chosen for its efficiency in high-dimensional sparse data environments.
* **Solver:** `liblinear` — Effective for binary classification tasks with smaller datasets.
* **Regularization:** L2 Penalty is applied to prevent overfitting and ensure the model generalizes well to unseen tweets.

## 3. Pipeline Execution Steps
The training sequence follows a structured linear flow:
1.  **Splitting:** Data is partitioned into training and testing sets to validate performance.
2.  **Fitting:** The TF-IDF vectorizer learns the vocabulary and term weights from the training set.
3.  **Transformation:** Both training and test sets are converted into sparse feature matrices.
4.  **Optimization:** The model parameters are tuned to maximize the **Precision** score, ensuring high reliability in disaster detection.

## 4. Performance Metrics
The model is evaluated based on standard NLP metrics:
* **Precision:** Targeted at minimizing "False Alarms" (False Positives).
* **Recall:** Ensuring that genuine disaster events are identified correctly.
* **F1-Score:** Providing a harmonic mean between Precision and Recall for balanced evaluation.