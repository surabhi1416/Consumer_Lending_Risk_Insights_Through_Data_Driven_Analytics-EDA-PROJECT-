# Consumer_Lending_Risk_Insights_Through_Data_Driven_Analytics-EDA-PROJECT-

# Consumer Lending Risk Insights Through Data-Driven Analytics

## Project Overview

Consumer lending institutions need to evaluate loan applications carefully to reduce repayment risks while ensuring responsible access to credit.

This project, **Consumer Lending Risk Insights Through Data-Driven Analytics**, analyses historical loan application data to understand the factors associated with payment difficulties and identify patterns that can support better credit assessment and lending decisions.

Using Python, data analysis, exploratory data analysis (EDA), and statistical hypothesis testing, the project examines applicant financial information, previous loan history, credit scores, and other relevant characteristics.

The goal is to turn raw loan data into meaningful business insights that help lenders make more informed, consistent, and responsible decisions.

## Problem Statement

Before making informed lending decisions, financial institutions may face several challenges:

- Difficulty identifying applicants who may experience repayment problems.
- Large datasets containing missing values, outliers, and complex relationships.
- Risk of making decisions based on individual factors rather than considering the complete applicant profile.
- Limited understanding of how previous loan rejections and financial indicators relate to repayment difficulties.
- Need to balance credit risk assessment with fair lending practices.

This project addresses these challenges through structured data analysis and statistical investigation.

## Project Objectives

- Clean and prepare historical loan application data.
- Identify and handle missing values, outliers, and unusual records.
- Perform univariate, bivariate, and multivariate exploratory data analysis.
- Understand relationships between applicant characteristics and payment difficulties.
- Analyse the relationship between previous loan rejections and current repayment outcomes.
- Perform statistical hypothesis testing to validate important business questions.
- Develop actionable recommendations to support responsible lending decisions.

## Dataset Description

The project uses historical consumer lending data based on the Home Credit Default Risk dataset.

| Dataset | Description |
|---|---|
| Applicant data | Information about applicants, financial details, and loan outcomes |
| Previous loan data | Historical information about applicants' previous loan applications |

**Applicant dataset:**
- Records: 307,511
- Original features: 122
- Target variable: `TARGET`

**Target variable interpretation:**
- `TARGET = 0`: Applicant repaid the loan.
- `TARGET = 1`: Applicant experienced payment difficulties.

**Target distribution:**
- Applicants who repaid: 282,686
- Applicants with payment difficulties: 24,825
- Overall payment-difficulty rate: 8.07%

*Note: The dataset files are not included in this repository. Refer to the original dataset source and its usage terms.*

## Technologies and Libraries

- **Python** – Programming and analysis
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **SciPy** – Statistical hypothesis testing
- **Statsmodels** – Statistical analysis
- **Jupyter Notebook / Google Colab** – Development environment

## Project Workflow

### 1. Data Cleaning and Preprocessing
- Identified missing values.
- Examined duplicate records.
- Handled outliers and unusual values.
- Reviewed data types and inconsistent records.
- Selected relevant features based on business utility.

### 2. Exploratory Data Analysis (EDA)

**Univariate Analysis**
- Income distribution
- Credit amount
- Applicant age
- Loan annuity
- Education level
- Employment duration

**Bivariate Analysis**
- Credit amount vs. payment difficulties
- Income groups vs. payment difficulties
- Housing type vs. payment difficulties
- Occupation vs. payment difficulties
- External credit scores vs. payment difficulties

**Multivariate Analysis**
- Income, credit amount, and payment difficulties
- Age, occupation, and payment difficulties
- Housing type and external credit scores

### 3. Correlation Analysis

Examined relationships between numerical variables to identify important associations, redundant features, and potential patterns in the dataset.

### 4. Hypothesis Testing

Five business questions were investigated using statistical tests:

1. Do applicants experiencing payment difficulties have significantly lower income than applicants who repay?
2. Does the payment-difficulty rate differ across genders?
3. Are education level and payment difficulties statistically associated?
4. Do previous loan rejections indicate a higher likelihood of current payment difficulties?
5. Is the observed payment-difficulty rate higher than an assumed 5% comparison benchmark?

