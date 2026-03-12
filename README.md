# Telecom Customer Churn Prediction

!(https://i.imgur.com/example.png)
> A predictive analytics project to identify high-value prepaid customer churn for a telecom operator, achieving 65.5% recall in identifying at-risk customers.

---

## Table of Contents
- [About The Project](#about-the-project)
- [Key Findings & Results](#key-findings--results)
- [Methodology](#methodology)
- [Built With](#built-with)
- [Installation](#installation)
- [Usage](#usage)

---

## About The Project

This project addresses the critical business problem of customer churn within the prepaid telecom sector, where a small fraction of high-value customers often contribute to the majority of the revenue. The primary objective was to build a machine learning model capable of identifying these high-value customers who were at risk of churning.

The analysis was conducted on a four-month customer dataset, where the goal was to use data from the first three months (the 'good' and 'action' phases) to predict churn in the fourth month (the 'churn' phase). A customer was defined as "churned" if they demonstrated no usage activity—either calls or mobile internet—in the final month.

---

## Key Findings & Results

* **Final Predictive Model**: After evaluating several models, a **Random Forest Classifier** was selected as the final predictive model. It was trained on the top 50 principal components derived from the dataset to maximize predictive power.

* **Model Performance**: On the unseen test data, the model achieved a **recall of 65.5%**. This means it successfully identified nearly two-thirds of the high-value customers who were about to churn, allowing the business to target them with retention strategies.

* **Top Predictors of Churn**: An interpretable Logistic Regression model was used to identify the most significant factors driving churn. The analysis revealed that a sharp **decrease in the following metrics during the 'action' month (month 8)** were the strongest indicators that a high-value customer would churn:
    1.  **Total Incoming Call Minutes** (`total_ic_mou_8`)
    2.  **Total Outgoing Call Minutes** (`total_og_mou_8`)
    3.  **Average Revenue Per User** (`arpu_8`)
    4.  **Roaming Outgoing Call Minutes** (`roam_og_mou_8`)
    5.  **Local Outgoing Call Minutes** (`loc_og_mou_8`)

* **Business Recommendations**: Based on these findings, it is recommended to proactively monitor high-value customers who show a significant drop in call minutes or revenue in their third month. Targeted interventions, such as personalized recharge offers or service quality checks, could be deployed to prevent them from churning.

---

## Methodology

The project followed a structured data science workflow:

1.  **Data Preparation**: Initial steps involved handling missing values, converting columns to appropriate data types, and performing exploratory data analysis to uncover initial insights.
2.  **Feature Engineering**: New features were derived from existing data to better capture customer behavior indicative of churn.
3.  **High-Value Customer Segmentation**: To focus on the most impactful customers, the dataset was filtered to include only "high-value" customers, defined as users whose average recharge amount was in the 70th percentile or higher.
4.  **Modeling**: A dual-modeling approach was adopted:
    * **Predictive Model**: A Random Forest model was built for high accuracy, using PCA for dimensionality reduction.
    * **Interpretable Model**: A Logistic Regression model was developed to identify the most significant variables that act as strong predictors of churn.
5.  **Handling Class Imbalance**: Techniques to handle class imbalance were applied during training to ensure the model was effective at identifying the minority (churn) class.

---

## Built With
* Python
* Pandas & NumPy
* Scikit-learn
* Matplotlib & Seaborn

---

## Installation

1.  Clone the repo:
    ```sh
    git clone [https://github.com/your_username/your_repository.git](https://github.com/your_username/your_repository.git)
    ```
2.  Install the required packages:
    ```sh
    pip install -r requirements.txt
    ```
---

## Usage

The entire analysis, from data cleaning to modeling and evaluation, is documented in the `telecom-churn-case-study.ipynb` Jupyter Notebook.

To reproduce the project, download the dataset from [here](https://drive.google.com/file/d/1SWnADIda31mVFevFcfkGtcgBHTKKI94J/view), place it in the project folder, and run the notebook cells sequentially.
