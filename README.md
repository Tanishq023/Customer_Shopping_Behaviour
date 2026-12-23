# Customer_Shopping_Behaviour


A complete walk-through of how retail customers shop, starting with raw data preparation, moving to SQL-driven business analysis and ending with an interactive Power BI dashboard. The aim is to help a retailer spot trends, engage customers better and sharpen its marketing and product decisions.

## The Problem
A retailer has noticed that buying habits are changing across demographics, product categories and sales channels, and wants to make sense of them. The central question is:

> How can consumer shopping data be used to uncover trends, strengthen customer engagement and improve marketing and product strategy?

## About the Data
- **Size:** 3,900 transactions across 18 columns
- **Customer details:** age, gender, location and subscription status
- **Purchase details:** item, category, amount, season, size and colour
- **Shopping behaviour:** discounts, promo codes, past purchases, buying frequency, review rating and shipping type
- **Data gaps:** 37 review ratings were missing and were filled using the median of the matching category

## How the Project Works

### 1. Preparing the Data (Python)
- Read the dataset with pandas and inspected it using `df.info()` and `df.describe()`
- Filled missing `Review Rating` values with each product category's median
- Renamed columns to a consistent snake_case format
- Created two new features: `age_group` (age bands) and `purchase_frequency_days`
- Compared `discount_applied` with `promo_code_used`, found them redundant and removed the latter
- Moved the cleaned data into PostgreSQL for querying

### 2. Asking Business Questions (PostgreSQL)
- How does revenue differ by gender?
- Which customers used a discount but still spent heavily?
- Which five products have the highest average review rating?
- How do purchase amounts compare across shipping types?
- Do subscribers spend or contribute more than non-subscribers?
- Which products depend most on discounts?
- How are customers split into New, Returning and Loyal segments?
- What are the three leading products in each category?
- Are repeat buyers more likely to subscribe?
- How much revenue does each age group bring in?

### 3. Building the Dashboard (Power BI)
The dashboard can be filtered by subscription status, gender, category and shipping type. It shows:
- Headline figures: number of customers, average purchase amount and average review rating
- Revenue and sales split by category and age group
- A donut chart of the subscriber share

## What the Data Shows
- **Loyalty:** loyal customers form the biggest segment (3,116 of 3,900), while only 83 are new.
- **Gender:** men generated far more revenue (about $157.9K) than women (about $75.2K).
- **Subscriptions:** non-subscribers account for much more total revenue (about $170K) than subscribers (about $62.6K), although average spend is similar.
- **Discounts:** Hats, Sneakers, Coats, Sweaters and Pants are bought on discount nearly half the time.
- **Age:** Young Adults contribute the most revenue, though the groups are fairly close.
- **Shipping:** Express users spend a little more on average than Standard users.

## Suggested Actions
- Grow subscriptions by advertising perks reserved for subscribers
- Introduce loyalty programmes that move returning buyers into the loyal segment
- Revisit the discount policy to balance sales growth against margins
- Put highly rated and best-selling products at the centre of campaigns
- Focus marketing on high-revenue age groups and express-shipping customers

## Tools Used
| Stage | Tool |
|---|---|
| Cleaning and feature engineering | Python (pandas) |
| Structured analysis | SQL (PostgreSQL) |
| Visualisation | Power BI |

## Folder Layout
```
├── data/         # Raw and cleaned datasets
├── notebooks/    # Python cleaning and EDA scripts
├── sql/          # Business analysis queries
├── dashboard/    # Power BI file (.pbix)
├── report/       # Full project report
└── README.md
```

## Running the Project
1. Clone this repository.
2. Install the required libraries: `pip install pandas psycopg2`
3. Run the Python cleaning script to produce the cleaned dataset.
4. Load that dataset into PostgreSQL and execute the scripts in `sql/`.
5. Open the `.pbix` file in Power BI to explore the dashboard.
