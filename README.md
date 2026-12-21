# 📊 Consumer Shopping Behavior Analysis – Retail & Customer Insights

> Analyzing consumer purchasing patterns, customer preferences, and shopping trends to support data-driven business decisions using Python, PostgreSQL, and Power BI.

---
## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>
- <a href="#exploratory-data-analysis-eda">Exploratory Data Analysis (EDA)</a>
- <a href="#research-questions--key-findings">Research Questions & Key Findings</a>
- <a href="#dashboard">Dashboard</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>


<h2><a class="anchor" id="overview"></a>🎯 Overview</h2>

This project analyzes consumer shopping behavior to identify purchasing trends, customer preferences, and sales patterns. Using Python, PostgreSQL, and Power BI, the project delivers business insights to improve customer retention, increase revenue, and support data-driven decisions.

---

<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

This project analyzes customer shopping behavior, spending, and product preferences to identify growth opportunities and improve sales, satisfaction, and retention. This project aims to:
- Revenue Analysis: Compare sales by gender and age groups.
- Customer Spending: Analyze spending patterns and discount impact.
- Product Performance: Identify top-selling and highest-rated products.
- Subscription Analysis: Understand subscriber spending and repeat purchases.
- Shopping Patterns: Compare shipping preferences and purchase frequency.
- Customer Retention: Identify loyal customers and subscription growth opportunities.

---

<h2><a class="anchor" id="dataset"></a>📂 Dataset</h2>

| Item | Details |
|------|---------|
| **Source** | public portal |
| **Size** | 3900 rows × 18 columns |
| **Format** | .csv |

**Key columns:** 
  - Customer Details: ( Age, gender, location, subscription status.)
  - Purchase Details: (Item, category, amount, season, size, and color.)
  - Shopping Behaviour: (Discounts, promo codes, previous purchases, and purchase frequency.)
  - Customer Feedback: (Review ratings and shipping preferences.)


---

<h2><a class="anchor" id="tools--technologies"></a>🛠️ Tools & Technologies</h2>

| Purpose | Tools |
|---------|-------|
| Data loading, EDA & cleaning | Python (Pandas, NumPy, Matplotlib, Seaborn) |
| Querying | SQL – PostgreSQL / MySQL / SQL Server |
| Visualization | Power BI |
| Reporting | Word / PDF report |
| Presentation | PPT|
---

<h2><a class="anchor" id="project-structure"></a>📁 Project Structure</h2>

```
consumer-shopping-behavior-analysis/
│
├── README.md
├── data/
│    └── customer_shopping_behavior.csv
├── notebooks/
│    └── consumer_behavior_analysis.ipynb
├── sql/
│    └── business_analysis_queries.sql
├── dashboard/
│    └── consumer_behavior_dashboard.pbix
├── report/
│    └── project_report.docx
├── presentation/
│    └── project_presentation.pptx
└── images/
     └── dashboard.png     
```

<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

- Filled 37 missing values in Review Rating using:
- Median rating of each product category
- Checked for duplicate customer IDs
- Renamed columns to snake_case
- Created new columns:
  - age_group
  - purchase_frequency_days
- Dropped promo_code_used (same as discount_applied)
- Loaded cleaned data into PostgreSQL

---
<h2><a class="anchor" id="exploratory-data-analysis-eda"></a>Exploratory Data Analysis (EDA)</h2>

**Key Values Detected:**
- Purchase Amount: $20 to $100 (average $59.76)
- Review Rating: 2.5 to 5.0 (average 3.75)
- Age: 18 to 70 years (average 44)
- Previous Purchases: 1 to 50 (average 25)

**Outlier Check:**
- No outliers in age, purchase amount, review rating or previous purchases (IQR rule applied to the report's summary statistics)

**Key Patterns:**
- Male customers: 68% of all customers
- Non-subscribers: 73%
- Top category: Clothing (1,737 purchases)
- Purchases with a discount: 43%

---
<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>

- **Revenue by gender:** Men 68%, women 32%.
- **Revenue by gender:** Men 68%, women 32%.
- **Discount users spending above average:** 839 customers.
- **Top-rated product:** Gloves (3.86).
- **Shipping:** Express $60.48, Standard $58.46.
- **Subscribers vs non-subscribers:** Similar spend, about $60.
- **Most discounted product:** Hat (50%).
- **Loyal customers:** 79.9%.
- **Top sellers:** Jewelry, Blouse, Pants (171 each).
- **Repeat buyers subscribing:** Only 27.6%.
- **Top age group:** Young Adults ($62,143).

---

## 📈 Dashboard

The Power BI dashboard includes:
- KPI cards (total customer, average purchase amt, average review rating)
- Trend analysis
- Category
- Interactive filters and slicers

![Dashboard Preview](images/dashboard.png)

---

---

## ▶️ How to Run

**1. Clone the repository**
```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Run the Python analysis**
```bash
jupyter notebook notebooks/analysis.ipynb
```

**4. Run the SQL queries**
- Create a database in PostgreSQL / MySQL / SQL Server
- Import the cleaned data from `data/cleaned_data.csv`
- Execute the scripts in `sql/queries.sql`

**5. Open the dashboard**
- Open `dashboard/project.pbix` in Power BI Desktop

---

---

## 👤 Author

**[Your Name]**
📧 [your.email@example.com] | 🔗 [LinkedIn](https://linkedin.com/in/your-profile) | 💻 [GitHub](https://github.com/your-username)

