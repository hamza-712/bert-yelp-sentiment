# BERT Sentiment Classification — Yelp Polarity

**File:** `Assignment_LLM.ipynb`

## Overview
Binary sentiment classification on the Yelp Polarity dataset using a small BERT model from TensorFlow Hub.

## Key Details
- **Model:** `small_bert/bert_en_uncased_L-4_H-512_A-8` (TensorFlow Hub)
- **Dataset:** Yelp Polarity (binary: positive / negative)
- **Task:** Sentiment classification
- **Best Accuracy:** 94.32% on test set (after 2 epochs)

## Approach
1. Load Yelp Polarity dataset via TensorFlow Datasets
2. Attach classification head to pre-trained BERT encoder
3. Fine-tune end-to-end with Adam optimizer
4. Custom `EarlyStopping` callback triggers at 92% validation accuracy

## Results
| Metric | Value |
|--------|-------|
| Test Accuracy | **94.32%** |
| Epochs Trained | 2 |
