# Sepsis Clinical Analytics Project – V1

A patient-level analysis of ICU time-series data investigating clinical characteristics associated with sepsis and their ability to distinguish between patients with and without sepsis.

## Project Overview

This project analyzes intensive care unit (ICU) data from the PhysioNet/Computing in Cardiology Challenge 2019.

The analysis transforms longitudinal ICU measurements into clinically meaningful patient-level features. It combines exploratory data analysis, missing-data assessment, feature engineering, statistical hypothesis testing, and effect-size analysis.

A multivariable logistic regression model examines how well selected clinical features distinguish between patients with and without sepsis, accounting for substantial class imbalance.

The project is an exploratory clinical analytics study rather than a validated early-warning or clinical prediction system.

## Clinical Question

**Which routinely collected clinical variables differ between ICU patients who develop sepsis and those who do not, and how well do these features discriminate between the two groups?**

### Primary Question

Which physiological and laboratory characteristics are associated with sepsis status in ICU patients?

### Secondary Exploratory Question

How well can a small set of clinically relevant patient-level features distinguish between patients with and without sepsis?

## Objectives

The primary objective is to investigate differences in clinical characteristics between ICU patients with and without sepsis.

The analysis examines missing data at both measurement and patient level, including differences in measurement availability between outcome groups. Longitudinal ICU measurements are aggregated into clinically meaningful patient-level features.

Statistical hypothesis tests and effect sizes quantify differences between the two groups. An interpretable logistic regression model then examines their combined discriminatory ability, accounting for class imbalance and using ROC and precision-recall analysis.

## Dataset

The project uses ICU time-series data from the PhysioNet/Computing in Cardiology Challenge 2019.

Each row in the original dataset represents an hourly observation during a patient's ICU stay.

The selected variables include:

| Category | Variables |
|---|---|
| Vital signs | Heart rate (HR), mean arterial pressure (MAP), respiratory rate (Resp), oxygen saturation (O2Sat) |
| Laboratory measurements | Lactate, white blood cell count (WBC), creatinine, platelets |
| Demographics | Age, gender |
| Outcome | SepsisLabel |

The complete dataset is publicly available through Kaggle. Where applicable, the repository contains only reduced or sample data to keep its size manageable.

---

## Methodology

### 1. Data Acquisition

The ICU dataset was downloaded using `kagglehub`. Individual patient CSV files were combined into a single longitudinal dataset, with patient identifiers generated to enable subsequent patient-level aggregation.

### 2. Data Quality and Missingness Assessment

Missingness was assessed at two levels: individual measurements and patient-level features.

**Measurement-level missingness**

The original longitudinal dataset was examined to determine how frequently clinical measurements were available across individual ICU time points.

**Patient-level missingness**

After aggregation, missingness was reassessed to determine whether at least one measurement was available for each patient.

Most variables included in the primary model showed relatively low patient-level missingness. Lactate was a notable exception. Approximately 69% of patients had no recorded lactate measurement, and its availability differed substantially between patients with and without sepsis.

This pattern suggested that missingness could contain clinically relevant information rather than occur purely at random.

Lactate was therefore excluded from the primary multivariable model and investigated separately in a secondary analysis.

### 3. Data Validation

Descriptive statistics, distributional quantiles, and extreme values were examined to assess the plausibility of clinical measurements.

Several variables contained extreme observations. However, these values remained clinically plausible in a critically ill population.

Observations were therefore not excluded solely because they were statistically extreme.

### 4. Patient-Level Feature Engineering

Longitudinal ICU measurements were aggregated into patient-level features. Aggregation methods were selected according to their clinical relevance.

Examples include:

| Feature | Description |
|---|---|
| `HR_mean` | Mean heart rate |
| `MAP_min` | Minimum mean arterial pressure |
| `Resp_mean` | Mean respiratory rate |
| `Lactate_max` | Maximum lactate |
| `Creatinine_max` | Maximum creatinine |
| `Platelets_min` | Minimum platelet count |
| `Age_first` | Patient age |

The patient-level target variable is `SepsisPatient`:

