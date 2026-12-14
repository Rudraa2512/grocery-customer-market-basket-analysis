# Grocery Customer Behaviour & Market Basket Analysis

**MySQL | SQL | Microsoft Excel | Customer Analytics | Quick Commerce**

## Project Overview

Customer retention and repeat purchases are critical drivers of growth for quick-commerce platforms such as Blinkit, Zepto and Swiggy Instamart.

This project investigates grocery purchasing behaviour using the Instacart Market Basket dataset to understand customer shopping frequency, product preferences, reordering patterns and frequently purchased product combinations.

The objective is to translate large-scale transactional data into actionable business recommendations for customer retention, cross-selling, personalised recommendations and inventory optimisation.

## Dataset Overview

| Metric | Dataset Size (Approx.) |
|---|---:|
| Total Orders | 3.4 Million |
| Order Line Items | 33.8 Million |
| Unique Customers | 206,000 |
| Products | 49,688 |
| Departments | 21 |
| Aisles | 134 |

**Data Source:** [Instacart Market Basket Analysis – Kaggle](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis)

## Business Questions

- How frequently do customers place grocery orders?
- Which customer segments contribute the most to order volume?
- Which products and departments have the highest reorder rates?
- What are the peak shopping hours?
- Which products are frequently purchased together?
- How does cart position influence reorder behaviour?
- How can customer purchasing patterns improve retention and cross-selling strategies?

## Key Performance Indicators

| KPI | Purpose |
|---|---|
| Total Orders | Measure overall order volume |
| Unique Customers | Measure customer base |
| Reorder Rate | Understand repeat purchasing behaviour |
| Average Basket Size | Measure items purchased per order |
| Average Reorder Interval | Understand shopping frequency |
| Product Penetration | Measure product popularity |
| Support | Measure frequency of product combinations |
| Confidence | Measure conditional purchase probability |
| Lift | Identify strength of product associations |

## Reference Analysis and Benchmark Findings

The following benchmarks are reported by the original reference project using the same Instacart dataset. Independent reproduction and validation are part of this project's implementation.

### 1. Customer Reordering Behaviour

- Approximately 59% of purchased items are repeat purchases.
- The average grocery basket contains approximately 10 items.
- Seven days is the most common interval between consecutive orders.
- Weekly and fortnightly shopping patterns indicate recurring grocery requirements.

### 2. Customer Segmentation

Customers are segmented according to their average shopping frequency.

| Customer Segment | Customer Share | Order Contribution | Reorder Rate |
|---|---:|---:|---:|
| Weekly Shoppers | 12.4% | 29.6% | 58% |
| Fortnightly Shoppers | 34.0% | 41.6% | 51% |
| Three-Week Shoppers | 30.8% | 19.9% | 40% |
| Monthly or Less | 22.8% | 8.8% | 32% |

**Business Insight:** Frequent shoppers contribute a disproportionately high share of total orders, highlighting the importance of customer retention and purchase-frequency improvement.

### 3. Department-Level Performance

| Department | Share of Items | Reorder Rate |
|---|---:|---:|
| Produce | 29.2% | 65% |
| Dairy & Eggs | 16.7% | 67% |
| Snacks | 8.9% | 57% |
| Beverages | 8.3% | 65% |
| Frozen | 6.9% | 54% |
| Pantry | 5.8% | 35% |

**Business Insight:** Fresh produce, dairy and beverages demonstrate strong repeat purchasing behaviour, making them important categories for inventory availability and customer retention.

### 4. Product Demand and Inventory Optimisation

The reference analysis reports that:

- Approximately 790 products contribute 50% of total item volume.
- Approximately 4,558 products contribute 80% of total item volume.
- Bananas are among the most frequently purchased products, with approximately 491,000 purchases and an 84.5% reorder rate.

These patterns provide a basis for ABC inventory classification and demand-based assortment prioritisation.

### 5. Market Basket Analysis

Market basket analysis identifies relationships between products purchased within the same transaction.

| Product A | Product B | Orders Together | Lift |
|---|---|---:|---:|
| Sparkling Lemon Water | Lime Sparkling Water | 8,874 | 17.9 |
| Lime Sparkling Water | Sparkling Water Grapefruit | 13,789 | 12.0 |
| Jalapeno Peppers | Bunched Cilantro | 6,034 | 9.6 |
| Orange Bell Pepper | Red Peppers | 5,529 | 7.7 |
| Organic Garlic | Organic Ginger Root | 11,236 | 6.1 |

