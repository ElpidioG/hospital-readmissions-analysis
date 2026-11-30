# Hospital Readmissions

Which diabetic patients are readmitted to the hospital within 30 days, and can we predict it?

**Status:** in progress · Level 3 · machine learning on biomedical data · Project 9 of 10 in my [data analysis portfolio](https://github.com/ElpidioG/DataAnalysis)

**Live dashboard:** coming soon

## Business questions

1. What share of patients are readmitted within 30 days?
2. How do age, length of stay, medications and prior visits relate to readmission?
3. Does checking HbA1c (a blood sugar test) go with fewer readmissions?
4. How well can a model flag patients likely to come back, and which features drive it?

## Features

- [ ] Map ID codes to readable labels using `IDS_mapping.csv`
- [ ] Handle `?` as missing values and drop mostly empty columns
- [ ] Readmission rate (<30 days) overall and by age group, admission source and discharge type
- [ ] HbA1c tested vs not tested comparison
- [ ] Encode categorical features and handle class imbalance
- [ ] Train logistic regression and gradient boosting; compare with ROC-AUC
- [ ] Feature importance chart
- [ ] Streamlit dashboard with filters and the model's risk score

## Dataset

- **Name:** [Diabetes 130-US Hospitals for Years 1999–2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)
- **Source:** UCI Machine Learning Repository
- **What's in it:** 101,766 hospital encounters with 47 features
- The raw data is not committed to this repo. See [`data/README.md`](data/README.md) for how to download it.

## Tech stack

- Python 3
- pandas
- scikit-learn
- Plotly
- Streamlit
- Jupyter

**Concepts:** Messy real-world data, categorical encoding, class imbalance, gradient boosting, dashboards

## Run locally

```bash
git clone https://github.com/ElpidioG/hospital-readmissions-analysis.git
cd hospital-readmissions-analysis
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/analysis.ipynb

# dashboard
streamlit run app.py
```

## Project structure

```
hospital-readmissions-analysis/
├── data/               # raw data (downloaded, not committed)
├── notebooks/
│   └── analysis.ipynb  # the full analysis, step by step
├── images/             # charts used in this README
├── app.py              # Streamlit dashboard
├── requirements.txt
└── README.md
```

## Key findings

_To be written when the analysis is finished: the 3–5 most important insights, each with a chart._

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
