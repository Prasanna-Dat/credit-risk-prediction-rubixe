# Credit Risk Prediction – Bank GoodCredit

## Project Overview

This project focuses on predicting customer creditworthiness for Bank GoodCredit using Machine Learning techniques. The objective is to classify customers as good or bad credit risks based on historical data.

The solution includes data preprocessing, feature engineering, and classification models, achieving an accuracy of approximately 95.8%.

---

## Repository Structure

```
├── Data/
│   ├── Cust_Account.csv
│   ├── Cust_Demographics.csv
│   ├── Cust_Enquiry.csv
│
├── PRCL_0015_Bank_GoodCredit(Client_Project).ipynb
├── PRCL_0015_Bank_GoodCredit(Client_Project).pdf
├── Business Case for PRCL-0015.pdf
├── README.md
└── PRCL_0015_Bank_GoodCredit(Client_Project).zip
```

---

## Dataset Description

The dataset consists of multiple customer-related files:

* Cust_Account.csv: Customer account details
* Cust_Demographics.csv: Personal and demographic information
* Cust_Enquiry.csv: Loan enquiry and credit history

These datasets are merged to create a single dataset for model training.

---

## Data Preprocessing Steps

* Handling missing values
* Dropping columns with high missing percentage
* Encoding categorical variables
* Feature scaling
* Merging datasets
* Train-test split

---

## Models Used

* Logistic Regression
* Random Forest Classifier

Best performance was achieved using Random Forest and Logistic Regression with an accuracy of approximately 95.8%.

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/credit-risk-prediction-rubixe.git
cd credit-risk-prediction-rubixe
```

### 2. Install Required Libraries

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### 3. Run the Notebook

```bash
jupyter notebook
```

Open the file:
PRCL_0015_Bank_GoodCredit(Client_Project).ipynb

Run all cells sequentially.

---

## Project Workflow

1. Data Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Feature Engineering
5. Model Training
6. Model Evaluation
7. Prediction

---

## Business Objective

* Identify high-risk customers
* Reduce loan defaults
* Improve credit approval decisions

---

## Tools and Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* Jupyter Notebook

---

## Key Highlights

* End-to-end machine learning pipeline
* Real-world banking use case
* Model comparison and evaluation
* High accuracy model

---

## Author

Prasanna

---

## License

This project is for educational purposes only.