Product combinations with high lift values can support cross-selling, personalised recommendations and product bundling.

### 6. Customer Shopping Patterns

The reference results indicate:

- Higher purchasing activity between 9 AM and 4 PM.
- Organic products exhibit higher reorder rates than non-organic products.
- Products added earlier to the shopping cart have higher reorder rates.

These relationships can help identify opportunities for personalised product placement and reorder recommendations.

## Analytical Methodology

### Data Preparation

- Import transactional CSV files into MySQL.
- Perform data quality checks and duplicate identification.
- Handle missing values and validate table relationships.
- Create indexes to improve query performance.

### Exploratory Data Analysis

- Order volume and customer distribution.
- Shopping frequency and reorder intervals.
- Product and department-level performance.
- Hourly and day-of-week demand patterns.
- Basket size distribution.

### Customer Segmentation

- Calculate average customer purchase intervals.
- Classify customers according to shopping frequency.
- Compare order contribution and reorder behaviour across segments.

### Market Basket Analysis

- Identify products appearing together in transactions.
- Calculate support, confidence and lift.
- Rank product combinations according to association strength.
- Identify cross-selling and bundling opportunities.

### Data Visualisation

Microsoft Excel will be used to present aggregated SQL outputs through pivot tables, charts and an analytical dashboard.

## SQL Techniques

- INNER JOIN and LEFT JOIN
- GROUP BY and aggregate functions
- Common Table Expressions (CTEs)
- Window functions
- ROW_NUMBER() and RANK()
- CASE statements
- Subqueries
- Self-joins
- Indexing and query optimisation

## Business Recommendations

### Customer Retention

Target customers with fortnightly and three-week purchasing cycles through personalised reminders and relevant offers.

### Cross-Selling

Recommend complementary products based on historical product associations and market basket analysis.

### Product Bundling

Identify frequently purchased combinations to design grocery bundles and promotional offers.

### Inventory Optimisation

Prioritise the availability of high-demand and frequently reordered products to minimise stockouts.

### Personalised Shopping Experience

Use customer purchase history to support personalised recommendations, repeat-order shortcuts and relevant product placement.

### Demand Planning

Use hourly and day-of-week purchasing patterns to support staffing and inventory replenishment decisions.

## Planned Repository Structure

| File / Folder | Description |
|---|---|
| schema.sql | Database creation and table definitions |
| data_validation.sql | Data quality and validation queries |
| analysis.sql | Exploratory data analysis |
| customer_segmentation.sql | Customer behaviour analysis |
| market_basket.sql | Product association analysis |
| dashboard.xlsx | Excel dashboard and visualisations |
| screenshots/ | SQL outputs and dashboard screenshots |
| project_report.pdf | Findings and business recommendations |
| README.md | Project documentation |

## Tools and Technologies

| Technology | Application |
|---|---|
| MySQL | Database management |
| SQL | Data extraction, transformation and analysis |
| MySQL Workbench | Query development and execution |
| Microsoft Excel | Visualisation and reporting |
| GitHub | Version control and project documentation |

## Dataset Limitations

- The dataset does not contain product prices or revenue information.
- Customers with fewer than four orders are not represented.
- Reorder intervals are capped at 30 days.
- The dataset represents historical US grocery purchasing behaviour rather than current Indian quick-commerce transactions.
- Product associations indicate purchasing relationships, not necessarily causation.

## Reference

This project is inspired by [Grocery Reorder Analysis by Koushik Maity](https://github.com/koushikxy/grocery-reorder-analysis), using the publicly available Instacart Market Basket dataset.

## Project Status

- [x] Business problem identification
- [x] Dataset selection
- [x] Analytical framework design
- [ ] Database implementation
- [ ] SQL analysis and independent benchmark validation
- [ ] Customer segmentation
- [ ] Market basket analysis
- [ ] Excel dashboard
- [ ] Final report

## Author

**Rudraa Dadhich**

[GitHub Profile](https://github.com/Rudraa2512)