- `1`: Sepsis occurred during the observed ICU stay.
- `0`: No sepsis label occurred during the observed ICU stay.

---

## Exploratory Data Analysis

### Cohort Analysis

The aggregated dataset contains approximately 40,000 ICU patients.

Sepsis occurred in approximately 7.3% of patients, resulting in substantial class imbalance.

### Univariate Analysis

Clinical variable distributions were examined for skewness, extreme observations, distribution shape, and differences in measurement characteristics.

Several laboratory variables, particularly lactate and creatinine, showed strongly right-skewed distributions.

### Clinical Characteristics by Sepsis Status

Patients with sepsis tended to have higher mean heart rates, lower minimum mean arterial pressures, higher maximum lactate and creatinine levels, and lower minimum platelet counts.

Age distributions showed substantial overlap between the two groups.

The lactate findings require particular caution because measurements were considerably more frequently available among patients with sepsis.

---

## Statistical Analysis

Group differences were assessed using Welch's two-sample t-test and, for selected skewed variables, the Mann–Whitney U test. Cohen's d was used to estimate standardized effect sizes.

The significance level was set at α = 0.05.

### Welch's Two-Sample t-test

| Feature | Statistic | p-value | Cohen's d | Interpretation |
|---|---:|---:|---:|---|
| HR_mean | 18.58 | <0.001 | +0.39 | Higher in sepsis |
| MAP_min | -16.15 | <0.001 | -0.31 | Lower in sepsis |
| Lactate_max | 4.88 | <0.001 | +0.13 | Higher in sepsis |
| Creatinine_max | 9.73 | <0.001 | +0.20 | Higher in sepsis |
| Platelets_min | -6.45 | <0.001 | -0.14 | Lower in sepsis |
| Age_first | 1.42 | 0.157 | +0.03 | No meaningful difference |

Several variables showed highly significant p-values, although standardized effect sizes remained generally small.

Mean heart rate and minimum MAP showed the largest standardized differences between patients with and without sepsis.

In a dataset of this size, even small differences can reach statistical significance. Effect sizes therefore provide important additional context when assessing the relevance of group differences.

### Mann–Whitney U Analysis

Non-parametric testing also identified differences in the distributions of selected skewed laboratory variables.

| Feature | Statistic | p-value |
|---|---:|---:|
| Lactate_max | 10,451,437.5 | <0.001 |
| Creatinine_max | 58,380,432.5 | <0.001 |
| Platelets_min | 41,761,867.0 | <0.001 |

These findings complement the Welch t-test results, although the two statistical tests address different hypotheses.

---

## Correlation Analysis

Pairwise correlations were examined before multivariable modeling.

All absolute correlation coefficients among the selected primary clinical features were below 0.30. The strongest correlation was between mean heart rate and respiratory rate (r ≈ 0.26).

The pairwise correlation analysis therefore provided no evidence of strong multicollinearity among the selected predictors.

---

## Primary Logistic Regression Model

A multivariable logistic regression model served as an interpretable baseline for assessing the combined discriminatory ability of routinely available clinical features.

The model included:

- `HR_mean`
- `MAP_min`
- `Resp_mean`
- `Creatinine_max`
- `Platelets_min`
- `Age_first`

Lactate was deliberately excluded because of its high and outcome-dependent missingness.

### Preprocessing

A scikit-learn pipeline combined preprocessing and model fitting to prevent leakage during these steps.

The pipeline consisted of median imputation for missing predictor values, feature standardization using `StandardScaler`, and logistic regression.

The dataset was divided into a training set (70%) and a test set (30%). Stratified sampling preserved the sepsis prevalence of approximately 7.3% in both subsets.

### Class Imbalance

An initial unweighted logistic regression model achieved approximately 93% accuracy but failed to identify any patients with sepsis at the default classification threshold.

This result illustrates why accuracy alone is misleading in a substantially imbalanced clinical dataset.

The final primary model used:

`class_weight="balanced"`

This increased the contribution of the minority sepsis class during model fitting.

## Model Performance

At the default classification threshold, the balanced logistic regression model achieved the following results:

