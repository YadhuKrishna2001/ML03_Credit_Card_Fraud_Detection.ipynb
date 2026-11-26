ML-03: Credit Card Fraud Detection
BLEEP Education Internship Project | Domain: FinTech
1. Project overview
This project builds a machine-learning workflow to identify potentially fraudulent credit-card transactions. It explores class imbalance, compares classification models, evaluates precision and recall, and demonstrates a transaction risk-scoring workflow.
The goal is to identify suspicious transactions while balancing fraud detection performance against false alarms.
2. Dataset
Dataset: Credit Card Fraud Detection
Source: Kaggle – Machine Learning Group (ULB)
Link: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
Target column: `Class` (`0` = legitimate, `1` = fraudulent)
Original dataset dimensions: 284,807 rows and 31 columns
The dataset is highly imbalanced. The original data contains 492 fraudulent transactions (about 0.173%). The notebook checks and removes duplicate records before creating train, validation, and test splits.
Do not commit the Kaggle CSV to this repository. Download it from Kaggle and upload it to Colab when prompted.
3. Models and methodology
The notebook compares:
Logistic Regression – baseline classification model.
Random Forest – tree-ensemble classifier.
The workflow includes:
Exploratory data analysis and class-distribution review
Missing-value and duplicate checks
Duplicate removal before splitting
Stratified train/validation/test splitting
Scaling `Time` and `Amount` within a preprocessing pipeline
Class-weight handling for imbalanced classes
Validation Average Precision and precision-recall curve comparison
Decision-threshold selection using validation F1-score
Final test evaluation using precision, recall, F1-score, Average Precision, classification report, confusion matrix, and a test precision-recall curve
Transaction risk scoring and a fraud-review flag
Saving the selected model and threshold configuration
4. Repository contents
```text
ML03-Credit-Card-Fraud-Detection/
├── ML03_Credit_Card_Fraud_Detection.ipynb
├── README.md
├── requirements.txt
├── artifacts/
│   ├── credit_card_fraud_model.pkl
│   └── model_config.json
└── reports/
    └── ML03_Credit_Card_Fraud_Detection_Report.pdf
```
5. Run the notebook
Open the notebook in Google Colab.
Download `creditcard.csv` from the Kaggle dataset page.
Run the notebook from the first cell.
When the upload prompt appears, select `creditcard.csv`.
Wait for all cells to complete.
Review the newly generated evaluation metrics and plots.
Download the newly trained model and `model_config.json` from the final cells.
The notebook uses the uploaded filename automatically.
6. Install dependencies
For a local Python environment:
```bash
pip install -r requirements.txt
```
The supplied model artifact was serialized with scikit-learn 1.6.1. The requirements file pins that version for compatibility. Re-run the notebook and replace the supplied artifact after the corrected workflow has been executed.
7. Model artifact status — read before use
The `artifacts/credit_card_fraud_model.pkl` and `artifacts/model_config.json` files supplied in this package are the previously generated artifacts from the earlier notebook run. The configuration currently records:
Model: Random Forest
Threshold: 0.39
These are provisional artifacts, not the regenerated outputs from the duplicate-cleaned notebook. Re-run the corrected notebook and replace both files with the newly downloaded outputs before treating them as final.
The pickle file should only be loaded from a trusted source. Pickle/joblib files can execute code during loading.
8. Evaluation notes
The earlier run recorded these preliminary test results before duplicate removal:
Metric	Preliminary value
Precision	0.9661
Recall	0.7703
F1-score	0.8571
Average Precision	0.8191
Selected threshold	0.39
These values are included only to document the earlier run. They must not be reported as final results after duplicate removal. Update this README and the PDF report with the metrics from the final corrected run.
9. Limitations
The dataset contains anonymized features (`V1`–`V28`), limiting direct interpretation.
Fraud patterns can change over time, so a model trained on historical data may become less effective.
Precision, recall, and false-alarm rates depend on the decision threshold.
The model's score is a model output and should not be interpreted as a guaranteed calibrated probability.
This is an educational prototype, not a production payment-security system.
10. Author
Yadhu Krishna K
MSc Artificial Intelligence and Machine Learning Graduate (2025)
GitHub: https://github.com/YadhuKrishna2001
LinkedIn: https://www.linkedin.com/in/yadhu-krishna-k-/
---
Project ID: ML-03 – Credit Card Fraud Detection  
Internship: BLEEP Education
