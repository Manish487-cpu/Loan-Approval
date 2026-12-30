LoanPredict AI — Loan Approval Prediction System

Description:

An end-to-end Flask and Scikit-learn web app trained on 45,000 historical loan records using a RandomForestClassifier (19 engineered features) to predict default probability, classify applicants into Low/Medium/High risk tiers, provide plain-language explanations, save user history in SQLite, visualize trends, and export PDF reports via ReportLab.

Key Highlights:

Built with Python, Flask, Flask-Login, Pandas, NumPy, Scikit-learn, Joblib, SQLite, ReportLab, and Gunicorn.
Engineers a loan_to_income_ratio feature and aligns one-hot encoding against saved feature_names.pkl.
Includes user authentication, per-user prediction history, an analytics dashboard, and downloadable A4 PDF reports.