| Metric | Result |
|---|---:|
| Sepsis Recall | 0.62 |
| Sepsis Precision | 0.12 |
| Sepsis F1-score | 0.20 |
| Accuracy | 0.63 |
| ROC-AUC | 0.67 |
| Average Precision | 0.14 |

Class weighting substantially improved sensitivity compared with the unweighted model. However, this improvement came at the cost of a large number of false-positive classifications.

In a clinical screening setting, this trade-off matters: identifying more patients with sepsis may also increase the number of alerts that healthcare professionals need to assess.

## Multivariable Associations

Feature standardization before logistic regression allows a more direct comparison of coefficient magnitudes.

| Feature | Standardized Coefficient | Direction |
|---|---:|---|
| HR_mean | +0.325 | Higher values associated with sepsis |
| MAP_min | -0.313 | Lower values associated with sepsis |
| Creatinine_max | +0.180 | Higher values associated with sepsis |
| Resp_mean | +0.174 | Higher values associated with sepsis |
| Platelets_min | -0.126 | Lower values associated with sepsis |
| Age_first | +0.033 | Minimal association |

Mean heart rate and minimum MAP showed the strongest multivariable associations with sepsis status.

The direction and relative magnitude of the coefficients were broadly consistent with the preceding univariate findings.

## Clinical Interpretation

Patients with sepsis showed greater physiological disturbance, including higher heart and respiratory rates, lower minimum mean arterial pressure, higher maximum creatinine, and lower minimum platelet counts.

Maximum lactate was also higher among patients with sepsis who had available measurements.

These findings are consistent with cardiovascular stress, hemodynamic instability, and organ dysfunction associated with severe systemic illness.

However, clinically plausible and statistically significant group differences did not translate into strong individual-level discrimination.

The primary model achieved a ROC-AUC of 0.67 and an average precision of 0.14, indicating modest discriminatory ability and limited performance for the minority sepsis class.

The results illustrate the distinction between identifying characteristics associated with a clinical condition at group level and using those characteristics to reliably classify individual patients.

## Key Findings

Several routinely collected clinical variables differed between patients with and without sepsis. Mean heart rate and minimum MAP showed both the largest standardized group differences and the strongest multivariable associations.

Despite frequent statistically significant findings in this large cohort, effect sizes were generally small.

Lactate provided clinically relevant information but showed substantial and outcome-dependent missingness, limiting its suitability for inclusion in the primary model.

Class imbalance made overall accuracy misleading. Class weighting improved sepsis sensitivity but generated many false-positive classifications.

Overall, the selected patient-level features provided modest discriminatory ability and were insufficient for high-performance sepsis classification.

---

## Secondary Analysis: Lactate and Informative Missingness

Lactate was investigated separately because of its clinical relevance in critically ill patients and its substantial missingness.

### Lactate Availability

Approximately 69% of patients had no recorded lactate measurement. Measurement availability differed considerably between outcome groups.

| Group | Lactate Not Measured | Lactate Measured |
|---|---:|---:|
| Non-Sepsis | 71.5% | 28.5% |
| Sepsis | 38.0% | 62.0% |

These differences suggest that lactate measurements were unlikely to be missing completely at random.

Three logistic regression models were compared to examine whether the lactate value itself or the availability of a measurement provided additional discriminatory information.

All three models used the same train-test split and preprocessing strategy.

### Model Comparison

| Model | ROC-AUC | Average Precision | Sepsis Precision | Sepsis Recall | Sepsis F1 |
|---|---:|---:|---:|---:|---:|
| Primary model | 0.666 | 0.141 | 0.117 | 0.619 | 0.197 |
| Primary + Lactate_max | 0.672 | 0.147 | 0.124 | 0.626 | 0.207 |
| Primary + Lactate_max + Lactate_measured | **0.737** | **0.185** | **0.142** | **0.652** | **0.233** |

Adding maximum lactate alone produced only a small improvement in model discrimination.

Including an additional binary indicator of whether lactate had been measured (`Lactate_measured`) improved ROC-AUC, average precision, precision, recall, and F1-score more substantially.

