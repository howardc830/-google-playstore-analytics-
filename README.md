# -google-playstore-analytics-

## Overview
Using the Google Play Store Apps dataset from Kaggle, I analyzed 10,841 apps 
across 33 categories to identify trends in ratings, installs, reviews, and pricing. The findings provide actionable insights for app developers deciding what category to build in and whether to charge for their app.

## Business Questions Answered
1. Events had the highest average rating and Dating had the lowest overall rating.
2. Game category had the most total installs, Events had the least total installs.
3. Communication category had the most reviews on average, whereas Events had the least reviews on average
4. Paid applications get slightly better ratings on average.
5. Finance category had the highest average price, whereas Libraries and Demo had the lowest average price.
   
## Tools Used
- Python (pandas, matplotlib, seaborn)
  
## Dataset
- Source: Google Play Store Dataset (Kaggle)
- Size: 10,841 apps, 13 columns
  
## Key Findings
1. The category with the highest average ratings is Events, with a 4.44/5 star rating overall. The category with the lowest average rating is Dating, with a 3.97/5 star rating.
2. The Game category is the most installed, with over 35 billon installs in this dataset. Events is the least installed category, with nearly 16 million installs.
3. Communication (2,486,148 average reviews) and Social (2,398,614 average reviews) categories dominate in average reviews. Events has the lowest average reviews, with 3,569.
4. Average rating for paid appliications is 4.27/5. Whereas the average rating for free applications is 4.19/5. A small, but notable difference.
5. The Finance category dominates with the highest average price of $7.55. Most consumer categories (Shopping, Social, Entertainment) average near $0, suggesting the market heavily favors free or low-cost apps.
   
## What I Learned
In this practice project, I learned how to create bar charts using Matplotlib and Seaborn. I learned how to create and answer good business questions based on the provided data. I also learned how to take only the columns with the data needed to answer each business question and exclude every other unneeded column. I also learned key data cleaning techniques in pandas — including boolean indexing to filter rows, string manipulation to fix messy columns like Installs and Price, and the difference between mean and median when handling outliers.
