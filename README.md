# zameen-eda-project
EDA Portfolio Project for Atomcamp

Real Estate Market Insights: An Exploratory Analysis of Zameen.com Listings in Pakistan
Project Objective:
To extract actionable insights from property listings on Zameen.com -such as pricing trends, neighborhood comparisons, and listing quality -that can help real estate investors make informed decisions.
Deliverables:
1. A Colab/ Jupyter Notebook with end-to-end analysis
2. A GitHub repository with code, README, and insights summary ( this is optional)
3. An executive report or PDF summarizing key fi ndings and visualizations
Rubric:
Code with comments: 50
Report: 50
Dataset Description:
From your fi le, we have the following features:
Dataset link
● Listing titles, location (city, area)
● Price Mahnoor Salman | EDA Project
● Property type
● Area
● Number of beds/baths
● Date of posting
● Description text
Project Sections
1. Problem Statement
● Defi ne the business question: What drives property prices in Pakistan?
2. Data Understanding & Preprocessing
● Use: pandas, numpy
● Tasks:
○ View basic info
○ Handle duplicates
○ Clean messy columns (e.g., remove commas, PKR symbols)
○ Convert area units (marla/kanal/sqft → uniform sqft), if required
3. Missing Values Treatment
● Tasks:
○ Identify missing values using .isnull().sum() Mahnoor Salman | EDA Project
○ Impute with mode/mean/forward-fi ll for categorical/numerical
○ Justify treatment
4. Data Cleaning & Consistency
● Use: FuzzyWuzzy, custom functions
● Tasks:
○ Standardize city names using Fuzzy Matching
○ Detect and correct inconsistent property types
○ Remove outliers using IQR/Z-score
5. Feature Engineering
● Create new features to drive more insightful analysis
6. Univariate & Bivariate Analysis
● Use: matplotlib, seaborn, visualization library
● Tasks:
○ Plot distributions of prices, area
○ Correlation heatmap
○ Violin plots / box plots to compare prices by city, property type, bedrooms
7. Insights & Recommendations Mahnoor Salman | EDA Project
● Use: domain logic + stats
9. Conclusion & Next Steps
● Summary of learnings
● Suggestions for stakeholders (investors)
Gi
