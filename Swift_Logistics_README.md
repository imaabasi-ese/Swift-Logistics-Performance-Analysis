# Swift Logistics Limited — Performance Analysis 2024

**Tool:** Microsoft Excel (Power Query, Pivot Tables, Dashboard Design)  
**Type:** Exploratory Data Analysis and Business Performance Review  
**Period:** January 2024 to December 2024

---

## The Business Problem

Swift Logistics Limited is a fictional mid-sized logistics company operating across four regions in Nigeria with a network of 12 branches handling shipments across multiple customer segments and industries.

Despite maintaining consistent shipment volumes throughout 2024, the business faced significant operational and financial challenges. Returned shipments were critically high, late deliveries dominated across most regions, and certain branches were consuming disproportionately high operating costs relative to their revenue contribution. Leadership needed a comprehensive performance review across delivery operations, financial health, branch efficiency and customer value to identify where the problems were concentrated and what actions were needed heading into 2025.

This analysis was commissioned to investigate performance end to end across all four business areas and present findings in a format that leadership could act on immediately.

---

## The Data

The analysis was built across three datasets covering the full 2024 period.

The **Shipment_Data** table contained 300 transaction records covering delivery status, revenue, shipping cost, vehicle type, region, branch and customer information across all 12 months of 2024. The **Branch_Lookup** table held records for all 12 branches including branch names, managers, cities, staff counts and operating costs. The **Customer_Lookup** table covered 50 unique customers with segment, industry, account type and tenure information.

The raw data contained several real world quality issues that required resolution before analysis could begin, including inconsistent capitalisation across multiple columns, mixed date formats combining standard and written formats, and extra spaces in text fields. Each issue was identified and resolved using Power Query before any analysis was performed.

---

## Data Cleaning and Preparation

All three datasets were loaded into Excel via Power Query and cleaned before analysis began.

Inconsistent capitalisation across the Customer Segment, Delivery Status and Payment Status columns was standardised using Trim and Capitalize Each Word transformations. Mixed date formats were resolved by changing the Date column data type to Date, allowing Power Query to automatically convert all formats to a single standard. Extra spaces were removed using the Trim transformation across all relevant text columns.

Three calculated columns were added during transformation to enable deeper analysis, a Profit column derived from Revenue minus Shipping Cost, a Profit Margin column expressed as a percentage, and an On Time column classifying each shipment as On Time or Late based on the Days Early Late field.

After cleaning, all three tables were merged into a single analytical table using Left Outer Joins in Power Query, connecting Branch details and Customer information to every shipment record. This enabled cross table analysis across all four dashboard pages without duplicating data.

---

## Analysis Approach

The analysis was structured around four key business performance questions, working from operational delivery through to customer value.

The investigation began with delivery performance, understanding the scale of delays and returns and identifying which regions and vehicle types were driving the problem. From there it moved into financial performance to assess revenue, cost and profit trends across the year. Branch performance was analysed separately to identify which locations were driving results and which were underperforming relative to their operating costs. Customer analysis was conducted last to understand who the most valuable customers were, which industries were contributing the most, and whether customer loyalty translated into higher spending over time.

Pivot tables were used for all analysis across 16 business questions, with calculated metrics including profit margin, on time delivery rate, average delay days, average revenue per customer and average profit per branch.

---

## Key Findings

### Delivery Performance

The business maintained a consistent shipment volume of 25 shipments per month throughout 2024, showing no growth or decline across the year. However operational performance was a serious concern. Returned shipments exceeded successful deliveries, with 84 returns against 77 successful deliveries, a critical finding that signals both an operational failure and a direct financial loss. The overall on time delivery rate stood at just 35%, with late deliveries dominating across all four regions. West Region performed comparatively better than the others. Trucks recorded the highest average delay of all vehicle types at 2.23 days.

### Revenue and Cost

The business generated total revenue of ₦5.4M against shipping costs of ₦2.8M, delivering a profit of ₦2.5M for the year. Corporate clients were the strongest performing customer segment in both revenue and profit. South Region led all regions in revenue generation but also incurred the highest shipping costs, impacting overall profitability. Returned shipments represented the single largest source of revenue loss across the year.

