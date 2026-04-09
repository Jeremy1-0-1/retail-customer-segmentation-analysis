📊 How Retail Data Revealed the Customer Segments and Product Choices Driving Revenue

⸻

🧠 Project Overview

This project analyzes retail transaction data to uncover which customer segments and product preferences drive the majority of revenue.

The analysis focuses on identifying high-value customers and their purchasing behavior, particularly how product characteristics such as pack size influence sales performance.

This project is based on a simulated retail dataset provided through the Quantium Analytics Virtual Experience (Forage).

⸻

###📸 Dashboard Preview
![Dashboard Screenshot](dashboard_preview.png)

--------------

🎯 Problem Statement

The objective of this analysis was to answer:

Which customer segments contribute the most to revenue, and how do their purchasing behaviors—especially pack size preferences—differ?

Additionally:

How can these insights inform targeted marketing, pricing, and inventory decisions?

⸻

📂 Dataset Overview

The dataset combines transaction-level and customer-level data, including:
	•	Transaction details: DATE, TXN_ID, STORE_NBR
	•	Customer identifier: LYLTY_CARD_NBR
	•	Product attributes: PROD_NAME, PACK_SIZE, PROD_QTY
	•	Sales metric: TOT_SALES
	•	Segmentation: LIFESTAGE, PREMIUM_CUSTOMER

📌 Dataset Note

A representative sample dataset is included in this repository due to file size limitations.

All analysis and insights presented in this project were derived from the full dataset, while the sample is provided for structural reference and reproducibility.

⸻

🧹 Data Preparation

Data Integration
	•	Merged transaction and customer datasets using LYLTY_CARD_NBR
	•	Ensured consistent mapping between customer segments and transactions

⸻

Data Cleaning
	•	Removed duplicate transactions
	•	Standardized categorical fields (Lifestage, Customer Type)
	•	Validated and structured pack size data from product information

⸻

🔍 Exploratory Analysis (Excel)

Initial analysis was conducted on the full dataset using Excel Pivot Tables to validate patterns before dashboard development.

⸻

Segment-Level Revenue Analysis
	•	Compared total sales across customer segments

👉 Finding:
Mainstream customers contribute the highest share of total revenue.

⸻

Customer Value Analysis
	•	Evaluated revenue contribution by lifestage

👉 Finding:
Older Singles/Couples and Retirees are the most valuable customer groups.

⸻

Product & Pack Size Analysis
	•	Analyzed revenue by pack size
	•	Compared performance across segments

👉 Finding:
Mid-sized pack sizes (150g–175g) consistently generate the highest revenue.

⸻

Behavioral Comparison
	•	Cross-analyzed customer segments with product preferences

👉 Finding:
Customer segments exhibit distinct purchasing behaviors, indicating opportunities for targeted strategies.

⸻

📊 Power BI Dashboard Development

A one-page executive dashboard was developed to communicate insights clearly to stakeholders.

⸻

🧮 Key Metrics (DAX)
	•	Total Sales
	•	Total Customers
	•	Total Transactions
	•	Average Spend per Customer
	•	Average Transaction Value

⸻

📊 Dashboard Focus Areas

1. Customer Insights
	•	Sales by Premium Customer Segment
	•	Revenue by Lifestage

⸻

2. Product Insights
	•	Top Pack Sizes by Revenue
	•	Pack Size Preference by Segment

⸻

3. Behavioral Insights
	•	Sales Trend Over Time

⸻

🔍 Key Insights
	•	Revenue is heavily concentrated in the Mainstream customer segment
	•	Older customer groups contribute the highest overall value
	•	Mid-sized pack sizes (150g–175g) dominate product performance
	•	Customer segments show distinct purchasing patterns, enabling targeted strategies
	•	Sales trends indicate stable demand with minimal seasonality

⸻

💡 Business Recommendations
	•	Target high-value older customer segments with tailored campaigns
	•	Introduce premium upselling strategies within the Mainstream segment
	•	Optimize inventory around high-performing pack sizes
	•	Implement segment-specific marketing strategies

⸻

🛠 Tools Used
	•	Excel
	•	Data cleaning
	•	Pivot-based exploratory analysis
	•	Power BI
	•	Data modeling
	•	DAX measures
	•	Dashboard development

⸻

📌 Conclusion

This project demonstrates how transactional data can be transformed into actionable business insights, highlighting the importance of combining data analysis with storytelling to support decision-making.

⸻

👤 Author

A.Jeremiah Martins ||
Data Analyst
