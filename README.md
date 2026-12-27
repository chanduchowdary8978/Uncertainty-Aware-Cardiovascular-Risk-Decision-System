# Uncertainty-Aware-Cardiovascular-Risk-Decision-System
An end-to-end ML system for cardiovascular risk prediction with calibrated probabilities, uncertainty estimation, and cost-sensitive decision-making.



# Uncertainty-Aware Cardiovascular Risk Decision System

This project builds an end-to-end machine learning pipeline to predict cardiovascular disease risk and convert predictions into actionable decisions. The focus is not only on model performance, but also on reliability, uncertainty, and decision-making under asymmetric risk.

---

## Problem

In clinical settings, standard binary classification is not sufficient:

- Missing a high-risk patient is more costly than a false alarm  
- Predicted probabilities must be reliable (well-calibrated)  
- Some predictions carry uncertainty and should not be acted on directly  

This project incorporates these considerations into the modeling pipeline.

---

## System Overview

The system performs the following:

1. Predicts probability of cardiovascular disease  
2. Calibrates probabilities to reflect true likelihood  
3. Estimates prediction uncertainty using bootstrap sampling  
4. Optimizes decision thresholds using cost-sensitive analysis  
5. Maps predictions into actionable risk categories  

---

## Modeling

- Models used: Logistic Regression, KNN, Random Forest, Gradient Boosting, LightGBM  
- Evaluation: Stratified cross-validation  
- Selection metric: ROC-AUC (~0.80 for best model)  

---

## Feature Engineering

Derived features:

- BMI = weight / height²  
- Pulse pressure = systolic − diastolic  
- Mean arterial pressure  

These features capture cardiovascular stress more effectively than raw inputs.

---

## Calibration

- Reliability curves used to compare predicted vs actual probabilities  
- Brier score used as calibration metric  

Ensures predicted probabilities can be interpreted as risk.

---

## Cost-Sensitive Decision Threshold

- Higher penalty assigned to false negatives  
- Threshold optimized using expected cost formulation  

Improves recall of high-risk patients.

---

## Uncertainty Estimation

- Bootstrap resampling used to estimate prediction variance  
- Bootstrap-based prediction-variability intervals estimated for each prediction (these are not automatically calibrated clinical confidence intervals)  

Policy:
- High risk + high uncertainty → defer decision  

---

## Robustness Testing

Model evaluated under simulated real-world conditions:

- Missing data  
- Measurement noise  
- Distribution shift (age-based subsets)  

This helps identify failure modes before deployment.

---

## Explainability

- SHAP values used for global and local interpretation  
- Verified that important features align with known clinical factors  

---

## Decision Policy

Final outputs are mapped into risk tiers:

- High Risk: immediate referral  
- Moderate Risk: monitoring and follow-up  
- Low Risk: routine check  
- Uncertain: defer decision  

---

## Results

- Best model: Gradient Boosting  
- AUC: ~0.80  
- Calibration improved probability reliability  
- Cost-sensitive threshold increased sensitivity  
- Performance degrades under high noise conditions  

---

## Limitations

- Dataset is partially synthetic  
- No longitudinal or time-to-event modeling  
- Bootstrap uncertainty is computationally expensive  
- Causal relationships are not established  

---

## Pipeline

```
Data → Preprocessing → Feature Engineering → Model → Calibration  
     → Uncertainty → Threshold Optimization → Decision Policy
```

---

## Tech Stack

- Python  
- NumPy, pandas, scikit-learn  
- LightGBM  
- SHAP  
- Matplotlib, Seaborn  

---

## Future Work

- Add experiment tracking (MLflow)  
- Deploy using FastAPI  
- Add monitoring for drift and calibration  
- Extend to survival analysis with longitudinal data

---

## Clinical and statistical interpretation

This repository is a machine-learning decision-support experiment on the dataset described in the notebook; it is not a clinically validated risk calculator, medical device, or diagnostic tool. The reported ROC-AUC of approximately 0.80 is a dataset- and split-specific ranking result, not evidence of clinical utility or calibrated individual risk in another population. Do not interpret the risk tiers as treatment or referral instructions.

Calibration, bootstrap uncertainty, and cost-sensitive thresholding answer different questions: calibration concerns probability reliability, bootstrap spread reflects sampling/model variability under the chosen resampling scheme, and threshold optimization encodes an assumed error-cost ratio. None of these alone guarantees that a prediction is safe to act on. The bootstrap interval is not automatically a patient-level confidence interval with guaranteed coverage.

The dataset is partly synthetic and lacks longitudinal outcomes. External validation, subgroup sample counts, calibration-by-group, prospective evaluation, and clinician-led review would be required before any real-world clinical use. Feature associations and SHAP explanations are not causal effects.

---

## Visual workflow

```mermaid
flowchart TD
    A(["Cardiovascular dataset"]) --> B["Preprocessing + derived features"]
    B --> C["Train candidate classifiers"]
    C --> D["Stratified model evaluation"]
    D --> E["Select model"]
    E --> F["Probability calibration"]
    F --> G["Bootstrap prediction variability"]
    G --> H["Cost-sensitive threshold analysis"]
    H --> I{"Risk and uncertainty policy"}
    I -->|High risk · lower uncertainty| J["High-risk category"]
    I -->|Moderate risk| K["Moderate-risk category"]
    I -->|Low risk| L["Low-risk category"]
    I -->|High uncertainty| M["Defer / review"]
    classDef data fill:#e8f1ff,stroke:#356ac3,color:#142b4d
    classDef model fill:#f1eaff,stroke:#7952b3,color:#30204b
    classDef decision fill:#fff2d9,stroke:#b7791f,color:#4a3210
    classDef output fill:#e6f5ed,stroke:#27835a,color:#153d2b
    class A data
    class B,C,D,E,F,G model
    class H,I decision
    class J,K,L,M output
```

This is an experimental decision-support pipeline on a partly synthetic dataset, not a clinically validated risk calculator. Bootstrap variability is not automatically a calibrated clinical confidence interval.
