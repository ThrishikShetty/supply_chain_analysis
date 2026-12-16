# Supply Chain Analytics Dashboard

A Power BI project focused on **procurement spend, supplier performance, and logistics delivery analytics** for a logistics-sector business scenario.

The dashboard brings procurement, supplier, and shipment information into one report so that teams can review spending, purchase price differences, supplier quality and risk, delivery reliability, and freight costs.

---

## Table of Contents

1. [Business Context](#1-business-context)
2. [Business Problems](#2-business-problems)
3. [Dataset Overview](#3-dataset-overview)
4. [Data Preparation and Modelling](#4-data-preparation-and-modelling)
5. [Key Performance Indicators](#5-key-performance-indicators)
6. [Power BI Dashboard Pages](#6-power-bi-dashboard-pages)
7. [Key Business Questions](#7-key-business-questions)
8. [Important KPI Interpretation](#8-important-kpi-interpretation)
9. [Tools Used](#9-tools-used)
10. [Repository Structure](#10-repository-structure)

---

## 1. Business Context

The project is based on a logistics-sector client scenario. Procurement and logistics teams work with multiple operational datasets, including purchase orders, supplier master data, quantity logs, shipment records, carrier data, warehouse data, and monthly procurement targets.

The client needs one Power BI report to review:

- Procurement spend against monthly targets.
- Supplier pricing, quality, delivery performance, and risk.
- On-time delivery and delayed shipments.
- Freight costs across carriers and transport modes.

**Project goal:** Replace scattered operational checks with a three-page analytical Power BI report that supports executive review, supplier decisions, and logistics improvement.

The report includes a Home/navigation page and three analytical pages: Overview, Supplier Performance, and Logistics Performance.

---

## 2. Business Problems

The dashboard addresses six business problems from the project brief.

| Business problem | What the dashboard helps review |
|---|---|
| Spend visibility | Actual procurement spend compared with target spend by month and product category. |
| Supplier pricing control | Suppliers or categories where actual unit prices differ unfavourably from contracted rates. |
| Delivery reliability | On-time delivery and delayed shipments by supplier, carrier, region, and transport mode. |
| Quality leakage | Rejected quantities and supplier quality scores. |
| Logistics cost pressure | Freight cost distribution across carriers and transport modes. |
| Executive clarity | A consolidated view of KPIs, trends, and variance drivers. |

---

## 3. Dataset Overview

### Dataset details

| Attribute | Details |
|---|---|
| Dataset | Supply Chain & Procurement Power BI Practice Dataset |
| Dataset year | 2025 – full calendar year |
| Currency | INR |
| Business area | Procurement, supplier performance, and logistics delivery |
| Procurement data grain | One row represents one Purchase Order (PO) line item |
| Source file | `Supply_Chain_Procurement.xlsx` |

The Excel workbook contains 12 sheets. The two procurement sheets cover the first and second halves of the year and are intended to be appended.

### Workbook sheets

| Sheet | Rows | Purpose / information |
|---|---:|---|
| `README` | 14 | Dataset setting, business context, fact grain, and business questions. |
| `Procurement_H1` | 705 | January–June purchase order line items. |
| `Procurement_H2` | 678 | July–December purchase order line items. |
| `Supplier_Master` | 48 | Supplier descriptive information such as name, tier, category, city, state, region, and contract dates. |
| `Supplier_Risk_Rating` | 48 | Supplier risk level, supplier rating, quality score, delivery score, and financial stability score. |
| `Product_Master` | 96 | Product name, category, subcategory, unit weight, standard cost, and criticality. |
| `Warehouse_Master` | 10 | Warehouse name, location, region, and capacity. |
| `Buyer_Master` | 15 | Buyer name, team, and region. |
| `Quantity_Log` | 4,125 | Long-format ordered, received, and rejected quantities by PO line. |
| `Logistics_Shipments` | 1,375 | Shipment, dispatch and delivery dates, origin, destination warehouse, transport mode, carrier, distance, freight cost, and shipment status. |
| `Carrier_Master` | 8 | Carrier name, mode specialization, on-time SLA target, and contract rate index. |
| `Procurement_Targets` | 8 | Monthly procurement targets by product category, supplied in a Jan–Dec wide format. |

The procurement sheets contain **1,383 source rows** before duplicate handling. They represent **1,375 distinct `PO_Line_ID` values** and **480 distinct `PO_ID` values** when appended. These are source-workbook counts, before Power Query cleaning.

### Main fields used in analysis

**Procurement**
- `PO_Line_ID`, `PO_ID`
- `Order_Date`, `Promised_Date`
- `Supplier_ID`, `Product_ID`, `Warehouse_ID`, `Buyer_ID`
- `Contract_Unit_Price_INR`, `Actual_Unit_Price_INR`
- `Payment_Terms`, `PO_Status`

**Quantity**
- `PO_Line_ID`, `Quantity_Type`, `Quantity`

**Shipment and logistics**
- `Shipment_ID`, `PO_Line_ID`
- `Dispatch_Date`, `Actual_Delivery_Date`
- `Origin_City`, `Destination_Warehouse_ID`
- `Transport_Mode`, `Carrier_ID`
- `Distance_KM`, `Freight_Cost_INR`, `Shipment_Status`

**Supplier and carrier performance**
- `Supplier_Rating`, `Quality_Score`, `Delivery_Score`
- `Financial_Stability_Score`, `Risk_Level`
- `SLA_On_Time_Target`, `Contract_Rate_Index`

**Targets**
- `Product_Category` and monthly target columns from `Jan` to `Dec`.

---

## 4. Data Preparation and Modelling

The dataset brief identifies the following Power Query preparation tasks.

### Data preparation

| Source data | Preparation task specified in the dataset workbook |
|---|---|
| `Procurement_H1` and `Procurement_H2` | Append the January–June and July–December PO line items; profile, clean, and handle duplicates. |
| `Supplier_Master` | Prepare the supplier dimension; Trim/Clean text. |
| `Supplier_Risk_Rating` | Merge with supplier information and choose the appropriate join type. |
| `Product_Master` | Prepare product attributes for dimension modelling. |
| `Warehouse_Master` | Prepare warehouse attributes for dimension modelling. |
| `Buyer_Master` | Prepare buyer attributes for dimension modelling. |
| `Quantity_Log` | Pivot the long-format quantity records. |
| `Logistics_Shipments` | Merge shipment data; handle dates, nulls, and text cleaning. |
| `Carrier_Master` | Prepare carrier attributes for dimension modelling and enrichment. |
| `Procurement_Targets` | Unpivot the monthly Jan–Dec target columns into a month-based structure. |

The workbook states that controlled, realistic data inconsistencies are intentionally included for Power Query practice.

### Data model

The project presentation describes the model as a **Galaxy Schema**.

<img width="1120" height="727" alt="image" src="https://github.com/user-attachments/assets/05637ced-28e1-4ef1-826c-277664ed889c" />


- It uses two fact tables:
  - Actual procurement at **PO-line grain**.
  - Procurement targets at **category-month grain**.
- Date and Category are conformed dimensions that filter both fact tables.
- Targets should not be merged directly into PO-line rows. A monthly category target repeated across multiple PO lines would inflate target totals.
- An inactive date relationship is used when required for delivery-date analysis. The monthly OTD trend uses `USERELATIONSHIP` to analyse by actual delivery date.

The report references dimension tables including `Dim_date`, `Dim_Category`, `Dim_Supplier`, `DIm_Carrier`, and `Dim_Warehouse`.

---

## 5. Key Performance Indicators

The KPIs below are used to evaluate procurement cost, purchase order activity, supplier performance, delivery reliability, and logistics cost.

### 5.1 Procurement KPIs

| KPI | Formula | Simple explanation |
|---|---|---|
| Actual Spend | Actual Unit Price × Ordered Quantity, summed across PO lines | Total procurement cost based on the actual unit price and ordered quantity. |
| Total POs | Distinct count of `PO_ID` | Number of unique purchase orders. |
| Target Spend | Sum of monthly category target amounts | Planned procurement spend for the selected period and category. |
| Spend Variance | Target Spend − Actual Spend | Shows the difference between the planned spend and actual spend. |

**Actual Procurement Spend – DAX**
```dax
Actual Procurement spend =
SUMX(
    Fact_Procurement,
    Fact_Procurement[Actual_Unit_Price_INR] *
    Fact_Procurement[Ordered_Qty]
)
```

**Total PO – DAX**
```dax
Total PO =
DISTINCTCOUNT(Fact_Procurement[PO_ID])
```

**Spend Variance – business formula from the project glossary**
```text
Spend Variance = Target Spend - Actual Spend
```

Interpretation:
- Positive spend variance = actual spend is below target (under target).
- Negative spend variance = actual spend is above target (overspend).

### 5.2 Supplier and pricing KPIs

| KPI | Formula / calculation | Simple explanation |
|---|---|---|
| Purchase Price Variance (PPV) % | `(Actual Spend − Contract Spend) ÷ Contract Spend` | Shows how actual procurement cost compares with contracted procurement cost. |
| Average Supplier Rating | Average of `Supplier_Rating` | Average supplier rating in the current filter context. |
| Average Quality Score | Average of supplier `Quality_Score` | Summarises the supplier quality score. |
| Average Delivery Score | Average of supplier `Delivery_Score` | Summarises the supplier delivery score. |
| Total Suppliers | Distinct count of `Supplier_ID` | Number of suppliers in the current filter context. |

**Purchase Price Variance – DAX**
```dax
Purchase Price Var =
VAR ContractSpend =
    SUMX(
        Fact_Procurement,
        Fact_Procurement[Contract_Unit_Price_INR] *
        Fact_Procurement[Ordered_Qty]
    )
VAR ActualSpend =
    [Actual Procurement spend]
RETURN
    DIVIDE(
        ActualSpend - ContractSpend,
        ContractSpend,
        0
    )
```

Interpretation:
- Positive PPV = actual spend is higher than contract spend.
- Negative PPV = actual spend is lower than contract spend.
- Zero PPV = actual spend equals contract spend.

**Total Suppliers – DAX**
```dax
Total Suppliers =
DISTINCTCOUNT(Dim_Supplier[Supplier_ID])
```

**Average Supplier Rating – DAX**
```dax
Avg Supplier Rating =
AVERAGE(Dim_Supplier[Supplier_Rating])
```

The supplied KPI formula file does not include the DAX expressions for Average Quality Score and Average Delivery Score. Their dashboard cards are documented here without inventing their calculation logic.

### 5.3 Delivery and quality KPIs

| KPI | Formula / calculation | Simple explanation |
|---|---|---|
| On-Time Delivered Shipments | Count of delivered shipments where Actual Delivery Date ≤ Promised Date | Number of delivered shipments that arrived on or before the promised date. |
| On-Time Delivery (OTD) % | On-Time Delivered Shipments ÷ Total Delivered Shipments | Percentage of delivered shipments that arrived on time. |
| Delayed Shipment | Count of delivered shipments where Actual Delivery Date > Promised Date | Number of delivered shipments that arrived after the promised date. |
| Average Lead Time | Average of Actual Delivery Date − Order Date for delivered shipments | Average number of days from placing an order to receiving delivery. |
| Rejection Rate % | Rejected Quantity ÷ Received Quantity | Percentage of received quantity that was rejected. |

**Total Delivered Shipments – DAX**
```dax
Total Delivered Shipments =
CALCULATE(
    DISTINCTCOUNT(Fact_Procurement[Shipment_ID]),
    Fact_Procurement[Shipment_Status] = "Delivered"
)
```

**On-Time Delivered Shipment – DAX**
```dax
On-Time Delivered Shipment =
CALCULATE(
    [Total Delivered Shipments],
    Fact_Procurement[Actual_Delivery_Date]
        <= Fact_Procurement[Promised_Date]
)
```

**On-Time Delivery % – DAX**
```dax
On-Time Delivery % =
DIVIDE(
    [On-Time Delivered Shipment],
    [Total Delivered Shipments]
)
```

**Delayed Shipment – DAX**
```dax
Delayed Shipment =
CALCULATE(
    [Total Delivered Shipments],
    Fact_Procurement[Actual_Delivery_Date]
        > Fact_Procurement[Promised_Date]
)
```

**Average Lead Time – DAX**
```dax
Avg Lead Time =
AVERAGEX(
    FILTER(
        Fact_Procurement,
        Fact_Procurement[Shipment_Status] = "Delivered"
    ),
    DATEDIFF(
        Fact_Procurement[Order_Date],
        Fact_Procurement[Actual_Delivery_Date],
        DAY
    )
)
```

**Rejection Rate % – DAX**
```dax
Rejection Rate % =
VAR recievedQuantity =
    SUM(Fact_Procurement[Received_Qty])
VAR rejectQuantity =
    SUM(Fact_Procurement[Rejected_Qty])
RETURN
    DIVIDE(rejectQuantity, recievedQuantity, 0)
```

### 5.4 Logistics KPIs

| KPI | Formula / calculation | Simple explanation |
|---|---|---|
| Total Freight Cost | Sum of `Freight_Cost_INR` | Total transportation cost. |
| Average Transit Time | Average of Actual Delivery Date − Dispatch Date for delivered shipments with both dates available | Average number of days goods take to travel after dispatch. |
| Carrier SLA Target | Carrier's `SLA_On_Time_Target` | On-time delivery target specified for the carrier. |
| Delivery SLA Gap | Actual OTD % − Average SLA % in the supplied DAX measure | Difference between actual on-time delivery and the SLA benchmark. |

**Total Freight Cost – DAX**
```dax
Total Freight Cost =
SUM(Fact_Procurement[Freight_Cost_INR])
```

**Average Transit Time – DAX**
```dax
Avg_Transit_Time =
AVERAGEX(
    FILTER(
        Fact_Procurement,
        Fact_Procurement[Shipment_Status] = "Delivered"
            && NOT ISBLANK(Fact_Procurement[Dispatch_Date])
            && NOT ISBLANK(Fact_Procurement[Actual_Delivery_Date])
    ),
    DATEDIFF(
        Fact_Procurement[Dispatch_Date],
        Fact_Procurement[Actual_Delivery_Date],
        DAY
    )
)
```

**Delivery SLA Gap – DAX**
```dax
Delivery SLA Gap =
[On-Time Delivery %] - [Average SLA %]
```

Interpretation:
- Positive gap = actual OTD is above the SLA benchmark.
- Negative gap = actual OTD is below the SLA benchmark.
- Zero gap = actual OTD matches the benchmark.

The supplied KPI formula file refers to `[Average SLA %]`; the carrier master data contains `SLA_On_Time_Target`. The DAX expression for the Average SLA % measure was not included in the supplied KPI file, so it is not recreated here.

### 5.5 Delivery-date analysis

**OTD Delivery Date %**

This measure activates the relationship between the date dimension and actual delivery date for delivery-month analysis.

```dax
OTD Delivery Date% =
CALCULATE(
    [On-Time Delivery %],
    USERELATIONSHIP(
        Dim_date[Date],
        Fact_Procurement[Actual_Delivery_Date]
    )
)
```

This supports the monthly OTD trend using the month in which shipments were actually delivered.

---

## 6. Power BI Dashboard Pages

The Power BI report contains four tabs: Home, Overview, Supplier Performance, and Logistics Performance. The three analytical pages follow the project presentation's business story: **overview → supplier/procurement → logistics**.

### Home

<img width="1307" height="736" alt="image" src="https://github.com/user-attachments/assets/7829a363-cc5f-40b2-a6ee-ee4d636a195e" />


**Purpose:** Main landing page for the report.

- Contains navigation buttons to move between report pages.
- Provides access to the analytical pages.
  

### Page 1 – Overview

<img width="1325" height="737" alt="image" src="https://github.com/user-attachments/assets/35975e19-ee6e-44a1-8d9e-336e6d594f78" />


**Purpose:** Executive view of procurement spend, purchase orders, delivery health, quality, supplier risk, and delay drivers.

#### KPI cards

| KPI shown | Why it is useful |
|---|---|
| Actual Procurement Spend | Shows the procurement amount for the selected filters. |
| Total PO | Shows the number of unique purchase orders. |
| On-Time Delivery Percentage | Shows the share of delivered shipments that arrived on time. |
| Rejection Rate % | Shows the rejected quantity as a share of received quantity. |
| Avg Lead Time | Shows the average time from order date to actual delivery date. |

#### Charts and their uses

| Chart | Fields / measures | What it tells the business |
|---|---|---|
| Clustered column chart | Month vs Actual Procurement Spend and Target Spend | Compares actual spend with the monthly target. Helps identify months where spend is above or below target. |
| Clustered bar chart | Product Category vs Spend Variance | Shows which product categories have the largest positive or negative difference from target. |
| Donut chart | PO Status and Total PO | Shows how purchase orders are distributed across statuses. |
| Donut chart | Supplier Risk Level and supplier count | Shows the distribution of suppliers by risk level. |
| Decomposition tree | Delayed Shipment, broken down by Transport Mode, Carrier Name, Supplier Region, and Product Category | Helps explore which transport modes, carriers, regions, or categories are associated with delayed shipments. |

#### Additional cards and slicers

The page also includes month-over-month comparison cards for:
- Spend
- Lead time
- Purchase orders
- On-time delivery

Slicers:
- Month
- Supplier Name
- Date
- Quarter

**Business use:** Start with this page to understand the overall situation. Then use the category, supplier, and delay breakdowns to investigate areas that need attention.

### Page 2 – Supplier Performance

<img width="1323" height="732" alt="image" src="https://github.com/user-attachments/assets/42bc7428-7af4-4433-b08c-145a7dbd31e3" />


**Purpose:** Supplier and procurement deep-dive focused on pricing control, supplier performance, and quality.

#### KPI cards

| KPI shown | Why it is useful |
|---|---|
| Purchase Price Variance | Shows whether actual procurement spend is above or below contracted spend. |
| Average Delivery Score | Summarises supplier delivery performance scores. |
| Average Quality Score | Summarises supplier quality scores. |
| Average Supplier Rating | Shows the average supplier rating. |
| Total Suppliers | Shows the number of suppliers in the selected filter context. |

#### Charts and their uses

| Chart | Fields / measures | What it tells the business |
|---|---|---|
| Scatter chart | Supplier Name, Risk Level, Actual Procurement Spend, Avg Lead Time, On-Time Delivery % | Compares supplier spend, lead time, delivery reliability, and risk in one visual. Bubble size represents spend. |
| Clustered bar chart | Supplier Name vs Purchase Price Variance | Compares purchase price variance across suppliers and highlights suppliers with higher positive or negative variance. |
| Line chart | Month vs Purchase Price Variance | Shows how purchase price variance changes over time. |
| Matrix / pivot table | Supplier Name, Actual Procurement Spend, Purchase Price Variance, Supplier Rating, Quality Score, Delivery Score | Allows supplier-level comparison across spend, pricing, rating, quality, and delivery measures. |

Slicers:
- Month
- Supplier Name
- Date
- Quarter

**Business use:** Use this page to compare suppliers beyond price alone. Review spend together with lead time, OTD, quality, rating, and risk.

### Page 3 – Logistics Performance

<img width="1325" height="737" alt="image" src="https://github.com/user-attachments/assets/c4e946d5-07f1-4764-ba31-1a9833ca398a" />


**Purpose:** Logistics and delivery deep-dive focused on freight cost, carrier SLA, transit time, and delivery trends.

#### KPI cards

| KPI shown | Why it is useful |
|---|---|
| On-Time Delivery % | Shows the percentage of delivered shipments that arrived on time. |
| Delivery SLA Gap | Compares actual OTD with the SLA benchmark. |
| Delayed Shipment | Counts delivered shipments that arrived after the promised date. |
| Avg Transit Time | Shows the average number of days from dispatch to delivery. |
| Total Freight Cost | Shows total freight expenditure. |

#### Charts and their uses

| Chart | Fields / measures | What it tells the business |
|---|---|---|
| Scatter chart | Carrier Name, Transport Mode, Actual Procurement Spend, Avg Transit Time, Total Freight Cost | Compares carriers using transit time and freight cost; bubble size represents actual procurement spend. |
| Clustered bar chart | Carrier Name vs Carrier SLA Target and On-Time Delivery % | Compares carrier on-time delivery performance with its SLA target. |
| Donut chart | Transport Mode vs Total Freight Cost | Shows how freight cost is distributed across transport modes. |
| Clustered bar chart | Carrier Name vs Avg Transit Time | Compares the average transit time across carriers. |
| Donut chart | Warehouse Region vs On-Time Delivery % | Provides a regional view of on-time delivery performance. |
| Line chart | Month vs OTD Delivery Date % | Shows the monthly on-time delivery trend using actual delivery date. |

Slicers:
- Month
- Supplier Name
- Date
- Quarter

**Business use:** Use this page to compare carriers, review freight cost distribution, check carrier SLA performance, and monitor delivery trends over time.

---

## 7. Key Business Questions

The dataset brief identifies these business questions:

1. Which suppliers combine high spend with poor delivery or quality performance?
2. Where is procurement spend above target or contract price?
3. What is the on-time delivery trend, and which regions or carriers cause delays?
4. Which product categories show the highest rejection rate?
5. How do lead time, freight cost, and supplier risk interact?

The dashboard also supports these page-level questions:

- How does actual procurement spend compare with monthly targets?
- Which product categories have the largest spend variance?
- What is the current purchase order status distribution?
- How are suppliers distributed across risk levels?
- Which suppliers have higher purchase price variance?
- Which carriers meet or fall below their on-time SLA targets?
- Which transport modes contribute to freight cost?
- How does transit time vary by carrier?

---

## 8. Important KPI Interpretation

These are the correct ways to explain the main KPIs when presenting the dashboard.

| KPI | How to interpret it |
|---|---|
| Actual Spend vs Target Spend | Actual spend above target means overspend; below target means under target. |
| Spend Variance | The project glossary defines it as Target Spend − Actual Spend. Positive is under target; negative is overspend. |
| Purchase Price Variance (PPV) | Positive PPV means actual procurement cost is above contract cost; negative PPV means it is below contract cost. |
| On-Time Delivery % | Higher OTD means a greater share of delivered shipments arrived by the promised date. |
| Delivery SLA Gap | Positive means OTD is above the SLA benchmark; negative means it is below. |
| Rejection Rate % | Higher rejection rate means a greater share of received quantity was rejected. |
| Average Lead Time | Measures the full time from order placement to actual delivery. |
| Average Transit Time | Measures only the time from dispatch to actual delivery. |
| Freight Cost | Shows the transportation cost recorded for shipments. |
| Supplier Risk Level | Segments suppliers into Low, Medium, or High risk categories in the dataset. |

**Important distinction:** Average Lead Time and Average Transit Time are not the same. Lead time starts at the order date; transit time starts at the dispatch date.

---

## 9. Tools Used

- **Microsoft Excel** – Supplied source workbook containing procurement, supplier, quantity, shipment, carrier, warehouse, buyer, product, and target data.
- **Power Query** – Data preparation activities described in the dataset brief, including append, profiling, cleaning, duplicate handling, merge, pivot, and unpivot.
- **Power BI Desktop** – Data model, DAX measures, dashboard pages, slicers, and visualizations.
- **DAX** – KPI calculations and date-context analysis.

---

## 10. Repository Structure

Suggested structure for the GitHub repository:

```text
Supply-Chain-Analytics/
│
├── README.md
│
├── dataset/
│   └── Supply_Chain_Procurement.xlsx
│
├── dashboard/
│   └── Supply Chain Analysis.pbix
│
└── presentation/
    └── Supply_Chain_Client_Problem_Glossary_Presentation.pptx
```

---

## Conclusion

The Supply Chain Analytics Dashboard combines procurement, supplier, and logistics information to provide a structured view of cost control, supplier performance, quality, delivery reliability, and freight expenditure.

The report follows three analytical stages:

1. **Overview** – Understand procurement spend, purchase orders, delivery health, quality, supplier risk, and delay drivers.
2. **Supplier Performance** – Compare supplier pricing, spend, lead time, delivery, quality, and risk.
3. **Logistics Performance** – Review carrier SLA, transit time, freight costs, transport modes, and monthly delivery performance.

The objective is to help the business identify where procurement costs differ from plan or contract, where supplier performance needs review, and where logistics delivery performance can be improved.
