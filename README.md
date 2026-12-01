**InfraVekshan**
AI-powered risk intelligence for infrastructure project monitoring.

InfraVekshan predicts which projects are likely to run into trouble, explains why, and recommends what to do about it, before delays and cost overruns escalate.

The Problem

Large infrastructure projects are tracked through periodic progress reports. These reports record what has already happened, but they rarely flag what is about to go wrong. As a result:

Risky projects are noticed late, often after delays and cost overruns have already occurred.
Decision-makers have to read through large volumes of report data to spot trouble manually.
Missing or inconsistent data in reports goes unnoticed and weakens monitoring.
Even when a risk is identified, it is unclear which action would actually help.
The Solution

InfraVekshan adds an intelligence layer on top of project-monitoring data. It turns raw report data into early warnings that are explainable and actionable.

Capability	What it does
Risk Classification	Classifies each project as Low, Medium, or High risk
Cost Overrun Prediction	Estimates the likelihood and extent of cost overrun
Time Delay Prediction	Estimates expected schedule delay
Explainability (SHAP)	Shows which factors drive each prediction, so results are transparent
Action Recommendations	Suggests corrective actions based on the identified risk drivers
Impact Simulation	Simulates how a recommended action would change the outcome
Potential Data-Gap Analysis	Detects missing or weak data that reduces monitoring reliability

How It Works
Project Reports (PDF)
        │
        ▼
Data Extraction & Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
ML Models ──► Risk class · Cost overrun · Time delay
        │
        ▼
SHAP Explanations
        │
        ▼
Recommendations & Impact Simulation
        │
        ▼
Data-Gap Analysis
        │
        ▼
Dashboard
Data

The models are built from the PAIMANA Flash Report PDFs (June, July, and August 2026). Reports are parsed into structured tables, cleaned, and used to train the prediction models.

Raw report files may not be included in this repository. See the Setup section for how to use your own data.

Tech Stack
Language: Python
ML: scikit-learn and related libraries
Explainability: SHAP
Environment: Google Colab / Jupyter
Frontend prototype: HTML, CSS, JavaScript
Dashboard Preview

The frontend prototype shows what the combined system outputs: risk overview, project-level cards, explanations, recommendations, and data-gap insights, in a clean, enterprise-style interface.

<!-- Add screenshots here --> <!-- ![Dashboard](docs/dashboard.png) -->
Setup
bash
# 1. Clone the repository
git clone https://github.com/<your-username>/InfraVekshan.git
cd InfraVekshan

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the notebooks in order, or load the saved models

If the trained model files (.pkl) are not included, run the training notebook to regenerate them from your data.

Project Structure

Adjust this to match your actual folders.

InfraVekshan/
├── data/            # Input data (not tracked if private)
├── notebooks/       # Extraction, preprocessing, and training notebooks
├── models/          # Saved trained models
├── frontend/        # HTML/CSS/JS dashboard prototype
├── docs/            # Reports and screenshots
└── README.md
