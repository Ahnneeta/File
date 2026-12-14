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

- Recommendations  Management should incorporate historical monthly ales trends and target attainment into its sales planning and forecasting processes.
Particular attention should be given to months with significant deviations from established targets. Management should investigate the factors influencing these variations, review the suitability of monthly targets and adjust sales strategies and resource allocation accordingly.

# Sales Shares By category
- The food category consistently accounted for the largest share of the company's sales revenue across all three years, while the drink category contributed the smaller share. 
- 2019: food contributed 92% of total sales, while drinks accounted for 8%. 
- 2020: Food contributed 91%, while drinks accounted for 9%.
- 2021: Food contributed 90, while drinks accounted for 10%.
- Overall (2019-2021): Food accounted for 91% of total sales, compared with 9% from drinks.

- Although food remained the dominant category, its share declined slightly from 92% in 2019 to 90% in 2021. Conversely, the drink category's contribution increased from 85 to 10%.
This suggests that while food remained the company's primary revenue driver, drinks made a gradually increasing contribution to overall sales.

- The significant difference in revenue contribution highlights the company's reliance on the food category as its primary source of sales revenue. Understanding category level sales shares helps management identify the products driving revenue and assess how much each category contributes to the business.
The gradual increase in the drink category's shares may also indicate an opportunity to explore its growing contribution to sales.
# RECOMMENDATION
- Management should prioritize effective inventory planning, product availability, and resource allocation for the food category, given its substantial contribution to revenue.
At the same time, management should investigate the factors behind the gradual increase in drink sales and assess opportunities to strengthen the category's contribution without compromising the performance of the food category.

# Sales By Channel
- The business generated sales revenue through three channels: Retail, Distributor, and Online. Across the reporting period (2019–2021), Retail emerged as the largest contributor to total sales, followed by Distributor, while Online recorded the lowest contribution.
Retail: $7,653,865 (46.77%)
Distributor: $5,687,590 (34.74%)
Online: $3,025,356 (18.49%)
- Retail contributed 46.77% of total sales, making it the strongest revenue-generating channel. Distributor channel followed with 34.74%, while Online channel contributed 18.49%.
Together, Retail and Distributor accounted for 81.51% of total sales, indicating that the business relies heavily on these two channels for revenue generation. The relatively lower contribution from Online suggests that it has a smaller role in the company's current sales structure.
- The strong contribution from Retail presents an opportunity for continued revenue generation. However, excessive reliance on a limited number of sales channels may expose the business to channel-specific risks, particularly if disruptions affect either of its major revenue sources.
- Furthermore, the lower contribution from Online may represent an opportunity for expansion. However, the commercial viability of such expansion should be assessed against its profitability, operating expenses, and customer acquisition costs.
# RECOMMENDATION
- Management should sustain the performance of the Retail and Distributor channels through effective sales planning, customer relationship management, and appropriate resource allocation.
- Additionally, management should evaluate the growth potential of the Online channel by examining customer acquisition costs, conversion rates, operating expenses, and revenue generated. This would help determine whether increased investment in the channel is commercially viable.
- Management should also consider diversifying its revenue sources to reduce excessive dependence on the two dominant channels and strengthen the business's resilience to channel-specific disruptions.

# Top 4 Product Group By Sales 
- The analysis identifies the four highest revenue-generating product groups within each of the two categories: Food and Drinks.
- Food category- Wheat Flour with total sales of $4,473,241
               Oil with $2,890,488
               Yeasts made up $2,201,022
               Flour with $1,661,807.
Wheat Flour emerged as the highest revenue-generating product group, followed by Oil, Yeasts and Flour.
- Drink category- Liquor with total sales of $1,139,472
                  Imported Wine made $160,911
                  Dry Wine with $141,831
                  Energy Drink with total of $47,241.
Liquor was the leading product group within the Drinks Category, generating approximately $1.14m in sales It was followed by Imported Wine, Dry Wine and Energy Drink.

- Wheat Flour generated approximately $4.47 million, making it the strongest revenue contributor among the identified product groups. Its sales exceeded those of the second-ranked product group, Oil, by approximately $1.58 million.
Within the Drinks category, Liquor generated approximately $1.14 million, exceeding the second-ranked product group, Imported Wine, by approximately $978,561.
The figures indicate that revenue generation is concentrated around particular product groups, with Wheat Flour playing a particularly significant role in the Food category and Liquor dominating the Drinks category.

The comparison also highlights the substantial difference in sales contribution between the two categories' leading product groups.
- Strong sales performance among key product groups creates opportunities for continued revenue generation and more effective product-level planning.
However, heavy reliance on a limited number of products may expose the business to risks associated with changes in product prices, supplier availability, and shifts in customer demand.
The relatively strong contribution from Wheat Flour and Liquor also highlights the importance of understanding individual product-group performance rather than assessing the Food and Drinks categories only at an aggregate level.

# Recommendation
- Management should prioritise effective inventory management and product availability for high-revenue-generating product groups, particularly Wheat Flour, Oil, and Liquor, to sustain their contribution to sales.
The business should also monitor demand patterns, supplier costs, and pricing changes to identify potential risks that could affect the performance of these products.
Additionally, management should evaluate opportunities to improve the contribution of lower-ranked product groups through appropriate marketing, product positioning, and customer-demand analysis. This could help diversify revenue sources and reduce excessive dependence on a few leading products.

# Salesperson Performance
- The salesperson performance table provides an overview of individual sales performance, showing each salesperson's manager, assigned sales channel, total sales, overall sales target, target attainment, and sales variance.
Seven salespeople exceeded their overall assigned targets, while five fell short.

- Carla Ferreira recorded the highest combined sales revenue of $4,707,402, achieving 110.43% of her assigned target.
Gustavo Barros achieved the highest overall target attainment at 180.63%, generating $664,172 against a target of $367,689.
In contrast, Felipe Goncalves recorded the lowest overall target attainment at 73.87%, despite generating $1,676,337 in sales.
These differences demonstrate that the highest revenue generator is not necessarily the salesperson with the highest target attainment. While total sales measure revenue generated, target attainment measures performance relative to assigned expectations.
The category breakdown further shows differences in individual product-category contributions. Some salespeople generated revenue from both categories, while others recorded sales predominantly within one category.

- Differences in individual sales performance provide management with insight into employee contributions, target achievement, and variations in sales generation.
Identifying salespeople who consistently exceed their assigned targets can help management recognise effective sales practices and identify opportunities for knowledge sharing across the team.
Similarly, lower target attainment may highlight areas requiring further investigation, including sales activity, customer demand, channel effectiveness, and the suitability of individual targets.
Examining category-level sales contributions also helps management understand how individual salespeople contribute to the Food and Drinks categories, supporting more informed decisions about sales planning and resource allocation.
# Recommendations
- Management should conduct regular individual performance reviews using combined sales revenue and overall target attainment to assess salesperson performance.
- High-performing salespeople should be evaluated to identify effective sales approaches that could be adopted across the wider team. For employees recording lower attainment, management should investigate possible performance gaps and provide appropriate support, training, or adjustments where necessary.
- Additionally, management should monitor individual sales contributions across the Food and Drinks categories to identify category strengths, gaps in product engagement, and opportunities to improve sales performance.
- Sales targets should also be reviewed periodically using historical performance and realistic sales opportunities to ensure that individual expectations remain attainable and aligned with business objectives.
