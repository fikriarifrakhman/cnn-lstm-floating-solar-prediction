CNN-LSTM Optimization for Floating Solar Panel Power Prediction

A comparative study of metaheuristic optimization algorithms for improving CNN-LSTM model performance in floating solar panel output power prediction.
Research Overview
This project evaluates the performance of four metaheuristic optimization algorithms in optimizing the hyperparameters of a CNN-LSTM model for predicting floating solar panel power output.
The study focuses on comparing the standard implementations of:
Whale Optimization Algorithm (WOA)
Particle Swarm Optimization (PSO)
Ant Lion Optimizer (ALO)
Multi-Verse Optimizer (MVO)
The objective is to investigate how different optimization algorithms influence the predictive performance of the CNN-LSTM architecture.

Research Objectives
Develop a CNN-LSTM model for floating solar panel power prediction.
Optimize CNN-LSTM hyperparameters using four metaheuristic algorithms.
Compare model performance under a consistent experimental framework.
Identify the optimization algorithm that provides the most effective predictive performance.

Dataset
The research uses real-world monitoring data collected from a floating solar panel installation at Lake Rawa Pening, Indonesia.
Dataset period: September 18 – October 18, 2025
Number of observations: 14,493 records

Input Features
The model uses the following input variables:
Temperature (Temp)
Light intensity (Light)
Wind speed (Wind)
Total voltage (Vtotal)
Time encoding (Time_sin, Time_cos)
Date encoding (Date_sin, Date_cos)
Prediction Target: Vtotal
Sliding Window: 60 time steps

Note: The original dataset is not included in this repository. Access and use of the dataset are subject to the data owner's permission.

Methodology
The research workflow consists of the following stages:
Dataset preparation and preprocessing.
Feature selection and temporal feature encoding.
Time-series sequence generation using a sliding window.
CNN-LSTM model development.
Hyperparameter optimization using WOA, PSO, ALO, and MVO.
Model evaluation and comparative analysis.
Visualization of prediction results and optimization convergence.

Repository Structure
cnn-lstm-floating-solar-prediction/
│
├── Thesis_CNN_LSTM_Metaheuristic.ipynb
└── README.md

Notebook
The main implementation is available in:
Thesis_CNN_LSTM_Metaheuristic.ipynb
The notebook contains the research implementation, optimization experiments, model evaluation, and visualization of results.
Open Notebook in Google Colab

Research Publication
This research is published in the International Journal on Informatics Visualization (JOIV), 2026.
Research Title: Evaluation of Metaheuristic Algorithms for Optimizing CNN-LSTM Models in Predicting the Output Power of Floating Solar Panels.
DOI: https://dx.doi.org/10.62527/joiv.10.3.4789

Technologies
Python
Google Colab
CNN-LSTM
Metaheuristic Optimization
Time-Series Forecasting
Data Analysis and Visualization

Author
Fikri Arif Rakhman
Master of Applied Telecommunications

Research interests: Artificial Intelligence, Machine Learning, Deep Learning, Time-Series Forecasting, and Renewable Energy.

This repository is part of an academic research project on deep learning and metaheuristic optimization for renewable energy prediction.
