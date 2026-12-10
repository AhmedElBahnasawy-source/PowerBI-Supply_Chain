# PowerBI-Supply_Chain
Power BI - Problem Statement 

# 1. Project Overview 
This Power BI project is a supply chain analytics dashboard for a beauty and personal care 
company operating across five Indian cities. The data covers 100 product SKUs across three 
product categories - skincare, haircare, and cosmetics - and tracks the complete supply chain 
from raw material sourcing through manufacturing, shipping, and final sale. 

The dashboard targets supply chain managers, operations teams, and business analysts to answer the following questions: 
- How much revenue are we generating, and what is our overall profit and profit margin?
- Which suppliers are the most reliable in terms of delivery time, inspection results, and order volume?
- Where are the bottlenecks in our manufacturing and processing lead times?
- How efficient is our inventory management - are we holding the right stock levels relative to demand?
- Who are our customers and which demographics drive the most revenue and product sales?
- Which shipping carriers, routes, and transportation modes are the most cost-efficient?

# 2. Data Sources 
The model is built from one CSV file loaded via Power Query, plus one DAX-calculated measure table. 
 
# Table | One Row Represents 

SC | One product SKU with its complete supply chain attributes - pricing, sales, inventory, supplier, manufacturing, and shipping data 

Key Measures | Empty placeholder table - holds all DAX measures (DAX calculated) 
 
# SC  (supply_chain_data.csv) 
100 rows x 24 source columns. Each row represents one unique product SKU. Three columns are renamed in Power Query; one column value is replaced; Defect rates is divided by 100. 

# Column | Description 

SKU | Unique product identifier (e.g., SKU0, SKU1). Primary key for each product row. 

Product type | Product category: skincare, haircare, or cosmetics. Main dimension for filtering across all pages. 

Price | Unit selling price in Indian Rupee (Rs). Used in revenue and profitability analysis. 

Availability | Units currently available for sale. Used in inventory analysis alongside Stock levels. 

Number of products sold | Total units sold for this SKU. Drives revenue, demand, and stock turnover calculations. 

Revenue generated | Total revenue (Rs) earned from this SKU. Basis of the Revenue measure. 

Customer demographics | Gender segment: Female, Male, Non-binary. "Unknown" values are replaced with "General" in Power Query. 

Stock levels | Current inventory on hand (units). Used in stock turnover, inventory charts, and refill planning. 

Refill Lead times | Days to replenish stock from the supplier. Renamed from "Lead times" in Power Query. Basis of Avg Refill Lead Time. 

Order quantities | Units ordered from the supplier in the most recent purchase order. 

Shipping times | Days for shipment to arrive after dispatch. One component of Total Lead Time. 

Shipping carriers | Logistics company used: Carrier A, B, or C. Used to compare carrier cost and performance. 

Shipping costs | Total shipping cost (Rs) for this SKU. Basis of Shipping Cost measures. 

Supplier name | Supplier who manufactures or provides this SKU: Supplier 1 through 5. 

Location | City of the supplier or warehouse: Mumbai, Delhi, Kolkata, Chennai, or Bangalore. Used in map visuals. 

Processing Lead time | Days to process and prepare the order before shipping. Renamed from "Lead time" in Power Query. One component of Total Lead Time. 

Production volumes | Total units produced for this SKU in the current production run. 

Manufacturing lead time | Days to manufacture this SKU. One component of Total Lead Time. 

Manufacturing costs | Total manufacturing cost (Rs) for this SKU. Used in Manufacturing Cost / 
Unit and SC.Cost. 

Inspection results | Quality control outcome: Pass, Fail, or Pending. Used in Supplier Reliability Score. 

Defect rates | Defect rate as a decimal. Raw CSV values range from ~0.02 to ~4.94 (percentage form); Power Query divides by 100 to convert to decimal (e.g., 4.94 becomes 0.0494). 

Transportation modes | Shipment transport method: Air, Rail, Road, or Sea. 

Routes | Shipping route taken: Route A, B, or C. Used in shipping cost analysis. 

Raw Material Costs | Cost of raw materials (Rs) for this SKU. Renamed from "Costs" in Power Query. One component of SC.Cost.

# 3. Data Cleaning Checklist 
Apply the following checks before building any measures or visuals. 
 
# Check | What to Do | Scope 

Check for Duplicate Rows | Apply Table.Distinct() to confirm no SKU row appears more than once. Each row should represent a unique product SKU. | SC 

Check for Null Values | Apply Table.ReplaceErrorValues() on all columns. Confirm no key columns (SKU, Product type, Supplier name) are null. | SC 

Verify Data Types | Price, Revenue generated, Shipping costs, 
Manufacturing costs, Raw Material Costs, Defect rates: decimal number. Availability, Number of products sold, Stock levels, all lead time columns, Order quantities, Production volumes: whole number. All remaining columns: text. | SC 

