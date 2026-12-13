# Business Context
A consumer-goods distribution company sells food and beverage products through three channels: Retail, Distributor and Online. 
Management has seen sales change but cannot tell whether the team is delivering against expectations.
The Sales Director is concerned that headline revenue hides who is and is not hitting target.
Some managers think the budget is unrealistic, Others think problems sit with specific people, products or channels.
The Finance Director wants actual sales compared with budget, with the drivers of variance explained.
The Commercial Director wants to know where to investigate additional commercial resources, backed by data rather than assumptions.
Reporting period: January 2019 to 14 March 2021.
## Objectives
- Measure performance against budget. Compare actual sales with budget at company, salesperson and monthly level, so management can see whether the business is above or below plan and how that has changed from 2019 to March 2021.
- Explain the drivers of variance. Test whether gaps come from budget allocation, product mix or channel exposure, so that management can tell a genuine performance issue from an unrealistic target.
- Guide where to act next. Show which channels, product categories and groups drive revenue, and flag where management should investigate further, including where additional commercial resources may be justified.
## Business Questions
-	Is the company performing above or below budget, and how has that changed over time?
-	Which salespeople deliver against budget, and where are the largest gaps?
-	Are apparent salesperson problems caused by budget allocation, product mix or channel exposure?
-	Which channels drive revenue, and how has their contribution changed?
-	Which product categories and groups drive revenue?
-	What should management investigate next?
## Dataset Overview
a. Budget Fact Table 
- Description: contains information on Salesperson ID, Month, and Budget.
- Fields: Salesperson ID, Budget and Reporting Date.
- Purpose: Provides Context for analyzing Performance metrics by Salesperson ID, Budget and Reporting Date.

b. Fact Sales Table
- Description: Central Table containing Business detailed performance and business data.
- Fields: Order Date, Order No, Product Id, Salesperson Id, Supervisor, Manager, Channel, Quantity, Unit Price, Sales.
- Purpose: Provides detailed sales transaction data for analysing business Performance.

c. Dim Product product
- Description: Contains product related Information.
- Fields: Product ID, Product Name, Product Group and Product Category
- Purpose: Provides product classification and descriptive information for analyzing sales by product category.

c. Dim Salesperson Table
- Description: Contains Salesperson details and sales organizational information.
- Fields: Salesperson ID, Salesperson, Supervisor, Manager and Channel.
- Purpose: Supplies salesperson attributes for analysing sales performance across individual salesperson, Managers & Channels.

# Methodology
## Data Preparation & Cleaning
The data was cleaned & modeled by using Power Query in **Microsoft Excel**
Key Steps includes: 
- Removed null values that cut across all columns in the Budget Fact Table
- Unpivoted month & Budget(Target) 
- Renamed Budget to Target & created a custom Reporting Date column from month column. 
- Changed Data type for Order date, Salesperson ID, Unit price, Sales, order No on the Fact sales Table.
- Removed null values that cut across all columns.
- Renamed Product Key to Product ID on the Sales Fact Table.
## Data Modelling
Structured the Data model to support Analysis, linking salesperson performance metrics with Budget Fact Table, Sales Fact Table & Dim Product Table. This setup allows detailed drill down by Salesperson, Target, Product, and Sales, providing a comprehensive view of sales performance. 

<img width="952" height="364" alt="Screenshot 2026-11-24 222025" src="https://github.com/user-attachments/assets/b486da74-ef7a-4d8b-af63-cf8236d5a34a" />

# Executive Sales Performance Dashboard
<img width="943" height="392" alt="Screenshot 2026-12-04 222714" src="https://github.com/user-attachments/assets/7d039e0d-2cb7-4a63-b296-3c5cac77f88a" />

## Key Findings & Recommendation
# KPI's Sales Target Attainment
- The Business recorded total sales of approximately $17.91 million over the reporting period (2019-2021), achieving an overall target attainment of 103.72%.
- Actual sales exceeded the established target by approximately $641,923, representing a positive variance of 3.72%. This suggests that the cumulative sales target established by the management was attainable, providing evidence against concerns that the targets were excessively ambitious or unrealistic.
- Failure to achieve established sales targets could constrain revenue growth, negatively affect profitability, and limit effective resource allocation.
- positive- Exceeding the cumulative sals target indicates that the business generated revenue beyond its planned expectations. Sustained performance could support revenue growth, strengthen profitability and create opportunities for usiness expansion.
- # Recommendation- 
Management should adopt a data-driven approach to sales target setting, using historical performance as a reference when establishing future targets. Regular performance reviews should also be conducted at both individual & aggregate levels to identify performance gaps, assets, target feasibility & ensure sales expectations remain realistic & aligned with business capacity.

# Monthly Sales Vs Targets
- Monthly Sales and sales targets fluctuated throughout the reporting period, with variationsin revenue generation across individual months and years.
- Overall(2019-2021): October recorded the highest highest monthly sales of $1,957,468 against a target of $1,375,225, while February recorded the lowest monthly sales of #967,719 against a target of $560,666.
- 2019: December recorded the highest monthly sales of %785,27, while February recorded the lowest monthly sales of %29,102, against a target of $29,895.
- 2020: October recorded the highest monthly sales of $1,172,199 against a target of $542,669. February recorded the lowest sales of $34,842 as against a target of $496,832.
- 2021: January recorded the highest monthly sales$70,580 against a target o $716,650 while March recorded the lowest sales of $44,027 against a target of $43,904.

The comparison reveals differences between actual sales and established monthly targets: Overall, October exceeded its target by $582,234 (42,34%), while February exceeded its target by $407,053 (72.60%).
These findings suggest that higher revenue generation doesn't necessarily translate into target attainment. Similarly, achieving or exceeding a sales target does not necessarily indicate that a month generated high revenue. For Example, January 2021 generated the most monthly sales for that year but fell slightly below its target. Conversely, March generated significantly lower sales but marginally exceeded its target.

- Understanding monthly sales performance against established targets enables enables management to identify periods of peak revenue generation, evaluate variations in target attainments and anticipate potential weaknesses in sales performance.
It also highlights the importance of assessing sales performance using both revenue generated and target attainment, rather tan relying on either measure independently. This provides management with a more balanced basis for evaluating performance and making informed operational decisions.

- Recommendations - Management should incorporate historical monthly ales trends and target attainment into its sales planning and forecasting processes.
Particular attention should be given to months with significant deviations from established targets. Management should investigate the factors influencing these variations, review the suitability of monthly targets and adjust sales strategies and resource allocation accordingly.

# Sales Shares By category
