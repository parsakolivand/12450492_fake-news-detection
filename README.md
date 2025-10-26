# Fake News Detection using BERT
**Assignment 1 – Applied Deep Learning (TU Wien)**  
**Student:** <Your Name>  
**Matrikelnummer:** 12450492  
**Date:** October 2025  

---

## 1. References
1. Devlin, J. et al. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.*  
   https://arxiv.org/abs/1810.04805  
2. Kaliyar, R. K., Goswami, A., & Narang, P. (2021). *FakeBERT: Fake news detection in social media with a BERT-based deep learning approach.*  
   https://arxiv.org/abs/2010.03479  

---

## 2. Project Topic
**Fake News Detection using Transformer Models (BERT).**

---

## 3. Project Type
**Bring your own method** – Using an existing dataset (Kaggle Fake News dataset) and fine-tuning a pre-trained model (BERT).

---

## 4. Project Summary

### a. Description and Approach
The goal of this project is to detect fake news using the BERT transformer model.  
A pre-trained DistilBERT model will be fine-tuned on the Kaggle Fake News dataset to classify whether a given news article is fake or real.  
We will preprocess text data (tokenisation, cleaning), train the model using Hugging Face Transformers, evaluate accuracy, and visualise performance.

### b. Dataset
**Dataset:** [Kaggle Fake News Detection](https://www.kaggle.com/c/fake-news)  
- Fields: `id`, `title`, `author`, `text`, `label`  
- Size: ~20,000 articles labeled as “real” or “fake.”  
- Split: 80% training / 20% testing  

### c. Work Breakdown Structure and Time Estimates

| Task | Description | Time (hours) |
|------|--------------|--------------|
| Dataset collection & preprocessing | Download and clean data, tokenise text | 2 |
| Model setup | Load and prepare pre-trained BERT model | 4 |
| Training | Fine-tune on dataset | 3 |
| Evaluation | Accuracy, precision, recall, confusion matrix | 2 |
| Application | Simple script or notebook to classify new text | 2 |
| Report writing | README or PDF creation | 3 |
| Presentation preparation | Create short presentation | 2 |
| **Total** |  | **18 hours** |

---

## 5. Expected Outcome
A fine-tuned BERT model that can classify fake vs. real news with high accuracy.  
A short analysis of performance metrics and possible improvements will be included.

---

## 6. Repository
This repository contains:
- `README.md` (this file)  
- `notebooks/` – Python notebooks for data prep and training  
- `models/` – Saved fine-tuned model  
- `results/` – Evaluation results (accuracy, plots)  

---

## 7. Contact
**Student:** <Your Name>  
**Matrikelnummer:** 12450492  
**Email:** parsakolivand@yahoo.com or e12450492@student.tuwien.ac.at