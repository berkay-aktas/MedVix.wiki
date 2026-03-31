# Sprint 3 - Clinical Tooltip Review

**Sprint**: Sprint 3 (Weeks 5-6)
**Reviewed by**: Arzu Tugce KOCA (QA Lead)
**Date**: 31 March 2026

This page documents the clinical plain-language descriptions for each model's hyperparameters in Step 4 (Model & Parameters). Each parameter includes a tooltip description written for healthcare professionals with no ML background.

---

## 1. K-Nearest Neighbours (Beginner)

**Model Description**: "Classifies samples by majority vote of their k closest neighbours in feature space."

| Parameter | Clinical Description |
|-----------|---------------------|
| Number of Neighbours (k) | Number of nearest neighbours to consider for voting. |
| Distance Metric | The distance function used to find neighbours. |
| Weight Function | Whether closer neighbours have more influence (distance) or all neighbours count equally (uniform). |

![KNN Parameters](knn.png)

---

## 2. Support Vector Machine (Intermediate)

**Model Description**: "Finds the optimal hyperplane that maximally separates classes in high-dimensional space."

| Parameter | Clinical Description |
|-----------|---------------------|
| Kernel Function | The kernel trick used to project data into higher dimensions. |
| Regularisation (C) | Penalty parameter -- higher values reduce misclassification but risk overfitting. |
| Gamma | Kernel coefficient -- 'scale' uses 1/(n_features*var), 'auto' uses 1/n_features. |

![SVM Parameters](svm.png)

---

## 3. Decision Tree (Beginner)

**Model Description**: "Builds a tree of if/else rules by recursively splitting on the most informative features."

| Parameter | Clinical Description |
|-----------|---------------------|
| Maximum Tree Depth | Maximum depth of the tree -- limits complexity. |
| Split Criterion | Function to measure the quality of a split. |
| Min Samples to Split | Minimum number of samples required to split an internal node. |

![Decision Tree Parameters](decision-tree.png)

---

## 4. Random Forest (Intermediate)

**Model Description**: "Ensemble of decision trees trained on random subsets of data, reducing overfitting through averaging."

| Parameter | Clinical Description |
|-----------|---------------------|
| Number of Trees | How many decision trees to grow in the forest. |
| Maximum Tree Depth | Maximum depth of each tree. |
| Split Criterion | Function to measure the quality of a split. |

![Random Forest Parameters](random-forest.png)

---

## 5. Logistic Regression (Beginner)

**Model Description**: "Linear model that estimates class probabilities using a logistic (sigmoid) function."

| Parameter | Clinical Description |
|-----------|---------------------|
| Inverse Regularisation (C) | Inverse regularisation strength -- smaller values mean stronger regularisation. |
| Solver Algorithm | Optimisation algorithm used internally. |

![Logistic Regression Parameters](logistic-regression.png)

---

## 6. Gaussian Naive Bayes (Beginner)

**Model Description**: "Probabilistic classifier assuming feature independence -- uses minimal tuning, adjust smoothing if needed."

| Parameter | Clinical Description |
|-----------|---------------------|
| Variance Smoothing | Additive portion of the largest variance for numerical stability (log scale recommended). |

![Naive Bayes Parameters](naive-bayes.png)

---

## 7. XGBoost (Advanced, Bonus)

**Model Description**: "Gradient-boosted decision trees optimised for speed and performance -- a top choice in competitions and production."

| Parameter | Clinical Description |
|-----------|---------------------|
| Number of Boosting Rounds | Number of gradient-boosting iterations. |
| Maximum Tree Depth | Maximum depth of each boosted tree. |
| Learning Rate | Step-size shrinkage -- smaller values need more rounds but generalise better. |

![XGBoost Parameters](xgboost.png)

---

## 8. LightGBM (Advanced, Bonus)

**Model Description**: "Fast gradient-boosting framework using histogram-based learning -- efficient on large datasets."

| Parameter | Clinical Description |
|-----------|---------------------|
| Number of Boosting Rounds | Number of gradient-boosting iterations. |
| Maximum Tree Depth | Maximum depth of each boosted tree. |
| Learning Rate | Step-size shrinkage -- smaller values need more rounds but generalise better. |

![LightGBM Parameters](lightgbm.png)

---

## Clinical Accuracy Review

All parameter descriptions use plain clinical language appropriate for healthcare professionals:
- No unexplained mathematical notation
- Trade-offs explained in practical terms (e.g., "risk overfitting", "generalise better")
- Default values chosen for common clinical dataset sizes (100-1000 patients)
- Difficulty badges (Beginner/Intermediate/Advanced) help users choose appropriate models

**Reviewed and approved by**: Arzu Tugce KOCA, QA Lead -- 31 March 2026
