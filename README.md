☕ Coffee Sales Customer Segmentation (Rule-Based Analysis)
📌 Project Overview
This project focuses on customer segmentation using rule-based analysis on a coffee sales dataset.
Instead of using Machine Learning models, customers are segmented based on spending behavior and purchase frequency, mimicking how clustering works conceptually.
The goal is to understand customer value, identify high-value and low-value segments, and derive actionable business insights.

🎯 Objectives
Analyze coffee sales data to understand customer purchasing behavior
Segment customers based on:
Total spending
Purchase frequency
Visualize differences between customer segments
Provide business recommendations for retention and promotions

📂 Dataset Description
The dataset contains transactional coffee sales data with the following key features:
Time – Timestamp of the transaction
hour_of_day – Hour extracted from time
cash_type – Payment method (cash/card)
money – Transaction amount
coffee_name – Type of coffee purchased
Time_of_Day – Morning / Afternoon / Night
Weekday – Day of the week
Month_name – Month of purchase

⚠️ Note:
The dataset does not contain a unique customer identifier.
To handle this, a pseudo customer ID was created using transactional attributes such as payment type, time of day, weekday, and hour.
This allows behavioral segmentation, which is common in real-world exploratory analysis.

🛠️ Tools & Libraries Used
Python
Pandas
Matplotlib

🔍 Methodology
1️⃣ Data Cleaning & Preprocessing
Converted Time column to datetime format
Extracted hour from timestamp
Created pseudo customer_id
Checked for missing or inconsistent values

2️⃣ Feature Engineering
For each customer:
Total Spending → Sum of transaction amounts
Purchase Frequency → Count of transactions

3️⃣ Rule-Based Customer Segmentation
Customers were divided into three segments using percentile thresholds:
High Value Customers
High spending
High purchase frequency
Mid Value Customers
Moderate spending and frequency
Low Value Customers
Low spending
Low purchase frequency
This approach simulates the logic used in clustering algorithms like K-Means, without applying ML.

📊 Visualizations
The following visualizations were created:
Customer segment distribution
Spending vs purchase frequency scatter plot
Average spending per segment
Average purchase frequency per segment
These plots help compare customer behavior across segments.

💡 Business Insights
High Value Customers
Most profitable segment
Should be targeted with loyalty programs and personalized offers
Low Value Customers
Low engagement and spending
Can be encouraged through discounts and promotions
Mid Value Customers
Potential to convert into high-value customers
Best targets for upselling strategies

🚀 Why This Project Matters
Demonstrates strong EDA and analytical thinking
Shows understanding of customer behavior analysis
Builds a solid foundation for future ML clustering models
Reflects real-world scenarios where customer IDs are missing

📌 Future Improvements
Apply K-Means clustering for automated segmentation
Add geographic information if available
Analyze customer lifetime value (CLV)
Build a dashboard using Power BI / Tableau