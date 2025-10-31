# DA5401 Assignment 7: Multi-Class Model Selection using ROC and Precision-Recall Curves

**Student ID:** PH21B009  
**Course:** DA5401 - Data Analytics  
**Assignment:** A7 - Model Selection for Multi-Class Classification  
**Date:** October 31, 2025

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Dataset Information](#dataset-information)
- [Models Evaluated](#models-evaluated)
- [Project Structure](#project-structure)
- [Key Results](#key-results)
- [Methodology](#methodology)
- [Conclusions](#conclusions)

---

## 🎯 Project Overview

This project implements comprehensive model selection for multi-class land cover classification using the UCI Statlog (Landsat Satellite) dataset. Six different classifiers are trained and evaluated using:

- **ROC (Receiver Operating Characteristic) Curves** with One-vs-Rest strategy
- **Precision-Recall Curves (PRC)** for detailed performance analysis
- **Multiple evaluation metrics**: Accuracy, F1-score, ROC-AUC, and Average Precision

The primary objective is to identify the best classifier for satellite image land cover classification through threshold-independent performance evaluation.

### Key Features

- Implementation of 6 different classification algorithms  
- One-vs-Rest (OvR) multi-class ROC and PRC analysis  
- Macro-averaged performance metrics across all classes  
- Comprehensive model comparison and justification  
- Per-class performance analysis (Brownie Points)  

---

## 📊 Dataset Information

**Dataset Name:** Statlog (Landsat Satellite) Dataset  
**Source:** UCI Machine Learning Repository  
**Download:** [UCI ML Repository - Satimage](https://archive.ics.uci.edu/dataset/146/statlog+landsat+satellite)

### Dataset Characteristics

| Attribute | Value |
|-----------|-------|
| **Classes** | 6 land cover types |
| **Features** | 36 spectral values (multi-spectral scanner) |
| **Training Samples** | 4,435 |
| **Test Samples** | 2,000 |
| **Total Samples** | 6,435 |
| **Feature Type** | Continuous (spectral values) |

### Class Distribution

The dataset contains the following land cover types:
- **Class 1:** Red Soil
- **Class 2:** Cotton Crop
- **Class 3:** Grey Soil
- **Class 4:** Damp Grey Soil
- **Class 5:** Soil with Vegetation Stubble
- **Class 7:** Very Damp Grey Soil

---

##  Models Evaluated

| # | Model | Type | Key Hyperparameters |
|---|-------|------|---------------------|
| 1 | **SVC** | Non-linear Kernel-based | `C=10`, `kernel='rbf'`, `gamma='scale'`, `probability=True` |
| 2 | **KNN** | Instance-based | `n_neighbors=3`, `weights='uniform'`, `p=2` |
| 3 | **Decision Tree** | Tree-based | `max_depth=16`, `min_samples_split=10`, `criterion='gini'` |
| 4 | **Logistic Regression** | Linear | `C=1.0`, `solver='saga'`, `multi_class='ovr'`, `max_iter=1000` |
| 5 | **Naive Bayes** | Probabilistic | Gaussian (default parameters) |
| 6 | **Dummy Classifier** | Baseline | `strategy='prior'` (most frequent class) |

All hyperparameters were optimized for the Landsat Satellite dataset based on literature and empirical tuning.

---


### Step 3: Run the Notebook

Execute cells sequentially or run all cells:
- **Menu:** Cell → Run All
- **Keyboard:** Shift + Enter (cell by cell)

### Step 4: Review Results

The notebook is organized into clear sections:

- **Part A:** Data preparation, model training, baseline evaluation
- **Part B:** ROC curve analysis with macro-averaging
- **Part C:** Precision-Recall curve analysis
- **Part D:** Final model selection and justification
- **Brownie Points:** Per-class ROC and PRC analysis

---

## Key Results

### Model Performance Summary

| Model | Accuracy | Weighted F1 | ROC-AUC | PRC-AP | Overall Rank |
|-------|----------|-------------|---------|--------|--------------|
| **SVC** | **0.9035** | 0.9008 | **0.9878** | **0.9355** | **1st** |
| **KNN** | **0.9035** | **0.9032** | 0.9712 | 0.9010 | **2nd** |
| NaiveBayes | 0.7965 | 0.8036 | 0.9553 | 0.8105 | 4th |
| LogisticRegression | 0.8215 | 0.7938 | 0.9543 | 0.8119 | 4th |
| DecisionTree | 0.8520 | 0.8530 | 0.9234 | 0.7941 | 5th |
| DummyPrior | 0.2305 | 0.0864 | 0.5000 | 0.1667 | 6th |

### Selected Model

** Support Vector Classifier (SVC)** is selected as the best model.

**Justification:**
- Highest ROC-AUC (0.9878) and PRC-AP (0.9355) scores
- Most consistent ranking across all evaluation metrics
- Smallest performance drop from ROC to PRC (5.2%) indicates robust precision-recall balance
- RBF kernel effectively captures non-linear patterns in 36D spectral space
- Superior generalization with proper regularization (C=10)

---

## Methodology

### Part A: Data Preparation and Baseline Evaluation

1. **Data Loading:** Load training and test datasets
2. **Standardization:** Apply StandardScaler to normalize features
3. **Train-Test Split:** Stratified split to maintain class balance
4. **Model Training:** Train all 6 models with optimized hyperparameters
5. **Baseline Metrics:** Compute Accuracy and Weighted F1-score

### Part B: ROC Curve Analysis

1. **One-vs-Rest Strategy:** Binarize each class vs all others
2. **ROC Computation:** Calculate FPR and TPR at various thresholds
3. **Macro-Averaging:** Average ROC curves across all 6 classes
4. **AUC Calculation:** Compute area under macro-averaged ROC curve
5. **Visualization:** Plot all models on single ROC plot
6. **Interpretation:** Identify best (SVC) and worst (DummyPrior) models

### Part C: Precision-Recall Curve Analysis

1. **PRC Computation:** Calculate Precision and Recall at various thresholds
2. **Macro-Averaging:** Average PRC across all classes
3. **Average Precision:** Compute AP as summary metric
4. **Comparison:** Analyze ROC vs PRC performance drops
5. **Interpretation:** Understand precision degradation at higher recall

### Part D: Final Model Selection

1. **Comprehensive Comparison:** Synthesize all metrics
2. **Ranking Analysis:** Compare model rankings across metrics
3. **Trade-off Discussion:** Explain ROC-AUC vs PRC-AP differences
4. **Final Recommendation:** Select SVC with detailed justification

### Brownie Points: Per-Class Analysis

1. **Per-Class ROC:** Plot individual class ROC curves for top models
2. **Per-Class PRC:** Plot individual class PRC curves
3. **Class Difficulty:** Identify easiest and hardest classes to classify
4. **Performance Variation:** Analyze class-specific model behavior

---

## Key Insights

### 1. ROC vs PRC Differences

- **PRC is more stringent:** Reveals precision issues masked by ROC
- **Performance drops:** Simple models (NaiveBayes, LogisticRegression) show 15% drop from ROC to PRC
- **SVC stability:** Only 5.2% drop indicates robust performance

### 2. Model Behavior

- **SVC:** Best overall, excellent non-linear pattern recognition
- **KNN:** Strong performer, leverages local similarity effectively
- **Linear Models:** Limited by inability to capture non-linearities
- **DummyPrior:** Perfect baseline (AUC=0.5, AP=0.167) confirms dataset has meaningful signal

### 3. Multi-Class Challenges

- One-vs-Rest effectively extends binary metrics to 6-class problem
- Macro-averaging treats all classes equally (important for imbalanced scenarios)
- Threshold-independent evaluation critical for model selection

---

## Conclusions

1. **SVC is the optimal model** for Landsat satellite land cover classification
2. **Threshold-independent metrics** (ROC-AUC, PRC-AP) provide deeper insights than point metrics (Accuracy, F1)
3. **PRC analysis** is essential for understanding precision-recall trade-offs
4. **Non-linear models** significantly outperform linear models for this high-dimensional spectral data
5. **All legitimate classifiers substantially outperform baseline**, validating feature quality

---