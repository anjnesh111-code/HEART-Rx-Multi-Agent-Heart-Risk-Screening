# HEART-Rx: Multi-Agent AI System for Early Cardiovascular Risk Screening

**A multi-agent healthcare AI system combining longitudinal health signals, machine learning fusion, user-level memory and SHAP-based explainability.**

[![Kaggle](https://img.shields.io/badge/Kaggle-Capstone%20Project-20BEFF?logo=kaggle)](https://www.kaggle.com/competitions/agents-intensive-capstone-project)
[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/ML-LightGBM-orange)](https://lightgbm.readthedocs.io/)
[![Explainability](https://img.shields.io/badge/Explainability-SHAP-purple)](https://shap.readthedocs.io/)

## Overview

HEART-Rx is a multi-agent AI prototype designed to explore early cardiovascular risk screening through the analysis of longitudinal lifestyle, physiological and symptom-related signals.

Unlike conventional risk prediction approaches that assess individuals using a single snapshot of information, HEART-Rx processes four weeks of simulated user data to identify temporal patterns and combine complementary sources of information.

The system consists of two specialized agents and a fusion orchestrator, supported by user-level statistical memory, machine learning models and SHAP-based explanations.

**The project was developed for the Google Agents Intensive Capstone 2025, under the Agents for Good – Healthcare track.**

## Problem Statement

Cardiovascular risk is influenced by multiple interacting factors, including lifestyle, physiological changes, symptoms and personal health history.

HEART-Rx explores how these different signals can be processed through specialized agents and combined into an interpretable screening score.

## System Architecture

HEART-Rx consists of three primary components:

### 1. Lifestyle Agent

Analyzes continuous lifestyle and physiological measurements:

- Sleep duration and variability
- Daily steps and nighttime activity
- Stress levels
- Sentiment
- Resting heart rate
- Heart-rate variability (HRV)
- Age and BMI

Output: Lifestyle risk score and supporting reasoning.

### 2. Symptom Agent

Processes discrete symptom and health-history indicators:

- Chest pain
- Dizziness
- Tachycardia
- Chronic hypertension
- Family history

Output: Symptom risk score and explanation.

### 3. Fusion Orchestrator

Combines the outputs of specialized agents using:

- LightGBM
- Temporal trend features
- Per-user statistical memory
- Logistic Regression stacking
- Risk-score calibration

Output: Combined risk estimate and interpretable explanation.

## Architecture Diagram

```text
      Longitudinal User Data
                |
        +-------+-------+
        |               |
        v               v
  Lifestyle Agent   Symptom Agent
        |               |
        v               v
   Lifestyle Score  Symptom Score
        |               |
        +-------+-------+
                |
                v
       Fusion Orchestrator
                |
       +--------+--------+
       |                 |
       v                 v
  LightGBM Model    User Memory
       |                 |
       +--------+--------+
                |
                v
       Logistic Regression
            Stacking
                |
                v
        Risk Score Output
                |
                v
        SHAP Explanations
```

## Dataset

A custom synthetic longitudinal dataset was generated for experimentation.

| Attribute | Description |
|---|---|
| Users | 2,500 |
| Observation period | 4 weeks per user |
| Lifestyle features | 10 |
| Physiological features | 8 |
| Data type | Simulated longitudinal health data |

The dataset includes temporary fluctuations, underlying risk probabilities and event labels.

**Important:** The dataset is synthetic and does not represent real clinical observations.

## Feature Engineering and User Memory

The system incorporates temporal and derived features to represent changes in individual health signals.

### Temporal features

Per-user statistics include:

- Mean and standard deviation
- Multi-week trends using polynomial fitting
- Sleep trends
- Steps trends
- Stress trends
- Resting heart-rate trends
- HRV trends

### Derived features

- Sleep deficit
- Stress normalization
- Symptom count
- Smoker and family-history interaction
- Age categories
- BMI categories

These features provide historical context beyond individual weekly observations.

## Machine Learning Pipeline

| Component | Model | Configuration |
|---|---|---|
| Lifestyle Agent | LightGBM | 1,000 trees |
| Symptom Agent | LightGBM | 800 trees |
| Fusion Agent | LightGBM | 1,000 trees |
| Meta-model | Logistic Regression | Stacking |

GroupKFold evaluation by user ID was used to investigate generalization across users.

## Results

The reported experimental results are:

| Component | AUC |
|---|---:|
| Lifestyle Agent | 0.55 |
| Symptom Agent | 0.61 |
| Fusion Meta Agent | 0.70 |
| User-Level Evaluation | 0.84 |
| Calibrated Risk AUC | 0.65 |

The user-level evaluation aggregates weekly predictions to assess discrimination at the individual level.

These metrics are experimental results on synthetic data and should not be interpreted as clinical performance.

## Explainability

HEART-Rx integrates SHAP TreeExplainer to examine feature contributions.

The explanation pipeline identifies:

- Important lifestyle-related factors
- Important symptom-related factors
- Direction of feature contributions
- Combined explanations for individual user-week predictions

Example:

> Lifestyle factors: increased sleep deficit and reduced HRV. Symptom factors: reported chest discomfort and dizziness. These factors contribute to an elevated model-estimated risk score.

## Technologies Used

- Python
- Pandas and NumPy
- LightGBM
- Scikit-learn
- SHAP
- Matplotlib
- Seaborn
- Kaggle Notebooks

## Agentic AI Concepts Demonstrated

- Multi-agent architecture
- Specialized agent responsibilities
- Agent orchestration
- User-level statistical memory
- Context engineering
- Temporal feature aggregation
- ML-based decision fusion
- Explainable AI
- Agent-level evaluation and observability

The submitted implementation uses specialized machine learning agents and a fusion orchestrator. LLM-powered reasoning was identified as a potential future extension, not a completed component.

## Limitations

- The dataset is entirely synthetic.
- Results do not establish generalization to real-world patients.
- No prospective clinical validation has been performed.
- The system is a research prototype, not a medical diagnostic tool.
- Agent reasoning is primarily implemented through machine learning models rather than autonomous LLM-based agents.

## Future Work

- Integrate LLM-powered agents for structured reasoning.
- Develop an OpenAPI-based physiological data ingestion interface.
- Explore anomaly detection for longitudinal signals.
- Generate personalized longitudinal health reports.
- Investigate deployment using Google Cloud Run.
- Evaluate on appropriately governed real-world clinical datasets.

## Demo and Project Links

- **Kaggle Notebook:** [HEART-Rx](https://www.kaggle.com/code/anjneshsinghtomar/heartrx)
- **Kaggle Competition:** [Google Agents Intensive Capstone Project](https://www.kaggle.com/competitions/agents-intensive-capstone-project)
- **Project Demonstration:** [Watch on YouTube](https://www.youtube.com/watch?v=KDW5BjAHWxE)

## Author

**Anjnesh Singh Tomar**

Artificial Intelligence and Data Science

- GitHub: [anjnesh111-code](https://github.com/anjnesh111-code)
- LinkedIn: [Anjnesh Singh Tomar](https://www.linkedin.com/in/anjnesh-singh-tomar-05a4b3297/)
- Kaggle: [anjneshsinghtomar](https://www.kaggle.com/anjneshsinghtomar)

## Disclaimer

HEART-Rx is an academic research prototype built using synthetic data. It is intended for experimentation and educational purposes only. It has not been clinically validated and must not be used for diagnosis, treatment decisions or medical risk assessment.

## Acknowledgements

Developed as part of the Google Agents Intensive Capstone 2025 – Agents for Good, Healthcare track.
