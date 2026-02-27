🛒 Customer Shopping Behavior Analysis: End-to-End Data Pipeline
📋 Overview
This project is an end-to-end data analytics pipeline designed to uncover actionable business insights into customer purchasing habits. By extracting, cleaning, and analyzing a dataset of 3,900 customer transactions, this project identifies key revenue drivers, demographic trends, and subscription opportunities. The final output includes a fully interactive Power BI dashboard and a comprehensive business report.

📊 Dataset
Source: customer_shopping_behavior.csv

Size: 3,900 rows, 18 attributes.

Key Metrics: Customer demographics (Age, Gender, Location), Transaction details (Category, Purchase Amount, Discount Applied), and Engagement metrics (Review Rating, Subscription Status, Previous Purchases).

🛠️ Tools & Technologies Used
Python (Pandas, SQLAlchemy): For Exploratory Data Analysis (EDA), data cleaning, feature engineering, and database connection.

PostgreSQL: For data storage, advanced querying, and business logic exploration.

Power BI: For building an interactive, user-friendly business intelligence dashboard.

Gamma: For generating the final project presentation (PPT).

⚙️ Project Steps
1. Data Cleaning & EDA (Python)
Imported raw CSV data using pandas.

Standardized column names for SQL compatibility.

Handled missing values (e.g., imputing missing review_rating data using the median score of respective product categories).

Engineered new features to enhance analysis, such as segmenting continuous age data into categorical age_group tiers (Young Adult, Adult, Middle-aged, Senior).

2. Database Integration (SQLAlchemy)
Established a secure local connection and pushed the cleaned DataFrame directly into a PostgreSQL database table (customer) for robust querying.

3. Data Analysis (SQL)
Executed advanced SQL queries to extract business intelligence.

Utilized Common Table Expressions (CTEs) and CASE statements to segment users into 'New', 'Returning', and 'Loyal' cohorts.

Deployed Window Functions (ROW_NUMBER() OVER) to rank top-performing products within specific categories.

Analyzed complex behavioral metrics, such as evaluating the relationship between repeat buyers and subscription rates.

4. Data Visualization (Power BI)
Connected Power BI directly to the PostgreSQL database.

Built a dynamic dashboard featuring interactive slicers (Subscription Status, Gender, Category) and KPI cards tracking total customers, average spend, and average ratings.

5. Reporting
Synthesized findings into a professional business report and presentation deck outlining strategic recommendations for inventory management and targeted marketing.

📈 Dashboard
The Power BI dashboard allows stakeholders to slice data globally to uncover micro-trends.

(Note: Be sure to upload your dashboard screenshot to your GitHub repo and link it here!)

💡 Key Results & Business Insights
Subscription Opportunity: 73% of the customer base does not have an active subscription, representing a massive untapped market for recurring revenue campaigns.

Category Dominance: "Clothing" is the highest-performing product category in both sales volume and total revenue.

Demographic Targeting: The "Young Adult" and "Middle-aged" demographics drive the majority of overall revenue, indicating strong product-market fit.

🚀 How to Run This Project
Clone the repository:

Bash
git clone https://github.com/yourusername/customer-shopping-analysis.git
Set up the Environment:
Ensure you have Python installed, create a virtual environment, and install dependencies:

Bash
pip install pandas psycopg2-binary sqlalchemy ipykernel
Run the ETL Pipeline:
Open and execute all cells in Data_Analytics_Portfolio_Project.ipynb to clean the data and load it into your local PostgreSQL instance. (Be sure to update the database connection string with your local credentials).

Explore the Data:
Open pgAdmin and execute the queries found in customer_queries.sql to view the analysis.

View the Dashboard:
Open the included .pbix file in Power BI Desktop to interact with the visualizations.
