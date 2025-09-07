# Predicting the Mental Health Impact of Financial Stress in America

Overview:
This project predicts mental health risk based on financial stress using public datasets combined with synthetic diary entries. It demonstrates full-stack AI/ML workflow, from data collection and cleaning to modeling, explainability, and interactive dashboard creation.

Features:
Predictive models for mental health outcomes.
Explainable AI outputs with feature importance and local explanations.
Fairness evaluation across demographic groups.
Interactive scenario dashboard for exploring financial stress impacts.

# Installation
## Clone the repo
git clone <https://github.com/designer-diaz/Mental_Health_Financial_Stress.git>
cd Mental_Health_Financial_Stress


## Set up environment
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt


## Run dashboard
streamlit run app/streamlit_app.py

Folder Structure
/data        # Raw and processed datasets
/notebooks   # EDA and experiments
/src         # Scripts for data, features, models, app
/models      # Saved model artifacts
/reports     # EDA report, final case study
/app         # Streamlit dashboard

## Usage
Explore cleaned datasets and features.
Run predictive models on sample data.
Use the dashboard to simulate financial stress scenarios.
Review explainability reports and fairness analysis.

# Contribution
Solo portfolio project. 

License
MIT License
