# Customer Churn Prediction


This project aims to predict customer churn for a retail bank.
Churn occurs when a client closes one or more banking products. By predicting churn, the bank can retain customers by targeting at-risk clients with personalized offers.


## Objectives


* Build a binary classification model (Exited = 1 if customer churns, 0 otherwise).

* Primary evaluation metric: ROC-AUC.

* Target performance: AUC > 72%, validated with k-Fold cross-validation (mean + standard deviation).


## Dataset

* 10,000 customers from France, Germany, and Spain.

* Features: credit score, age, tenure, balance, products, credit card ownership, activity index, estimated salary, etc.

* Target variable: Exited (1 = churn, 0 = stay).

* The dataset is provided as a CSV file on Google Drive. The download link is included in the notebook.


## Project Workflow

* All simulations are implemented in ChurnPrediction.ipynb.

* Preprocessing includes handling categorical and numerical variables.

* Models tested: Logistic Regression and HistGradientBoostingClassifier.


## How to Run

1. Clone this repository:

```python
git clone https://github.com/your-username/your-repo.git
cd your-repo


2. Install dependencies:


```python
pip install -r requirements.txt


3. Open the notebook:


```python
jupyter notebook ChurnPrediction.ipynb.


4. Run all cells – the dataset will be automatically downloaded from Google Drive.


## Requirements
Main Python packages:

```python
pandas
numpy
matplotlib
seaborn
scikit-learn
shap
jupyter
Install them all with:


```python
pip install -r requirements.txt