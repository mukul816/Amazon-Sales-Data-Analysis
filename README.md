# Amazon-Sales-Data-Analysis
# Amazon Sales Data Analysis and Machine Learning Project

## Project Overview

This project focuses on analyzing the Amazon Sales Dataset using Python, Data Analysis, Data Visualization, Feature Engineering, and Machine Learning techniques.

The main objective of this project is to extract meaningful business insights related to:

* Customer behavior
* Product pricing
* Discount strategies
* Product ratings
* Customer engagement

The project also includes a Machine Learning Regression Model to predict product ratings based on pricing and discount-related features.

---

# Dataset Information

* Dataset Name: Amazon Sales Dataset
* Source: Kaggle
* File Used: `amazon.csv`

The dataset contains information related to:

* Product names
* Categories
* Actual prices
* Discounted prices
* Discount percentages
* Product ratings
* Rating counts
* Product reviews

---

# Technologies and Libraries Used

## Programming Language

* Python

## Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# Project Workflow

## 1. Data Understanding

* Loaded the dataset
* Explored dataset structure
* Checked data types
* Identified missing values and duplicate records

---

## 2. Data Cleaning

Performed preprocessing tasks such as:

* Removing duplicates
* Handling missing values
* Converting columns into proper numerical format
* Cleaning currency and percentage symbols

---

## 3. Exploratory Data Analysis (EDA)

Performed analysis to identify:

* Popular product categories
* Rating distributions
* Discount trends
* Customer engagement patterns
* Relationships between numerical variables

---

## 4. Data Visualization

Created multiple visualizations including:

* Bar Charts
* Histograms
* Scatter Plots
* Boxplots
* Heatmaps
* Pairplots

These visualizations helped uncover trends and patterns within the dataset.

---

# Feature Engineering

Created new features such as:

* Savings Amount
* Price Categories
* Discount Categories
* Review Categories

Important feature relationship:

Savings = Actual\ Price - Discounted\ Price

---

# Machine Learning Model

A Linear Regression model was built to predict product ratings using:

* Actual Price
* Discounted Price
* Discount Percentage
* Rating Count
* Savings

Regression relationship:

Rating = \beta_0 + \beta_1(Price) + \beta_2(Discount) + \beta_3(Reviews) + \epsilon

---

# Model Evaluation Metrics

The model was evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

---

# Key Insights from the Analysis

## Customer Rating Insights

* Most products have ratings between 4 and 5.
* Overall customer satisfaction is high.

---

## Pricing Insights

* Actual price and discounted price show a strong positive relationship.
* Expensive products generally remain expensive even after discounts.

Relationship observed:

Discounted\ Price \propto Actual\ Price

---

## Discount Insights

* Most products provide moderate discounts.
* Extremely high discounts are less common.

---

## Product Popularity Insights

* A few products receive significantly higher review counts.
* Customer engagement is concentrated around popular products.

---

## Category Insights

* Electronics and accessories dominate the dataset.
* Some categories consistently achieve better ratings.

---

## Machine Learning Insights

* Pricing and discount variables alone are not strong predictors of customer ratings.
* Customer ratings are influenced by additional factors such as:

  * Product quality
  * Brand reputation
  * Customer experience

---

# Conclusion

This project demonstrates an end-to-end Data Analytics and Machine Learning workflow using an e-commerce dataset.

The analysis successfully transformed raw Amazon sales data into meaningful business insights related to:

* Customer behavior
* Pricing strategies
* Discount effectiveness
* Product performance

The project also highlights how Machine Learning can be applied to predict customer ratings and support data-driven business decisions.

---

# Future Improvements

Future enhancements for this project may include:

* Recommendation System
* Sentiment Analysis on Reviews
* Advanced Machine Learning Models
* Interactive Dashboard using Power BI or Tableau
* Deployment using Streamlit or Flask

---

# Author

Mukul 
