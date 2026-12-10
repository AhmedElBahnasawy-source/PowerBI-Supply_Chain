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
