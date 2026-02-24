# Preprocessing Pipeline

This section explains the automated text cleaning and normalization procedures applied to the raw disaster tweet dataset before vectorization and modeling.

## 1. Text Normalization
To ensure consistency across the corpus, the following normalization techniques are implemented:
* **Lowercasing:** All characters are converted to lowercase to treat words like "Disaster" and "disaster" as identical features.
* **Whitespace Trimming:** Extra spaces and newline characters are removed to standardize the string format.

## 2. Noise Reduction (Regex-Based Cleaning)
Social media data contains significant noise that can degrade model performance. The pipeline uses regular expressions (Regex) to remove:
* **URL Removal:** Hyperlinks (http/https/www) are stripped as they do not contribute to the semantic meaning of a disaster event.
* **HTML Entity Decoding:** Special HTML characters and tags are removed to clean the raw web-scraped text.
* **Punctuation & Special Characters:** Non-alphanumeric symbols and punctuation marks are filtered out to focus on core keywords.
* **Numeric Filtering:** Numbers are removed unless they are part of a specific relevant token, reducing feature sparsity.

## 3. Linguistic Refinement
Beyond basic cleaning, the pipeline refines the text for NLP analysis:
* **Stopword Removal:** Commonly used words (e.g., "the", "is", "at") are excluded using the NLTK library to emphasize high-impact disaster keywords.
* **Tokenization:** Cleaned strings are broken down into individual tokens (words) to be ingested by the TF-IDF vectorizer.

## 4. Rationale for This Approach
This preprocessing stage is critical for achieving **High-Precision**. By removing social media "noise" (like URLs and handles), the model focuses on the actual vocabulary used during emergency situations, leading to more reliable classification results.