Remove Blank Rows | Drop any rows where all values are empty or null. | SC 

Verify Defect rates conversion | Confirm the Divided Column step divided Defect rates by 100. Raw values range from ~0.02 to ~4.94. After dividing, range should be 0.0002 to 0.0494. | SC 

Verify column renames | Confirm three renames in the Renamed Columns step: "Lead time" to "Processing Lead time", "Lead times" to "Refill Lead times", "Costs" to "Raw Material Costs". The Total Lead Time calculated 
column and all lead time measures depend on these names. | SC 

Verify Customer demographics replacement | Confirm the Replaced Value step changed "Unknown" to "General". No "Unknown" values should remain. | SC 

Fix SummarizeBy on identifier columns | Set SummarizeBy = None on SKU, Product type, Customer demographics, Shipping carriers, Supplier name, Location, Inspection results, Transportation modes, Routes. | SC

# 4. Model Setup 
This is a single-table model - there are no relationships to configure. The SC table connects directly to the Key Measures table through DAX expressions only. 

# Step | What to Do 

Verify Key Measures table | Confirm the Key Measures table exists as a DAX calculated table: Key Measures = ROW("Column", BLANK()). Hide the "Column" column. All measures are stored in this table. 

Confirm display folders | Group measures in Key Measures into display folders: Lead Time Measures, Supplier Calculations, Manufacturing Calculations, Shipping Calculations, General Numbers. 

Add Date column for time intelligence | The current dataset has no date column. To enable MoM and QoQ measures in a future version, add a date field to the source CSV or connect an additional date table. Without it, period-over-period comparisons cannot be calculated.

# 5. Calculated Columns 
There is one calculated column in this model, created in DAX on the SC table. 

# Total Lead Time  -  SC 

-Purpose: The end-to-end lead time for a product SKU in days, from the start of manufacturing through processing and shipping to final delivery.

-Why we need it: The three individual lead time columns are meaningful for drilling into specific phases, but the total pipeline duration is the key metric for delivery performance benchmarking. Total Lead Time is the basis of the Avg, Max, and Min Total Lead Time measures. 

*Total Lead Time = SC[Manufacturing lead time] + SC[Processing Lead time] + SC[Shipping times]

# 6. DAX Measures 
All measures live in the Key Measures table. All measures reference columns confirmed to exist in the model. 

# General Numbers 

# Revenue 

-Measures: Total revenue generated across all SKUs. 

-Why we need it: Primary financial KPI. Sums the Revenue generated column which stores total sales value per SKU. 

*Revenue = SUM(SC[Revenue generated]) 

# SC.Cost 

-Measures: Total supply chain cost per SKU - raw materials plus manufacturing plus shipping. 

-Why we need it: Combines the three cost columns into the full cost of goods, enabling profit calculation. 

*SC.Cost = SUMX(SC, SC[Raw Material Costs] + SC[Manufacturing costs] + SC[Shipping costs]) 

# Profit 

-Measures: Total profit: Revenue minus total supply chain cost. 

-Why we need it: Direct measure of business performance. Revenue alone does not show whether the business is profitable. 

*Profit = [Revenue] - [SC.Cost] 

# Profit Margin 

-Measures: Profit as a percentage of Revenue. 

-Why we need it: Normalizes profit across SKUs with different price points - enables fair comparison across product types. 

*Profit Margin = DIVIDE([Profit], [Revenue]) 

# Avg. Defects 

-Measures: Production-volume-weighted average defect rate across all SKUs. 

-Why we need it: Weighting by Production volumes gives a more accurate picture of actual defective units than a simple average, which would treat a 10-unit SKU the same as a 10,000-unit SKU. 

*Avg. Defects = AVERAGEX(SC, SC[Defect rates] * SC[Production volumes]) 

# Lead Time Measures 

#Avg Total Lead Time 

-Measures: Average end-to-end lead time across all SKUs in the current filter context. 
 
-Why we need it: The headline delivery performance KPI. Used on the Supplier Analysis page to compare lead time between suppliers and product types. 

*Avg Total Lead Time = AVERAGE(SC[Total Lead Time]) 

# Max Total Lead Time 

-Measures: The longest Total Lead Time across all SKUs. 

-Why we need it: Identifies the worst-case delivery scenario. A large gap between Max and Min signals high variability and unpredictable delivery schedules. 

*Max Total Lead Time = MAX(SC[Total Lead Time]) 

# Min Total Lead Time 

-Measures: The shortest Total Lead Time across all SKUs. 

-Why we need it: Establishes the best-case delivery benchmark. Compared with Max to show the range of lead time variability. 

