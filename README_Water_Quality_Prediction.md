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

## Suggested Repository Structure

``` text
water-quality-prediction/
├── Water_Quality_Prediction_Google_Colab.ipynb
├── water_potability.csv
├── model_comparison_results.csv
├── saved_models/
│   ├── logistic_regression.joblib
│   ├── decision_tree.joblib
│   ├── random_forest.joblib
│   └── feature_columns.joblib
├── visualizations/
│   ├── class_distribution.png
│   ├── missing_values.png
│   ├── correlation_heatmap.png
│   ├── model_comparison.png
│   ├── random_forest_confusion_matrix.png
│   └── feature_importance.png
└── README.md
```

The notebook is the reproducible source of truth. Saved model files can
be recreated by running it.

## How to Run in Google Colab

1.  Open [Google Colab](https://colab.research.google.com/).
2.  Select **File → Upload notebook**.
3.  Upload `Water_Quality_Prediction_Google_Colab.ipynb`.
4.  Run the notebook cells from top to bottom.
5.  When prompted, upload `water_potability.csv`.
6.  Review the charts, evaluation metrics, confusion matrices, and
    sample prediction.
7.  Run the final notebook cells to save model pipelines and
    `model_comparison_results.csv`.

## Run Locally (Optional)

Install the required packages:

``` bash
pip install pandas numpy matplotlib scikit-learn joblib jupyter
```

Start Jupyter:

``` bash
jupyter notebook
```

Open the notebook and run its cells. The supplied notebook uses a Google
Colab upload prompt; for local execution, replace that upload cell with
`pd.read_csv("water_potability.csv")`.

## Sample Prediction

The notebook includes an illustrative water-quality reading and sends it
through a trained pipeline. Replace the example values with valid
measured values when experimenting. The output predicts the dataset
label; it is not a laboratory determination of water safety.

## Limitations

-   The dataset includes only the measurements and labels in the
    supplied CSV.
-   It may not represent all locations, seasons, water sources,
    contaminants, or current regulations.
-   Imputation estimates missing measurements rather than recovering the
    true values.
-   The target classes are imbalanced.
-   Results are based on one train-test split and require further
    validation before practical use.
-   Feature importance describes how the fitted model uses features; it
    does not establish causation.
-   The model cannot certify drinking-water safety or replace accredited
    laboratory testing.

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

## Author

-   **Name:** \[Your Name\]
-   **College:** \[Your College Name\]
-   **Program:** VOIS AICTE Batch 2 (2026--2027)
-   **AICTE STU ID:** \[Your AICTE STU ID\]

## License

Choose a license only if you have the rights to distribute all files in
the repository. Check the dataset's original terms before redistributing
the CSV.

------------------------------------------------------------------------

**Disclaimer:** This project is developed for academic learning and
demonstration. Do not use its predictions as the sole basis for
drinking-water decisions.
