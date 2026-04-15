# Domain Clinical Review — Sprint 4

This page documents why the top predicted features make clinical sense for each of the 20 supported clinical domains. Feature importance is computed using SHAP (SHapley Additive exPlanations).

## Clinical Justification Table

| Domain | Top Features | Clinical Justification |
|--------|-------------|----------------------|
| **Cardiology** (Heart Disease) | Chest pain type, Maximum heart rate, ST depression | Exercise-related variables are expected top predictors because coronary artery disease directly affects cardiac response to physical stress. ST depression during exercise is a classic indicator of myocardial ischaemia. |
| **Radiology** (Chest X-Ray) | Opacity score, Contrast, Lung area ratio | Pneumonia manifests as visible opacities in lung fields. Texture-based features capture the characteristic patterns of consolidation that radiologists assess. |
| **Nephrology** (CKD) | Serum creatinine, Blood urea, Haemoglobin | Elevated creatinine and urea indicate impaired glomerular filtration. Low haemoglobin reflects reduced erythropoietin production, a hallmark of advanced CKD. |
| **Oncology — Breast** | Concavity mean, Concave points, Perimeter mean | Irregular cell boundaries and larger nuclei are hallmarks of aggressive tumour growth. These morphological features are the same criteria used in histopathological grading. |
| **Neurology** (Parkinson's) | Jitter (%), Shimmer, HNR (Harmonics-to-noise ratio) | Parkinson's disease affects laryngeal muscle control, causing measurable changes in voice frequency variation (jitter) and amplitude variation (shimmer). |
| **Endocrinology** (Diabetes) | Glucose, BMI, Age | Glucose level and BMI are the primary indicators of insulin resistance. The Pima Indian dataset reflects the strong link between adiposity and type 2 diabetes onset. |
| **Hepatology** (Liver Disease) | ALT (Alamine Aminotransferase), AST (Aspartate Aminotransferase), Total Bilirubin | Elevated transaminases indicate hepatocyte injury. Bilirubin reflects impaired liver metabolism and is a standard marker in liver function panels. |
| **Cardiology — Stroke** | Age, Hypertension, Average glucose level | Stroke risk doubles each decade after age 55. Hypertension is the single most modifiable risk factor, and elevated glucose indicates diabetic vasculopathy. |
| **Mental Health** (Depression) | Stress level, Sleep hours, Social support | Chronic stress dysregulates the HPA axis. Poor sleep and social isolation are well-documented precipitants and maintainers of depressive episodes. |
| **Pulmonology** (COPD) | Smoking status, Cigarettes per day, Age | Tobacco exposure is the established primary cause of COPD. Cumulative pack-years (reflected by age + cigarettes/day) correlate with airflow limitation severity. |
| **Haematology** (Anaemia) | Haemoglobin, MCH, MCV | These are the standard haematological indices for anaemia classification. Low haemoglobin confirms anaemia; MCH and MCV differentiate iron-deficiency from megaloblastic types. |
| **Dermatology** | Erythema, Scaling, Definite borders | These are primary diagnostic criteria in clinical dermatology. The combination of specific papule types and distribution patterns differentiates psoriasis from lichen planus and other conditions. |
| **Ophthalmology** (Diabetic Retinopathy) | Microaneurysm detection scores, Exudate features, Macula distance | These directly correspond to clinical grading of diabetic retinopathy — the same pathological signs ophthalmologists assess during fundoscopic examination. |
| **Orthopaedics** (Spine) | Degree of spondylolisthesis, Pelvic incidence, Lumbar lordosis angle | These are the key biomechanical parameters in spinal assessment. Higher pelvic incidence correlates with lumbar lordosis abnormalities and vertebral slippage risk. |
| **ICU/Sepsis** | Lactate, Heart rate, WBC count | These are components of established sepsis screening tools (qSOFA, SOFA). Elevated lactate indicates tissue hypoperfusion, a hallmark of septic shock. |
| **Obstetrics** (Gestational Diabetes) | Glucose, BMI, Age | Pregnancy-induced insulin resistance is exacerbated by higher BMI and advanced maternal age. Glucose tolerance testing is the primary screening method. |
| **Cardiology — Arrhythmia** | QRS duration, P-R interval, Heart rate | These are fundamental ECG parameters for arrhythmia classification. Prolonged QRS suggests bundle branch blocks; abnormal P-R indicates conduction delays. |
| **Oncology — Cervical** | HPV status, Age, Number of sexual partners | HPV is the primary causative agent of cervical cancer. Screening guidelines are stratified by age and sexual history risk factors. |
| **Thyroid** | TSH, T3, FTI (Free Thyroxine Index) | These are the definitive biochemical markers for thyroid disease. Abnormal TSH with corresponding hormone changes differentiates hypo- from hyperthyroidism. |
| **Pharmacy** (Readmission) | Number of medications, Time in hospital, Number of diagnoses | Polypharmacy and comorbidity burden are validated predictors of hospital readmission. Complex post-discharge management increases readmission risk. |

## Methodology

- Feature importance was computed using SHAP (SHapley Additive exPlanations) with model-appropriate explainers:
  - **TreeExplainer** for Decision Tree, Random Forest, XGBoost, LightGBM
  - **LinearExplainer** for Logistic Regression
  - **KernelExplainer** for KNN, SVM, Naive Bayes
- Global importance = mean |SHAP value| per feature, normalised to [0, 1]
- All feature labels use clinical display names (not raw column names)
- Clinical justifications were reviewed against published medical literature

## References

- Lundberg, S. M., & Lee, S. I. (2017). A unified approach to interpreting model predictions. NeurIPS.
- Each domain's clinical context is documented in the application's domain registry (`domain_service.py`)