### Branch Performance

Southern Hub 2 delivered the strongest revenue performance across the 12 branch network while Northern Hub 3 recorded the lowest. A significant performance gap existed between the top and bottom performing branches. High shipment volume did not consistently translate to better customer satisfaction, as Southern Hub 3 handled among the most shipments but recorded a customer rating of only 1.9 out of 5, against a network high of 3.7 from Eastern Hub 2. All branches remained profitable with revenue exceeding operating costs, though some lower revenue branches incurred disproportionately high operating costs relative to their contribution.

### Customer Performance

The Telecoms industry was the strongest revenue contributing sector across all industries served. Corporate clients dominated revenue generation handling the highest number of shipments. Standard accounts outperformed Premium accounts in total revenue despite Premium delivering the highest customer satisfaction ratings, a finding that raises important questions about the value and positioning of the Premium account tier. Customer spending did not increase linearly with tenure, as spending peaked at year 5, suggesting mid term loyalty is where the greatest customer value lies rather than at the longest tenured customers.

---

## Key Recommendations

### Delivery
- Investigate and resolve the root causes of returned shipments as an immediate priority
- Review truck route scheduling and assignment to address the highest delay average
- Implement on time delivery improvement strategies across all regions

### Revenue and Cost
- Review and reduce shipping costs particularly in South Region to protect profit margins
- Strengthen Corporate client relationships to sustain revenue performance
- Prioritise reduction of returned shipments to recover lost revenue

### Branch Performance
- Investigate service quality failures in high volume but low rated branches
- Review operating cost efficiency in lower revenue branches
- Replicate Southern Hub 2 strategies across the wider branch network

### Customer Performance
- Target Telecoms industry for new client acquisition given strongest revenue contribution
- Investigate why Premium accounts generate lower revenue despite higher satisfaction ratings
- Develop a retention strategy focused on years 3 to 5 to maximise the customer spending peak
- Strengthen Corporate client relationships to sustain revenue dominance

---

## Dashboard Overview

The analysis was presented across four interactive Excel dashboard pages.

### Page 1 — Delivery Performance Analysis
The Delivery Performance page provides the headline operational KPIs and the full delivery story including monthly shipment volume trend, on time delivery rate by region, shipment status distribution and average delay days by vehicle type.

### Page 2 — Revenue and Cost Analysis
The Revenue and Cost page investigates the financial performance of the business including monthly revenue, cost and profit trends, revenue and profit by customer segment, regional revenue versus shipping cost comparison and revenue breakdown by delivery status.

### Page 3 — Branch Performance Analysis
The Branch Performance page examines which branches are driving results and which need support, including branch revenue ranking, operating cost versus revenue comparison, manager profit performance and the relationship between shipment volume and customer ratings across all 12 branches.

### Page 4 — Customer Performance Analysis
The Customer Performance page analyses who the most valuable customers are and how loyalty affects spending, including industry revenue contribution, account type revenue and ratings comparison, customer segment revenue breakdown and the customer tenure versus spending trend.

All four dashboards are interactive with Region, Customer Segment and relevant operational slicers allowing the viewer to explore the data dynamically across any combination of filters.

---

## Skills Demonstrated

Power Query for data cleaning, transformation and merging across three datasets. Pivot table analysis for multi dimensional breakdowns across delivery status, regions, branches, customer segments, industries and time periods. Dashboard design including KPI cards, interactive slicers, donut charts, dual axis line charts, clustered bar charts and callout boxes with business insights. Data storytelling through structured findings, callout insights and actionable recommendations presented across four dashboard pages.

---

## Tools Used

Microsoft Excel, Power Query, Pivot Tables, Data Visualisation, Data Storytelling

---

*The dataset for this project was purpose built to simulate real world logistics business challenges, including intentional data quality issues that required resolution before analysis could begin. All company names, figures, and scenarios are fictional and created solely for analytical demonstration purposes.*
