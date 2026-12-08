# Water Quality Prediction and Analysis using Machine Learning

A beginner-friendly machine learning project that explores water-quality
measurements and predicts the `Potability` label using classification
algorithms.

> **Safety notice:** This project is for educational purposes. Its
> predictions are not proof that water is safe to drink and must not
> replace accredited laboratory testing or applicable drinking-water
> standards.

## Project Overview

The project uses machine learning to classify water samples based on
nine measurements. In the supplied dataset, `Potability = 0` means
non-potable and `Potability = 1` means potable.

## Dataset

File: `water_potability.csv`

The dataset contains **3,276 rows** and **10 columns**: nine input
features and one target.

  Feature             Description
  ------------------- -----------------------------
  `ph`                pH measurement
  `Hardness`          Water hardness
  `Solids`            Total dissolved solids
  `Chloramines`       Chloramines measurement
  `Sulfate`           Sulfate measurement
  `Conductivity`      Electrical conductivity
  `Organic_carbon`    Organic carbon measurement
  `Trihalomethanes`   Trihalomethanes measurement
  `Turbidity`         Turbidity measurement
  `Potability`        Target label (0 or 1)

### Dataset inspection

-   Total records: **3,276**
-   Total columns: **10**
-   Duplicate rows: **0**
-   Missing values: `ph` = 491, `Sulfate` = 781, `Trihalomethanes` = 162
-   Target distribution: non-potable (0) = 1,998; potable (1) = 1,278

The target classes are imbalanced, so precision, recall, and F1-score
are considered alongside accuracy.

## Machine Learning Algorithms

The project compares: 1. Logistic Regression 2. Decision Tree 3. Random
Forest

An 80:20 stratified train-test split is used with `random_state=42`.

### Preprocessing

-   Missing numerical values are filled using median imputation.
-   Standard scaling is applied to Logistic Regression.
-   Decision Tree and Random Forest are not scaled.
-   Preprocessing is kept inside Scikit-learn pipelines and fitted on
    training data only to help prevent data leakage.
-   `class_weight="balanced"` is used to account for uneven class
    counts.

## Model Results

Results from the supplied dataset and baseline model configurations:

  Model                     Accuracy    Precision   Recall     F1-score
  --------------------- ------------ ------------ -------- ------------
  Logistic Regression         52.44%       41.46%   53.12%   **46.58%**
  Decision Tree               64.79%       60.33%   28.52%       38.73%
  Random Forest           **66.31%**   **62.59%**   33.98%       44.05%

### Interpretation

-   Random Forest achieved the highest accuracy (66.31%).
-   Logistic Regression achieved the highest F1-score (46.58%) and
    recall (53.12%) in this experiment.
-   Accuracy alone does not determine the most suitable model,
    especially with imbalanced classes.
-   These results come from one hold-out split. Different data, library
    versions, or settings may produce different results.

## Project Workflow

1.  Load the CSV dataset.
2.  Inspect shape, columns, data types, missing values, duplicates, and
    target distribution.
3.  Visualize class balance, feature distributions, missing values, and
    correlations.
4.  Split features and target into training and testing sets.
5.  Build preprocessing and classification pipelines.
6.  Train the three classification models.
7.  Compare accuracy, precision, recall, and F1-score.
8.  Review confusion matrices and classification reports.
9.  Inspect Random Forest feature importance.
10. Run a sample prediction.
11. Save trained pipelines and evaluation results.

## Technology Stack

-   **Language:** Python
-   **Environment:** Google Colab / Jupyter Notebook
-   **Data handling:** Pandas, NumPy
-   **Visualization:** Matplotlib
-   **Machine learning:** Scikit-learn
-   **Model saving:** Joblib

## Future Scope

-   Collect more diverse, geographically representative water samples.
-   Include additional chemical, physical, and microbiological
    measurements.
-   Validate predictions against accredited laboratory results and
    applicable standards.
-   Use cross-validation and systematic hyperparameter tuning.
-   Study class imbalance and probability-threshold selection.
-   Develop a simple web dashboard for entering measurements and viewing
    model outputs.
-   Monitor performance and retrain only with quality-controlled data.
