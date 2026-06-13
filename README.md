# Prices Predictor System 📈

## Overview
The **Prices Predictor System** is an end-to-end Machine Learning pipeline designed to analyze historical data and predict future prices. This project includes data exploration, model training, and experiment tracking to ensure reproducible and accurate predictions.

## Repository Structure
* **`analysis/`**: Contains Jupyter Notebooks and exploratory data analysis (EDA) scripts used to understand the dataset.
* **`mlruns/`**: Stores MLflow tracking data, including model parameters, metrics, and run artifacts.
* **`config.yaml`**: The main configuration file containing parameters for data processing, model hyperparameters, and pipeline settings.
* **`src/`** *(or your main code folder)*: Contains the core Python scripts for the machine learning pipeline (data ingestion, preprocessing, training, and evaluation).

## Features
* **Automated Pipeline**: Streamlined processes from data ingestion to model evaluation.
* **Experiment Tracking**: Utilizes MLflow to log metrics and compare different model versions.
* **Configuration Driven**: Easily tweak parameters via `config.yaml` without hardcoding changes into the source code.

## Installation

1. **Clone the repository:**
```bash
   git clone [https://github.com/yourusername/prices-predictor-system.git](https://github.com/yourusername/prices-predictor-system.git)
   cd prices-predictor-system