Statistical methods included:
- Independent two-sample t-test
- Two-proportion Z-test
- Chi-square test of independence
- One-sample proportion Z-test

## Key Findings and Business Insights

### 1. Overall Payment-Difficulty Rate
The dataset contains 307,511 applicants, with 8.07% experiencing payment difficulties.

**Business insight:** Understanding the characteristics of this group can help lenders improve their risk assessment process.

### 2. Income and Payment Difficulties
Applicants experiencing payment difficulties had a slightly lower average income than applicants who repaid their loans.

**Business insight:** Income is relevant to affordability assessment, but it should not be used as the only lending decision factor.

### 3. Previous Loan Rejections
- Applicants without previous loan rejections: approximately 7.00% payment-difficulty rate.
- Applicants with at least one previous loan rejection: approximately 10.32%.

**Business insight:** Previous application history may provide useful additional information during credit assessment.

### 4. External Credit Scores
Applicants experiencing payment difficulties generally showed lower median external credit scores.

**Business insight:** External credit scores can provide useful risk signals when evaluated alongside other financial information.

### 5. Applicant Characteristics
Payment-difficulty rates varied across education, occupation, housing, and gender groups.

**Business insight:** These patterns are useful for understanding the dataset, but demographic and social characteristics should not be used as stand-alone reasons to reject applicants.

### 6. Statistical Findings
The hypothesis tests identified statistically significant differences or associations across the five investigated questions.

**Important benchmark note:** The 5% comparison used in the fifth hypothesis test is an assumed reference benchmark, not a verified industry average.

## Business Recommendations

Based on the analysis, the following recommendations can support better lending decisions:

1. **Improve affordability assessment:** Evaluate income in relation to the requested credit amount and repayment obligations.
2. **Review previous loan history:** Consider previous application outcomes as one additional risk indicator.
3. **Use external credit scores carefully:** Combine score information with other relevant financial indicators.
4. **Avoid single-factor decisions:** Assess applicants using multiple relevant indicators instead of relying on one variable.
5. **Promote fair lending:** Monitor decision-making practices to avoid unfair discrimination.
6. **Continuously monitor outcomes:** Review repayment patterns and update risk assessment practices as new data becomes available.

## Final Outcome

The project demonstrates how historical lending data can be transformed into meaningful business insights through data cleaning, exploratory analysis, correlation analysis, and statistical hypothesis testing.

It provides a structured, data-driven approach to understanding repayment difficulties and supports more informed, responsible, and fair credit assessment.

**This project is an analytical decision-support study, not a deployed machine learning model or an automated loan approval system.**

## Repository Structure

```text
consumer-lending-risk-analysis/
│
├── README.md
│
├── Consumer_Lending_Risk_Analysis.ipynb
│
├── presentation/
│   └── Consumer_Lending_Risk_Insights_Presentation.pptx
│
├── videos/
│   └── consumer_lending_risk_insights_decision_video.mp4
│
├── images/
│   └── EDA charts and project screenshots
│
├── requirements.txt
│
└── .gitignore
```

## How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd consumer-lending-risk-analysis
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Download the required dataset files from the original dataset source.

5. Place the dataset files in the appropriate project directory and update notebook file paths if necessary.

6. Open the Jupyter Notebook:

```bash
jupyter notebook
```

7. Open `Consumer_Lending_Risk_Analysis.ipynb` and run the cells.

## Project Deliverables

- Jupyter Notebook containing data cleaning, EDA, correlation analysis, and hypothesis testing.
- PowerPoint presentation summarizing the business problem, findings, and recommendations.
- Short project video explaining the problem, solution, and business insights.
- Business recommendations for informed credit assessment.

## Author

**Project:** Consumer Lending Risk Insights Through Data-Driven Analytics

**Domain:** Data Analytics | Consumer Lending | Financial Risk Analysis

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels, Jupyter Notebook

---

*This project was developed for analytical and educational purposes using historical lending data.*