*Min Total Lead Time = MIN(SC[Total Lead Time]) 

# Avg Refill Lead Time 

-Measures: Average number of days to replenish stock from the supplier. 

-Why we need it: The headline statistic for understanding how long it typically takes to restock inventory. Drives safety stock and reorder point decisions. 

*Avg Refill Lead Time = AVERAGE(SC[Refill Lead times]) 

# Max Refill Lead Time 

-Measures: The longest Refill Lead Time across all SKUs. 

-Why we need it: Identifies which SKUs take the longest to restock. A high value is a supply risk - if that SKU sells out, restocking is slowest. 

*Max Refill Lead Time = MAX(SC[Refill Lead times]) 

# Supplier Calculations 

# Supplier Reliability Score 

-Measures: Percentage of SKUs from a supplier that passed quality inspection. 

-Why we need it: Translates raw inspection results into a single 0-100% score per supplier, enabling direct ranking and comparison. 

*Supplier Reliability Score = DIVIDE(CALCULATE(COUNT(SC[Inspection results]), SC[Inspection results] = "Pass"), CALCULATE(COUNT(SC[Inspection results]), ALL(SC[Inspection results]))) 

# Inspection Result 

-Measures: Share of each inspection outcome (Pass / Fail / Pending) as a proportion of all inspections. 

-Why we need it: Used in the pie chart on the Supplier Analysis page to show the inspection result 
mix. A high Pending proportion indicates quality control backlog. 

*Inspection Result = DIVIDE(COUNT(SC[Inspection results]), CALCULATE(COUNT(SC[Inspection results]), ALL(SC[Inspection results]))) 

# Average Stock Levels 

-Measures: Average stock on hand across all SKUs in the filter context. 

-Why we need it: Used in the scatter chart plotting Average Stock Levels vs Stock Turnover Ratio per supplier - high stock and low turnover signals excess inventory risk. 

*Average Stock Levels = AVERAGE(SC[Stock levels]) 

# Manufacturing Calculations 

# Manufacturing Cost / Unit 

-Measures: Manufacturing cost per unit produced. 

-Why we need it: Raw manufacturing cost totals are misleading without normalizing by production volume. A supplier with high total cost but high volume may be more efficient than one with lower total cost and low volume. 

*Manufacturing Cost / Unit = DIVIDE(SUM(SC[Manufacturing costs]), SUM(SC[Production volumes])) 

# Stock Turnover Ratio 

-Measures: Units sold divided by units available - how many times inventory cycles through. 

-Why we need it: A high ratio means products sell fast relative to available stock. A low ratio means inventory is sitting idle. Used in the scatter chart on the Inventory Management page. 

*Stock Turnover Ratio = DIVIDE(SUM(SC[Number of products sold]), SUM(SC[Availability])) 

# Avg Manufacturing Lead Time 

-Measures: Average days to manufacture a product across all SKUs in context. 

-Why we need it: Manufacturing is typically the longest phase of Total Lead Time. This measure isolates it to identify which product types or suppliers are the manufacturing bottleneck. 

*Avg Manufacturing Lead Time = AVERAGE(SC[Manufacturing lead time]) 

# Shipping Calculations 

# Shipping Cost / Product 

-Measures: Total shipping cost divided by total units sold - shipping cost per unit delivered. 

-Why we need it: Normalizes shipping costs by sales volume. A carrier with high total cost but much higher sales volume may be more efficient than one with low total cost and few shipments. 

*Shipping Cost / Product = DIVIDE(SUM(SC[Shipping costs]), SUM(SC[Number of products sold])) 

# Shipping Cost / Unit 

-Measures: Total shipping cost divided by count of SKUs - per-SKU shipping cost. 

-Why we need it: Complements Shipping Cost / Product by measuring cost per SKU rather than per unit sold. Useful for comparing routes and carriers across product lines. 

*Shipping Cost / Unit = DIVIDE(SUM(SC[Shipping costs]), COUNT(SC[SKU]))

# 7. Report Pages 
All visuals use only columns and measures confirmed to exist in the current model. 

# Page 1 - Overview 

-Purpose: Executive summary of overall supply chain performance. Shows top-level KPIs for revenue, cost, and profitability. 

-Visuals: 

*KPI cards (4): Revenue, SC.Cost, Profit, Profit Margin 

*Clustered column chart: Avg. Defects by Product type 

*Clustered bar chart: Avg. Defects by Count of SKU 

*Map: Avg. Defects by Location - geographic distribution across Mumbai, Delhi, Kolkata, Chennai, Bangalore 

-Slicers: 

*Supplier name 

-Data source: SC[Product type, Location, Defect rates, Production volumes, Supplier name], Key Measures[Revenue, SC.Cost, Profit, Profit Margin, Avg. Defects] 

