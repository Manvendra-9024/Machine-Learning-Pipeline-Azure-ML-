# Machine Learning Pipeline with Azure ML Studio

## Overview
An end-to-end machine learning pipeline built on Azure ML Studio, covering data ingestion, preprocessing, model training, evaluation, and deployment.

## Tools & Technologies
- **Azure ML Studio** – Pipeline orchestration, experiment tracking, model registry
- **Python 3.10+** – Core scripting and pipeline components
- **Pandas** – Data ingestion, cleaning, and transformation
- **Scikit-learn** – Model training, evaluation, and preprocessing pipelines

## Project Structure
```
machine_learning_pipeline_azure_ml/
├── pipelines/
│   ├── data_prep_component.py
│   ├── train_component.py
│   └── evaluate_component.py
├── notebooks/
│   └── exploratory_analysis.ipynb
├── src/
│   ├── preprocess.py
│   ├── train.py
│   └── evaluate.py
├── config/
│   └── pipeline_config.yml
├── requirements.txt
└── README.md
```

## Pipeline Stages
1. **Data Ingestion** – Load raw datasets from Azure Blob Storage using Pandas
2. **Data Preprocessing** – Handle missing values, encoding, feature scaling via Scikit-learn pipelines
3. **Model Training** – Train classification/regression models (e.g., RandomForest, XGBoost)
4. **Evaluation** – Accuracy, F1-score, RMSE metrics logged to Azure ML experiments
5. **Deployment** – Register best model, deploy to Azure Managed Online Endpoint

## Setup & Run
```bash
pip install -r requirements.txt
az ml job create --file config/pipeline_config.yml --workspace-name <your-workspace>
```

## Key Features
- Parameterized, reusable pipeline components
- Automatic experiment tracking and model versioning
- Scalable compute cluster configuration
- CI/CD-ready with Azure DevOps integration
