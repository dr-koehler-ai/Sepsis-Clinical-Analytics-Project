# Early Sepsis Prediction from Hourly ICU Data – V2

A machine learning project exploring early sepsis prediction using longitudinal ICU data.

## Project Overview

This project builds on the patient-level analysis in V1 and examines sepsis classification using hourly clinical observations.

It compares interpretable baseline models with a Random Forest and addresses several challenges common in clinical machine learning: repeated observations per patient, irregular measurement availability, substantial class imbalance, temporal feature engineering, and patient-level data leakage. The analysis also explores how classification thresholds affect sensitivity, precision, and the number of false-positive alerts.

This is an educational portfolio project, not a clinically validated decision-support system and must not be used for diagnosis, treatment decisions, or patient care.

## Project Objective

**Can current clinical measurements, measurement availability, and recent clinical trajectories be used to predict the provided hourly `SepsisLabel` in ICU patients?**

Unlike the patient-level aggregation approach in V1, this project retains the original hourly observations. The model can therefore generate updated predictions throughout a patient's ICU stay.

## Dataset

The project uses the *Prediction of Sepsis* dataset available through Kaggle, based on the PhysioNet/Computing in Cardiology Challenge 2019.

The dataset contains:

- 40,336 ICU patients
- 1,552,210 hourly observations
- Vital signs, laboratory measurements, and demographic variables
- A binary hourly target variable: `SepsisLabel`

Each row represents one patient-hour. The provided target already incorporates an early-prediction window, so no additional label shift was applied.

## Notebook

The complete analysis is available in [Sepsis_Prediction_V2-4.ipynb](./Sepsis_Prediction_V2-4.ipynb).

## Project Workflow

1. Check data integrity and validate the temporal structure of the target labels.
2. Split the dataset into development and test cohorts at patient level.
3. Examine missingness across hourly observations.
4. Handle missing values while preserving temporal information.
5. Create measurement availability indicators.
6. Generate temporal features using six-hour observation windows.
7. Perform patient-grouped cross-validation.
8. Compare model performance.
9. Select a classification threshold using development data only.
10. Evaluate the final model on the held-out test cohort.
11. Examine Random Forest feature importance.

## Development and Test Design

The dataset was split at patient level. Stratification was based on whether a patient had at least one positive `SepsisLabel` during the observed ICU stay.

| Cohort | Patients | Patient-hours |
|---|---:|---:|
| Development | 32,268 | 1,240,596 |
| Test | 8,068 | 311,614 |

All observations from an individual patient remained in the same cohort. No patient IDs appeared in both the development and test datasets.

This prevents observations from the same patient from contributing to both model development and final evaluation.

## Missing-Value Strategy

Clinical measurements were not available during every patient-hour. Laboratory measurements were particularly sparse because clinicians obtained them at irregular intervals.

Missing values were handled in five steps:

1. Sort observations by `Patient_ID` and `ICULOS`.
2. Create binary `*_measured_now` indicators before filling missing values.
3. Carry the last available measurement forward within the same patient for a maximum of six hours.
4. Leave values missing when no recent measurement is available.
5. Apply median imputation to the remaining missing values within each model pipeline.

The measurement indicators preserve information about whether a variable was recorded during the current patient-hour.

Median imputation took place inside the model pipelines, ensuring that imputation values were calculated from the corresponding training data only.

## Temporal Feature Engineering

The analysis uses six-hour observation windows to capture recent changes in frequently measured vital signs:

- Heart rate
- Mean arterial pressure
- Respiratory rate
- Temperature
- Oxygen saturation

For each variable, the following temporal features were calculated:

| Feature | Description |
|---|---|
| Rolling mean | Average value within the observation window |
| Rolling minimum | Lowest recorded value |
| Rolling maximum | Highest recorded value |
| Rolling standard deviation | Variation within the observation window |
| Six-hour change | Difference compared with six hours earlier |

These features capture recent physiological trends rather than relying solely on individual measurements.

All calculations used current and previous observations. No future measurements were included.

The final feature matrix contained 96 predictors.

## Leakage Prevention

Several methodological decisions aimed to prevent information from entering the model that would not be available at the intended prediction time.

The development and test cohorts were separated at patient level, and cross-validation grouped observations by `Patient_ID`. Patient identifiers were excluded from the predictors.

Forward filling was restricted to observations from the same patient. Rolling features used only current and previous measurements, and measurement availability indicators were created before forward filling.

Median imputation took place inside the model pipelines. Classification threshold selection relied exclusively on development predictions.

No test-set probabilities were used for model fitting.

## Cross-Validation

Model evaluation used five-fold `StratifiedGroupKFold` cross-validation.

Grouping by patient ensured that all hourly observations from an individual patient remained within the same fold. This avoided patient-level overlap between training and validation data during cross-validation.

Out-of-fold probabilities were generated using `cross_val_predict`.

These probabilities formed the basis for model comparison and subsequent classification threshold selection.

## Models

The project compared the following model configurations:

- Dummy Classifier
- Balanced Logistic Regression
- Unweighted Logistic Regression
- Logistic Regression with measurement indicators
- Logistic Regression with temporal features
- Shallow Decision Tree
- Random Forest

Logistic regression served as an interpretable baseline. The different configurations examined whether measurement availability and temporal features improved model discrimination.

The Random Forest was selected as the final model because it achieved the strongest discrimination among the evaluated configurations.

## Development Results

| Model | ROC-AUC | Average Precision |
|---|---:|---:|
| Dummy Classifier | 0.492 | 0.018 |
| Balanced LR – values | 0.736 | 0.070 |
| Unweighted LR – values | 0.730 | 0.071 |
| Unweighted LR – values + indicators | 0.755 | 0.077 |
| Unweighted LR – complete temporal features | 0.762 | 0.080 |
| Shallow Decision Tree | 0.740 | 0.083 |
| Random Forest | **0.802** | **0.099** |