### Model Coefficients

The full secondary model produced the following standardized logistic regression coefficients:

| Feature | Standardized Coefficient |
|---|---:|
| Lactate_measured | **+0.549** |
| HR_mean | +0.258 |
| MAP_min | -0.202 |
| Creatinine_max | +0.177 |
| Resp_mean | +0.172 |
| Platelets_min | -0.046 |
| Age_first | +0.043 |
| Lactate_max | +0.033 |

The measurement availability indicator had the largest standardized coefficient in the model. In comparison, the coefficient for maximum lactate was small.

### Interpretation

In this patient-level analysis, knowing whether lactate had been measured provided considerably more discriminatory information than the recorded lactate value itself.

This finding is consistent with informative missingness in clinical data.

Clinical measurements are not necessarily obtained at random. Physicians may be more likely to request lactate measurements in patients with greater disease severity, suspected hypoperfusion, or clinical concern for sepsis.

Measurement availability can therefore reflect both patient physiology and clinical decision-making.

The improved model performance after adding `Lactate_measured` should not be attributed to the lactate biomarker itself. Instead, it suggests that the circumstances under which a measurement is obtained can contain additional information about a patient's condition.

This has implications for model generalizability. A model that relies on measurement availability may perform differently in hospitals with different testing practices, diagnostic protocols, or clinical workflows.

---

## Limitations

### Temporal Information and Prediction Timing

The analysis reduces longitudinal ICU measurements to patient-level summary statistics. This removes information about the temporal relationship between individual measurements and sepsis onset.

Features such as maximum lactate or minimum MAP may include measurements obtained after sepsis has already developed.

The model therefore describes differences between patients with and without sepsis. It does not establish whether these differences were present before sepsis onset and should not be interpreted as an early-sepsis prediction model.

### Missing Data

Lactate measurements showed substantial and outcome-dependent missingness.

Median imputation provides a simple approach to handling missing values but does not account for the potentially complex clinical mechanisms that determine whether measurements are obtained.

### Class Imbalance and Model Performance

Class weighting improved sensitivity for the minority sepsis class but did not overcome the limited discriminatory information contained in the selected features.

The resulting models continue to produce substantial numbers of false-positive classifications.

### Validation and Clinical Applicability

The project did not include external validation. Its findings are exploratory and do not establish model performance across different hospitals or patient populations.

The models are not intended for clinical decision-making.

---

## Clinical Relevance

Working with real-world ICU data involves more than selecting an algorithm and evaluating its performance.

This project examines practical challenges in clinical data analysis, including longitudinal feature engineering, extensive and informative missingness, extreme but clinically plausible measurements, and substantial class imbalance.

It also illustrates why statistical significance should be interpreted alongside effect sizes, why group-level associations do not necessarily translate into reliable individual-level discrimination, and why improving sensitivity may increase the burden of false-positive alerts.

The analysis provides an interpretable starting point for more advanced temporal modeling.

## Visualizations

The project includes the following visualizations:

- Patient cohort distribution
- Clinical variable distributions
- Sepsis versus non-sepsis boxplots
- Missingness analyses
- Correlation heatmap
- Confusion matrix
- ROC curve
- Precision-recall curve

## Tools Used

- Python
- Pandas
- NumPy
- SciPy
- scikit-learn
- Seaborn
- Matplotlib
- KaggleHub

---

## Future Work – V2

The main objective of V2 is to move from patient-level association analysis toward temporally valid early-sepsis prediction.

This requires defining a clinically meaningful prediction window before sepsis onset and restricting predictors to information available at the intended prediction time. Temporal features and trends could provide additional information beyond patient-level summary statistics.

Further work should investigate more advanced missing-data strategies, particularly the role of lactate availability and informative missingness.

Logistic regression could be compared with tree-based models, while threshold optimization should reflect clinical objectives rather than overall accuracy alone.

Additional evaluation should include cross-validation, probability calibration, model explainability, and external validation where suitable data are available.

The central distinction for V2 is between describing patients who develop sepsis and predicting sepsis before it occurs.
