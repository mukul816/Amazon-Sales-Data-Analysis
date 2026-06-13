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

##  Exploratory Data Analysis (EDA) Insights

### Product Category Analysis

* USB Cables emerged as the most common product category with over 200 products.
* Electronics and accessories dominate the Amazon marketplace, indicating strong consumer demand in these segments.
* A small number of categories contribute a large share of total products listed.

### Customer Rating Analysis

* Most products have ratings between 4.0 and 4.5 stars.
* Very few products received ratings below 3.5 stars.
* Overall customer satisfaction across the dataset is highly positive.

### Pricing Analysis

* A strong positive relationship exists between actual price and discounted price.
* Premium products maintain higher discounted prices despite large discounts.
* The dataset contains both budget-friendly and premium product segments.

### Discount Analysis

* Most products offer discounts ranging from 40% to 80%.
* Several products provide discounts exceeding 90%.
* Electronic accessories tend to receive the highest discount percentages.

### Reviews and Customer Engagement

* Products with the highest review counts indicate strong customer trust and market presence.
* Amazon Basics products received some of the highest customer engagement levels.
* Review counts vary significantly across product categories.

### Correlation Analysis

* Actual Price and Discounted Price show the strongest positive correlation.
* Product ratings have a weak relationship with pricing and discount variables.
* Customer satisfaction appears to be influenced more by product quality than pricing strategies.

---

##  Feature Engineering Insights

### Savings Analysis

* Calculated customer savings using the difference between actual and discounted prices.
* High-value products generated the largest absolute savings.
* Savings metrics provided deeper insights into promotional effectiveness.

### Price Segmentation

* Products were categorized into Low, Medium, High, and Premium price segments.
* The majority of products belong to the Medium Price category.
* Premium products represent a smaller but valuable market segment.

### Rating Segmentation

* Most products were classified as Excellent or Good based on customer ratings.
* Very few products fell into Average or Poor rating categories.
* The marketplace demonstrates strong overall product performance.

### Review Segmentation

* Most products received medium to high customer engagement.
* Only a small percentage of products achieved very high review volumes.

---

##  Visualization Insights

### Category Distribution

* Product inventory is concentrated in a limited number of high-demand categories.
* Electronic accessories account for a significant share of total listings.

### Rating Distribution

* Customer ratings are heavily concentrated above 4 stars.
* Rating consistency indicates strong product quality across the platform.

### Price Distribution

* Product prices are right-skewed with a few high-priced outliers.
* Most products are positioned within affordable and mid-range price segments.

### Discount Distribution

* Discounts are widely used as a marketing strategy across product categories.
* High-discount products form a significant portion of the marketplace.

---

##  Machine Learning Insights

### Rating Prediction Model

* Built a machine learning model to predict product ratings using pricing and review-related features.
* Evaluated model performance using MAE, RMSE, MSE, and R² Score.

### Key Findings

* Pricing variables explain only a small portion of rating variation.
* Product ratings are influenced by factors beyond price and discounts.
* Customer experience, product quality, and brand reputation likely play a more significant role in determining ratings.

### Feature Importance

* Savings amount and rating count were among the most influential features.
* Actual price and discounted price had comparatively lower predictive power.

---

##  Business Recommendations

* Focus marketing efforts on high-performing electronics and accessories categories.
* Maintain competitive discount strategies while prioritizing product quality.
* Encourage customer reviews to improve product visibility and credibility.
* Use category-level insights to optimize inventory and promotional planning.
* Incorporate customer sentiment and brand-related features in future predictive models.

---

##  Conclusion

This project demonstrates a complete data analytics workflow, including data cleaning, exploratory data analysis, feature engineering, visualization, and machine learning. The analysis reveals that while discounts and pricing strategies influence purchasing behavior, customer ratings are driven more by product quality and overall user experience. These insights can help businesses optimize pricing, inventory management, and customer engagement strategies.


# Author

Mukul 
