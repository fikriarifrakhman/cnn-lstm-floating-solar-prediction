# CNN-LSTM Optimization for Floating Solar Panel Power Prediction

A comparative study of metaheuristic optimization algorithms for improving CNN-LSTM model performance in floating solar panel output power prediction.

## 1. Research Overview

This project evaluates the performance of four metaheuristic optimization algorithms in optimizing the hyperparameters of a CNN-LSTM model for predicting floating solar panel power output.

The study focuses on comparing the standard implementations of:

- Whale Optimization Algorithm (WOA)
- Particle Swarm Optimization (PSO)
- Ant Lion Optimizer (ALO)
- Multi-Verse Optimizer (MVO)

The objective is to investigate how different optimization algorithms influence the predictive performance of the CNN-LSTM architecture.

## 2. Research Objectives

- Develop a CNN-LSTM model for floating solar panel power prediction.
- Optimize CNN-LSTM hyperparameters using four metaheuristic algorithms.
- Compare model performance under a consistent experimental framework.
- Identify the optimization algorithm that provides the most effective predictive performance.

## 3. Dataset

The research uses real-world monitoring data collected from a floating solar panel installation at Lake Rawa Pening, Indonesia.

| Description | Information |
|---|---|
| Dataset period | September 18 – October 18, 2025 |
| Number of observations | 14,493 records |
| Prediction target | Total Voltage (`Vtotal`) |
| Sliding window | 60 time steps |

### Input Features

- Temperature (`Temp`)
- Light intensity (`Light`)
- Wind speed (`Wind`)
- Total voltage (`Vtotal`)
- Time encoding (`Time_sin`, `Time_cos`)
- Date encoding (`Date_sin`, `Date_cos`)

**Dataset Availability:** The original dataset is not included in this repository. Access and use of the dataset are subject to the data owner's permission.

## 4. Research Methodology

The research workflow consists of the following stages:

1. Dataset preparation and preprocessing.
2. Feature selection and temporal feature encoding.
3. Time-series sequence generation using a sliding window.
4. CNN-LSTM model development.
5. Hyperparameter optimization using WOA, PSO, ALO, and MVO.
6. Model evaluation and comparative analysis.
7. Visualization of prediction results and optimization convergence.

## 5. Repository Structure

```text
cnn-lstm-floating-solar-prediction/
│
├── 01_Data_Preprocessing.ipynb
├── 02_CNN_LSTM_Metaheuristic_Optimization.ipynb
└── README.md
```

## 6. Notebooks

### 01. Data Preprocessing

This notebook contains the dataset preparation and preprocessing procedures used in the research.

[Open Data Preprocessing Notebook in Google Colab](https://colab.research.google.com/github/fikriarifrakhman/cnn-lstm-floating-solar-prediction/blob/main/01_Data_Preprocessing.ipynb)

### 02. CNN-LSTM Metaheuristic Optimization

This notebook contains the CNN-LSTM implementation, hyperparameter optimization experiments using WOA, PSO, ALO, and MVO, model evaluation, and visualization of experimental results.

[Open CNN-LSTM Optimization Notebook in Google Colab](https://colab.research.google.com/github/fikriarifrakhman/cnn-lstm-floating-solar-prediction/blob/main/02_CNN_LSTM_Metaheuristic_Optimization.ipynb)

## 7. Technologies

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- CNN-LSTM
- Metaheuristic Optimization
- Time-Series Forecasting
- Data Analysis and Visualization

## 8. Research Publication

This research is published in the *International Journal on Informatics Visualization (JOIV)*, 2026.

**Research Title:**

Evaluation of Metaheuristic Algorithms for Optimizing CNN-LSTM Models in Predicting the Output Power of Floating Solar Panels.

**DOI:** https://dx.doi.org/10.62527/joiv.10.3.4789

## 9. Author

**Fikri Arif Rakhman**

Master of Applied Telecommunications

**Research Interests:** Artificial Intelligence, Machine Learning, Deep Learning, Time-Series Forecasting, and Renewable Energy.

---

*This repository is part of an academic research project on deep learning and metaheuristic optimization for renewable energy prediction.*
