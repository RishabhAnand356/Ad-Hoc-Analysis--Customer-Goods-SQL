# 🔍 Ad-Hoc Business Insights

## Consumer Goods Analytics using SQL & PowerB

A comprehensive SQL-based business intelligence project analyzing AtliQ Hardware's performance across APAC markets, providing strategic insights for data-driven decision making through 10+ ad-hoc business queries.


## 🎯 Project Overview

This project addresses AtliQ Hardware's need for quick, data-informed decisions by providing comprehensive analysis across multiple business dimensions including customer performance, product portfolio, manufacturing costs, and sales channels.

### Business Challenge
AtliQ Hardware, a leading computer hardware producer in India with global expansion, lacked sufficient insights for strategic decision-making. The data analytics team needed to demonstrate both technical SQL skills and business acumen through ad-hoc analysis.

## 🏢 Business Context

**Company**: AtliQ Hardware (Computer Hardware Producer)  
**Market**: India + International Markets (Focus: APAC Region)  
**Analysis Period**: FY 2020 (Sep 2019 - Aug 2020) & FY 2021 (Sep 2020 - Aug 2021)  
**Objective**: Data-driven insights for business expansion and strategic planning

## 📊 Key Insights

### 🚀 Growth Metrics
- **36.33%** increase in unique products (2021 vs 2020)
- **182.26%** gross sales growth in FY 2021
- **73.2%** revenue contribution from Retailer channel
- **Q1 FY 2020** highest quarterly sales performance

### 💡 Strategic Findings
- **Top Growth Segment**: Accessories (highest product increase)
- **Optimization Opportunity**: Focus on Networking, Storage & Desktop segments
- **Peak Performance**: November 2021 (highest gross sales month)
- **Channel Strategy**: Retailer dominance over Distributor (73.2% vs 11.3%)

## 🛠️ Technologies Used

- **Database**: SQL Server / MySQL
- **Visualization**: PowerBI
- **Analysis**: SQL (Complex Queries, Joins, Aggregations)
- **Presentation**: PowerPoint, Data Storytelling


## 🔍 SQL Queries & Analysis

### 1. Market Analysis
```sql
-- Get markets where "Atliq Exclusive" operates in APAC region
SELECT DISTINCT market 
FROM dim_customer 
WHERE customer = "Atliq Exclusive" 
AND region = "APAC"
ORDER BY market;
```

### 2. Product Growth Analysis
```sql
-- Calculate percentage increase in unique products (2021 vs 2020)
WITH product_counts AS (
  SELECT 
    COUNT(DISTINCT CASE WHEN fiscal_year = 2020 THEN product_code END) AS unique_products_2020,
    COUNT(DISTINCT CASE WHEN fiscal_year = 2021 THEN product_code END) AS unique_products_2021
  FROM fact_sales_monthly
)
SELECT *,
  ROUND(((unique_products_2021 - unique_products_2020) * 100.0 / unique_products_2020), 2) AS percentage_chg
FROM product_counts;
```

### 3. Segment Performance
```sql
-- Product counts by segment (descending order)
SELECT 
  segment,
  COUNT(DISTINCT product_code) AS product_count
FROM dim_product
GROUP BY segment
ORDER BY product_count DESC;
```

*[Additional queries available in sql-queries/ folder]*

## 📈 Visualizations

### Dashboard Components
1. **Product Growth Trends**: Year-over-year comparison
2. **Channel Performance**: Revenue contribution by channel
3. **Geographic Analysis**: APAC market performance
4. **Seasonal Trends**: Monthly gross sales patterns
5. **Customer Insights**: Discount analysis and segmentation

### Key Charts
- 📊 Product portfolio growth (36.33% increase)
- 📈 Gross sales trends (182.26% YoY growth)
- 🥧 Channel contribution breakdown
- 📅 Quarterly performance analysis
- 🏆 Top 3 products by division

## 🎯 Key Findings

### Business Performance
| Metric | FY 2020 | FY 2021 | Change |
|--------|---------|---------|--------|
| Gross Sales | ₹79.5M | ₹224.4M | +182.26% |
| Unique Products | - | - | +36.33% |
| Peak Month | March | November | Seasonal Shift |

### Strategic Insights

#### 🟢 Strengths
- Strong product portfolio expansion (36.33% growth)
- Dominant retailer channel performance (73.2%)
- Consistent growth trajectory across fiscal years
- Strong presence in APAC markets

#### 🔴 Areas for Improvement
- Low product diversity in Networking, Storage & Desktop segments
- March consistently shows lowest performance
- Distributor channel underperformance (11.3% contribution)
- Need for balanced seasonal performance

#### 💡 Recommendations
1. **Product Development**: Focus on expanding Networking, Storage & Desktop portfolios
2. **Seasonal Strategy**: Develop March-specific promotional campaigns
3. **Channel Optimization**: Strengthen distributor relationships and support
4. **Market Expansion**: Leverage strong APAC performance for further expansion



## 📚 Learning Outcomes

### Technical Skills Demonstrated
- **Advanced SQL**: Complex joins, CTEs, window functions, aggregations
- **Data Visualization**: PowerBI dashboard creation and design
- **Business Intelligence**: KPI development and tracking
- **Data Analysis**: Trend analysis, segmentation, comparative analysis

### Business Skills Developed
- Strategic thinking and recommendation development
- Cross-functional data analysis
- Executive communication through data
- Market and competitive analysis


## 🏆 Project Highlights

- ✅ **10+ Complex SQL Queries** with business context
- ✅ **Comprehensive Business Analysis** across multiple dimensions  
- ✅ **Strategic Recommendations** based on data insights
- ✅ **Professional Visualization** using PowerBI
- ✅ **Real-world Application** of business intelligence concepts

---

⭐ **Star this repository if you found it helpful for your SQL and Business Intelligence learning journey!**

---

*This project demonstrates the power of SQL and business intelligence in driving strategic decision-making for consumer goods companies.*
