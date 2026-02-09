# Cancer Classification with Machine Learning

Decision tree classifier for distinguishing Acute Lymphocytic Leukemia (ALL) from Acute Myeloid Leukemia (AML) using gene expression data. Achieved 98.2% training accuracy and 93.3% test accuracy.

## Overview

Built a supervised classification model to predict leukemia subtypes from gene expression profiles using the landmark Golub et al. (1999) dataset. Implemented stratified train/test splitting and k-fold cross-validation to optimize decision tree complexity and evaluate generalization performance.

**Key Result:** 93.3% test accuracy with optimized decision tree (max_depth=2)

## Methods

**Data:** Gene expression measurements from 72 patients (47 ALL, 25 AML) across 15 curated genes  
**Task:** Binary classification of cancer subtype  
**Algorithm:** Decision tree classifier with hyperparameter optimization  
**Validation:** 5-fold cross-validation for model selection, 80/20 stratified train/test split  
**Implementation:** Python with scikit-learn

## Approach

### 1. Data Preprocessing
- Loaded gene expression data (15 genes × 72 patients)
- Verified class distribution: 65% ALL, 35% AML
- Implemented stratified splitting to preserve class balance

### 2. Manual Train/Test Split
- Built custom stratification algorithm from scratch
- Split data 60/40 while maintaining class proportions
- Demonstrated understanding of stratified sampling principles

### 3. Scikit-Learn Implementation
- Used `train_test_split` with `stratify` parameter for 80/20 split
- Validated consistent class distribution across splits

### 4. Model Selection via Cross-Validation
Tested decision tree `max_depth` values: 2, 4, 6, 8, 10, None

| Max Depth | CV Score |
|-----------|----------|
| 2         | 0.858    |
| 4         | 0.858    |
| 6         | 0.858    |
| 8         | 0.858    |
| 10        | 0.858    |
| None      | 0.858    |

Selected `max_depth=2` (simplest model with equivalent performance)

### 5. Model Evaluation

**Training Set (n=57):**
```
Confusion Matrix:
         Predicted
         ALL  AML
Actual
ALL      37    0
AML       1   19

Accuracy: 98.2%
```

**Test Set (n=15):**
```
Confusion Matrix:
         Predicted
         ALL  AML
Actual
ALL      10    0
AML       1    4

Accuracy: 93.3%
```

## Results

**Performance Metrics:**
- Training accuracy: 98.2%
- Test accuracy: 93.3%
- Low overfitting (training - test gap: 4.9%)
- Strong generalization despite small dataset

**Model Characteristics:**
- Shallow tree (depth=2) prevents overfitting
- All CV scores identical across depth values suggests limited feature complexity
- Single misclassification on test set (1 AML misclassified as ALL)
- Perfect ALL classification (0 false negatives)

## Code

```
notebooks/
└── cancer_classification_analysis.ipynb

data/
└── cancer_classification.csv
```

**Usage:**
```python
# Load and split data
X = cancer_data.drop('cancer', axis=1)
y = cancer_data['cancer']
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

# Train decision tree
classifier = DecisionTreeClassifier(max_depth=2, random_state=42)
classifier.fit(X_train, y_train)

# Evaluate
test_accuracy = accuracy_score(y_test, classifier.predict(X_test))
```

**Requirements:** Python 3.7+, pandas, scikit-learn, numpy

## Key Findings

1. **Simple models sufficient:** Shallow decision tree (depth=2) achieves near-optimal performance, suggesting limited gene expression patterns distinguish ALL from AML in this curated dataset

2. **Robust generalization:** Small training-test gap (4.9%) indicates model learned true biological signal rather than noise

3. **Class imbalance handled:** Stratified splitting maintained 65/35 ALL/AML ratio across train and test sets

4. **Cross-validation insights:** Identical CV scores across all depth values suggests either (a) gene expression features have low dimensionality for this task, or (b) limited training data restricts model complexity

## Skills

Machine Learning · Classification · Bioinformatics · Cross-Validation · Python · Scikit-Learn · Gene Expression Analysis

## Context

Part of GENOME 373 (Genomic Informatics) at University of Washington, Spring 2024.

## Data

Gene expression dataset derived from Golub et al. (1999) "Molecular Classification of Cancer: Class Discovery and Class Prediction by Gene Expression Monitoring." Original study measured thousands of genes; this analysis uses 15 pre-selected informative genes for educational purposes.

**Dataset:** 72 patients, 15 genes, binary outcome (ALL vs AML)
