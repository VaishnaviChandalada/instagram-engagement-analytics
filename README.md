# 📸 Instagram Engagement Analytics

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Regression-orange)
![License](https://img.shields.io/badge/License-MIT-green)

An end-to-end marketing analytics project analyzing **19,681 Instagram posts** to identify the factors influencing user engagement. The project combines data cleaning, feature engineering, exploratory data analysis, statistical modeling, and multiple linear regression to uncover actionable insights for content creators and digital marketers.

---

## ⭐ Project Highlights

- 📊 Analyzed **19,681 Instagram posts**
- 🧹 Performed extensive data cleaning and preprocessing
- ⚙️ Engineered multiple text-based and time-based features
- 📈 Conducted exploratory data analysis and visualization
- 📉 Built Multiple Linear Regression (OLS) models for Likes and Comments
- 📋 Evaluated multicollinearity using Variance Inflation Factor (VIF)
- 💼 Generated actionable recommendations for improving Instagram engagement

---

## 💼 Skills Demonstrated

- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Multiple Linear Regression
- Regression Diagnostics
- Multicollinearity Analysis (VIF)
- Data Visualization
- Marketing Analytics
- Business Analytics

---

## 🤝 Project Information

This project was completed as part of the **MKT 568 – Marketing Analytics** course at **Worcester Polytechnic Institute**.

While the project was submitted as a team assignment, this repository documents **my implementation and primary contributions**, including data preprocessing, feature engineering, exploratory data analysis, regression modeling, statistical analysis, visualization, and project documentation.

---

# 📌 Project Overview

Instagram engagement plays an important role in increasing audience reach, improving visibility, and supporting business growth.

This project investigates the factors influencing Instagram engagement by modeling both **Likes** and **Comments** using Multiple Linear Regression. The analysis identifies statistically significant drivers of engagement and provides practical recommendations for creators and marketing professionals.

---

## 🎯 Objectives

- Analyze the factors influencing Instagram engagement
- Clean and preprocess social media data
- Engineer new features from captions and posting behavior
- Build regression models for Likes and Comments
- Evaluate significant engagement drivers
- Provide data-driven marketing recommendations

---

# 📊 Dataset

The project analyzes an Instagram engagement dataset containing **19,681 Instagram posts**.

After preprocessing and cleaning, **11,149 observations** were used for regression analysis.

| Attribute | Details |
|-----------|----------|
| Platform | Instagram |
| Original Records | 19,681 Posts |
| Final Dataset Used | 11,149 Posts |
| Original Variables | 12 |
| Engineered Features | 10+ |

### Key Variables

- Followers
- Following
- Likes
- Comments
- Number of Tags
- Number of Mentions
- Users in Photo
- Caption Length
- Number of Emojis
- Number of Question Marks
- Posting Month
- Day of Week
- Time of Day
- Post Type

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- SciPy
- Scikit-learn
- Jupyter Notebook

---

# 🔄 Project Workflow

```text
Instagram Dataset
        │
        ▼
Data Cleaning
        │
        ▼
Missing Value Handling
        │
        ▼
Winsorization
        │
        ▼
Feature Engineering
        │
        ▼
Dummy Variable Encoding
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Regression Diagnostics (VIF)
        │
        ▼
Multiple Linear Regression
        │
        ▼
Business Recommendations
```

---

# ⚙️ Data Preprocessing

The dataset underwent several preprocessing steps before model development.

### Data Cleaning

- Removed records with missing captions
- Filled missing hashtag values
- Converted variables to appropriate numeric types
- Removed invalid observations

### Outlier Treatment

- Winsorized extreme values using the **1st and 99th percentiles** for key numerical variables

### Feature Engineering

Created several new variables including:

- Caption Length
- Number of Emojis
- Number of Question Marks
- Posting Month
- Day of Week
- Time of Day

### Encoding

- Applied one-hot encoding to categorical variables for regression modeling.

---

# 📈 Exploratory Data Analysis

The project explored relationships between engagement metrics and several post characteristics.

Scatterplots and summary statistics were used to analyze relationships between:

- Followers vs Likes
- Followers vs Comments
- Following vs Engagement
- Caption Length vs Engagement
- Users in Photo vs Engagement
- Number of Emojis vs Engagement
- Number of Mentions vs Engagement

These analyses provided insights before developing the regression models.

---

# 📉 Regression Diagnostics

Prior to model development:

- Checked multicollinearity using **Variance Inflation Factor (VIF)**
- Standardized predictors for coefficient comparison
- Evaluated regression assumptions
- Exported regression coefficients and APA-style summary tables

---

# 🤖 Regression Modeling

Two Multiple Linear Regression models were developed.

| Model | Dependent Variable |
|---------|-------------------|
| Model 1 | Likes |
| Model 2 | Comments |

The models evaluated:

- Statistical significance
- Regression coefficients
- Standardized Beta coefficients
- Predictor importance
- Model diagnostics

---

# 📊 Model Performance

| Model | R² |
|---------|----:|
| Likes Regression | **0.554** |
| Comments Regression | **0.150** |

The Likes model explained approximately **55%** of the variation in engagement, while the Comments model explained **15%**, reflecting the more variable nature of commenting behavior.

---

# 💡 Key Findings

The analysis identified several important drivers of Instagram engagement.

- Larger follower counts significantly increase Likes and Comments.
- Caption characteristics influence engagement.
- Posts featuring people generally perform better.
- Posting time contributes to engagement performance.
- Different content characteristics influence Likes and Comments differently.

---

# 🚀 Future Improvements

- Develop an interactive Streamlit dashboard
- Compare additional machine learning algorithms
- Perform sentiment analysis on captions
- Predict engagement before publishing content
- Incorporate computer vision features from post images

---

# 📂 Repository Structure

```text
instagram-engagement-analytics/
│
├── Instagram_Engagement_Analytics.ipynb
├── README.md
├── LICENSE
└── .gitignore
```
```

# 👩‍💻 Author

**Vaishnavi Chandalada**

MBA Business Analytics  
Worcester Polytechnic Institute

- LinkedIn: https://www.linkedin.com/in/vaishnavi-chandalada-1abab0222/
- GitHub: https://github.com/VaishnaviChandalada