# Page 2 - Supplier Analysis 

-Purpose: Supplier performance evaluation covering delivery time, order volume, stock levels, inspection quality, and financial contribution. 

-Visuals: 

*KPI cards (3): Avg Total Lead Time (days), Max Total Lead Time (days), Avg Refill Lead Time (days) 

*Clustered column chart: Avg Total Lead Time by Product type and Supplier name - Pie chart: Inspection Result by Supplier name - shows Pass / Fail / Pending mix per supplier

*Clustered bar chart: Order quantities by Supplier name 

*Clustered column chart: Stock levels by Supplier name 

*Bar chart: Supplier Reliability Score by Supplier name - ranked inspection pass rate 

*Clustered bar chart: Revenue and Profit by Supplier name 

-Slicers: 

*Product type 

-Data source: SC[Supplier name, Product type, Inspection results, Order quantities, Stock levels, Total Lead Time, Refill Lead times], Key Measures[Revenue, Profit, Supplier Reliability Score, Inspection Result, Avg Total Lead Time, Max Total Lead Time, Avg Refill Lead Time] 

# Page 3 - Manufacturing Insights 

-Purpose: Production efficiency covering manufacturing lead times, production volumes, defect rates, and supplier production distribution. 

-Visuals:  

*KPI cards (4): Avg Manufacturing Lead Time (days), Avg Total Lead Time (days), Total Order Quantity, Total Production Volumes - 

*Scatter chart: Processing Lead Time vs Manufacturing Lead Time by Product type, bubble size = Manufacturing Costs 

*Donut chart: Avg Manufacturing Lead Time by Product type 

*100% stacked column chart: Inspection result distribution by Product type 

*Clustered column chart: Production volumes by Product type 

*Clustered bar chart: Avg. Defects by Product type 

*100% stacked column chart: Production volumes by Product type and Supplier name 

-Slicers: 

*Supplier name 

-Data source: SC[Product type, Supplier name, Manufacturing lead time, Processing Lead time, Manufacturing costs, Production volumes, Inspection results, Defect rates], Key Measures[Avg Manufacturing Lead Time, Avg Total Lead Time, Avg. Defects] 

# Page 4 - Inventory Management 

-Purpose: Stock levels, availability, refill lead times, and turnover efficiency to support inventory planning and reorder decisions. 

-Visuals: 

*KPI cards (3): Total Availability (units), Total Stock levels (units), Avg Refill Lead Time (days) 

*Clustered column chart: Availability and Stock levels by Product type 

*Scatter chart: Stock Turnover Ratio vs Average Stock Levels by Supplier name 

*Line chart: Stock levels and Order quantities by Product type 

*Clustered bar chart: Stock Turnover Ratio by Supplier name - Table: SKU | Product type | Refill Lead Time | Stock levels | Availability 

-Slicers: 

*Product type 

-Data source: SC[SKU, Product type, Supplier name, Availability, Stock levels, Refill Lead times, Order quantities, Number of products sold], Key Measures[Stock Turnover Ratio, Average Stock Levels, Avg Refill Lead Time] 

# Page 5 - Customer Analysis 

-Purpose: Customer demographic breakdown of sales, revenue, and product performance to inform marketing and product strategy. 

-Visuals: 

*KPI cards (4): Total Products Sold, Total Profit, Profit Margin %, Total Revenue 

*Clustered bar chart: Average Defect rates by Customer demographics 

*Treemap: Revenue by Product type and Customer demographics 

*Bar chart: Number of products sold by Customer demographics 

*Donut chart: Count of SKUs by Customer demographics 

*Column chart: Revenue generated by Customer demographics 

*Pivot table: Products sold | Revenue | Customer demographics | SKU | Profit 

-Slicers: 

*Product type 

-Data source: SC[SKU, Product type, Customer demographics, Number of products sold, Revenue generated, Defect rates], Key Measures[Revenue, Profit, Profit Margin] 

# Page 6 - Shipping Analysis 

-Purpose: Shipping cost efficiency by carrier, route, transportation mode, and location. 

-Visuals: 

*KPI cards (3): Avg Shipping Time (days), Total Shipping Costs (Rs), Total SC.Cost (Rs) 

*Bar chart: Shipping Cost / Product by Routes and Transportation modes 

*Clustered bar chart: Average Shipping costs by Shipping carriers 

*Map: Shipping costs and Shipping times by Location and Routes 

*Table: SKU | Shipping costs | Transportation modes | Routes | Shipping carriers | Revenue 

-Slicers: 

*Product type 

-Data source: SC[SKU, Location, Routes, Transportation modes, Shipping carriers, Shipping costs, Shipping times, Revenue generated], Key Measures[Shipping Cost / Product, SC.Cost] 