Adding measurement availability indicators improved the performance of unweighted logistic regression. Including temporal features produced a further improvement.

The Random Forest achieved the highest ROC-AUC and average precision among the evaluated models.

Positive patient-hours accounted for only approximately 1.8% of the dataset. Given this substantial class imbalance, average precision remained considerably lower than ROC-AUC.

## Threshold Selection

The default classification threshold of 0.5 was not assumed to be appropriate for a potential clinical early-warning application.

Missing a potential sepsis event may have serious clinical consequences. Sensitivity was therefore prioritized during threshold selection.

Using out-of-fold Random Forest probabilities from the development cohort, the analysis selected the highest classification threshold that achieved at least 80% hourly sensitivity.

The selected threshold was then applied to the held-out test cohort without further adjustment.

Model evaluation considered both hourly classification performance and patient-level alert behavior:

- Sensitivity and specificity
- Precision
- Confusion matrix
- Patient-level timely sensitivity
- Lead time
- Percentage of non-sepsis patients receiving an alert

These measures address different aspects of performance, including the ability to identify positive patient-hours, the timing of alerts, and the potential burden of false-positive predictions.

## Held-Out Test Performance

The Random Forest achieved the following threshold-independent results on the held-out test cohort:

| Metric | Test result |
|---|---:|
| ROC-AUC | 0.809 |
| Average Precision | 0.103 |

These results were similar to those obtained during grouped cross-validation, suggesting relatively stable discrimination within the available dataset.

However, the selected high-sensitivity threshold resulted in low precision and a substantial false-alert burden.

Although the model showed an ability to distinguish between positive and negative patient-hours, its current performance is insufficient for clinical deployment.

## Model Interpretation

The Random Forest assigned the highest impurity-based feature importance to `ICULOS`, representing the elapsed time in the ICU.

Other influential features included:

- Temperature
- Heart rate
- Respiratory rate
- FiO2
- BUN
- Creatinine
- PaCO2
- Temporal vital-sign features

The prominence of `ICULOS` suggests that the model may rely substantially on the time a patient has already spent in the ICU.

Although this information is available at prediction time and does not constitute direct temporal leakage, its importance raises questions about model generalizability. Differences in ICU populations and length-of-stay patterns could affect performance in other clinical settings.

Impurity-based feature importance describes how the fitted model uses its predictors. It does not establish causal relationships or indicate the direction of individual associations.

Correlated predictors may share importance, and influential features may reflect clinical measurement practices and workflows as well as underlying patient physiology.

## Limitations

### Dataset and External Validation

The project relies on retrospective ICU data. No external hospital dataset was used for validation.

The reported performance therefore describes discrimination within the available dataset and does not establish generalizability to other hospitals or patient populations.

### Class Imbalance and False-Positive Alerts

Positive patient-hours represent only a small proportion of the dataset.

The high-sensitivity classification threshold resulted in low precision and a substantial number of false-positive alerts. This limits the potential usefulness of the model in a clinical environment, where additional alerts may increase staff workload.

### Dependence on Clinical Workflow

The importance of `ICULOS` suggests that the model may depend on time-related patterns within the observed ICU stays.

Measurement availability indicators may also reflect local diagnostic practices and clinical workflows rather than patient physiology alone.

These patterns may differ between hospitals and healthcare systems.

### Prediction Timing and Lead Time

Some patients already had a positive `SepsisLabel` at their first available observation.

These patients remained in the analysis. However, no earlier negative observation was available, which limits the interpretation of prospective lead time for this group.

### Clinical Applicability

The project did not include prospective evaluation of clinical outcomes or the effects of alerts on clinical workflows.

The model has not been clinically validated, and the current results do not support its use in patient care.

## Conclusion

Current clinical measurements, measurement availability, and recent physiological trends contain information associated with the provided hourly early-sepsis label.

Adding measurement indicators and temporal features improved logistic regression performance. The Random Forest achieved the strongest discrimination, with a ROC-AUC of 0.809 and an average precision of 0.103 on the held-out test cohort.

Performance was similar across grouped cross-validation and held-out testing. However, the low precision and substantial false-alert burden at the selected high-sensitivity threshold remain major limitations.

The results illustrate why statistical discrimination alone is insufficient to establish the clinical usefulness of an early-warning system.

The project provides a reproducible exploratory early-warning prototype rather than a clinically validated prediction system.

## Repository Structure

```text
.
├── README.md
└── Sepsis_Prediction_V2-4.ipynb
```

## Installation

Install the required Python packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kagglehub jupyter
```

## Running the Project

Clone the repository and open the Jupyter notebook:

```bash
git clone <repository-url>
cd <repository-name>
jupyter notebook Sepsis_Prediction_V2-4.ipynb
```

Restart the notebook kernel and run all cells in order.

The notebook downloads the dataset using KaggleHub:

```python
kagglehub.dataset_download(
    "salikhussaini49/prediction-of-sepsis"
)
```

## Technologies

- Python
- pandas
- NumPy
- Matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook
- KaggleHub

## Potential Next Steps

Further development should focus on model generalizability, probability calibration, and the practical implications of alert generation.

External validation on an independent hospital dataset would help assess whether the observed performance extends beyond the current cohort. Subgroup analysis could identify differences in performance across patient populations.

Additional work could compare the model with established clinical scores and investigate alternative alert rules.

Prospective clinical workflow assessment would be necessary to determine how model-generated alerts affect clinical decision-making and staff workload.
