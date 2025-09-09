# Loan Approval Prediction  

This project predicts whether a loan application should be approved or not based on applicant details. It leverages **Machine Learning classification models** to assist in financial decision-making by analyzing applicant attributes like income, credit history, loan amount, and more.  

---

## 🚀 Features  
- Data preprocessing (handling missing values, categorical encoding, scaling)  
- Exploratory Data Analysis (EDA) with visualizations  
- Multiple ML models for classification (Logistic Regression, Decision Tree, Random Forest, etc.)  
- Model evaluation using accuracy, precision, recall, F1-score, and ROC-AUC  
- Ready to integrate with web applications for real-time loan approval predictions  

---

## 📂 Project Structure  
```bash
├── loan-approval-prediction.ipynb   # Jupyter Notebook with workflow
├── README.md                        # Project documentation
├── requirements.txt                 # Python dependencies                        # Dataset files (CSV/Excel)
```

---

## 🛠️ Installation & Setup  

1. Clone the repository  
```bash
git clone https://github.com/anasdev-10/Loan-Approval-System.git 
cd Loan-Approval-System
```

2. Create a virtual environment (recommended)  
```bash
python -m venv venv
source venv/bin/activate   # On macOS/Linux
venv\Scripts\activate      # On Windows
```

3. Install dependencies  
```bash
pip install -r requirements.txt
```

4. Run Jupyter Notebook  
```bash
jupyter notebook loan-approval-prediction.ipynb
```

---

## 📊 Dataset  

Typical dataset features:  
- **Gender** → Applicant gender  
- **Married** → Marital status  
- **Dependents** → Number of dependents  
- **Education** → Education level  
- **Self_Employed** → Employment status  
- **ApplicantIncome** → Monthly income of applicant  
- **CoapplicantIncome** → Income of co-applicant  
- **LoanAmount** → Loan amount requested  
- **Loan_Amount_Term** → Term of loan (in months)  
- **Credit_History** → Credit history (1 = good, 0 = bad)  
- **Property_Area** → Urban/Semiurban/Rural  
- **Loan_Status** → Target (Y/N)   
---

## 🧠 Models Used  
- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  
- Support Vector Machine (SVM) 
---

## 🔮 Future Improvements  
- Hyperparameter tuning with GridSearchCV/RandomizedSearchCV  
- Deploy as a **Flask/Streamlit web app** for loan approval predictions  
- Add explainability with **SHAP or LIME** to understand model decisions  

---

## 🤝 Contributing  
Contributions are welcome! Please fork the repo, make changes, and submit a pull request.  

---

## 📜 License  
This project is licensed under the MIT License.  
