# Power BI Build Guide: NordFresh F&B Supply Chain

This folder contains a **Power BI Project (PBIP)**: `FnB_Supply_Chain.pbip`, with the semantic model in TMDL (`FnB_Supply_Chain.SemanticModel/`) and the report in PBIR (`FnB_Supply_Chain.Report/`). It is plain text, so it is diff-able and Git-friendly, and it opens directly in Power BI Desktop.

## 1. Open & refresh (2 minutes)

1. Install / update **Power BI Desktop** (tested on version 2.153, April 2026).
2. Double-click **`FnB_Supply_Chain.pbip`**.
3. If the project folder is **not** at the original path, go to **Transform data → Edit parameters → `DataFolder`** and paste the full path of `02_Data/processed/` (it must end with a backslash `\`).
4. Click **Refresh** (or *Refresh now* on the yellow banner). All visuals fill with data.
5. Optional: **File → Save as → .pbix** if you need a single file to share or publish.

> The CSVs are typed with the `en-US` culture inside Power Query, so decimals load correctly on any regional setting (including Vietnamese).

## 2. Data model (star schema)

| Table | Role | Source file |
|---|---|---|
| `fact_orders` | Fact | `fact_orders.csv` |
| `fact_inventory` | Fact | `fact_inventory.csv` |
| `dim_product` | Dimension | `dim_product.csv` |
| `dim_supplier` | Dimension | `dim_supplier.csv` |
| `dim_customer` | Dimension | `dim_customer.csv` |
| `dim_warehouse` | Dimension | `dim_warehouse.csv` |
| `dim_channel` | Dimension | `dim_channel.csv` |
| `dim_date` | Dimension | `dim_date.csv` |
| `_Measures` | Measure table (no data) | - |

**Relationships** (all single-direction, many-to-one):

- `fact_orders.OrderDate` → `dim_date.Date`
- `fact_orders.ShipDate` → `dim_date.Date`  *(inactive: use `USERELATIONSHIP`)*
- `fact_orders.ProductID` → `dim_product.ProductID`
- `fact_orders.CustomerID` → `dim_customer.CustomerID`
- `fact_orders.SupplierID` → `dim_supplier.SupplierID`
- `fact_orders.WarehouseID` → `dim_warehouse.WarehouseID`
- `fact_orders.Channel` → `dim_channel.Channel`
- `fact_inventory.SnapshotMonth` → `dim_date.Date`
- `fact_inventory.ProductID` → `dim_product.ProductID`
- `fact_inventory.WarehouseID` → `dim_warehouse.WarehouseID`

## 3. DAX measures

All measures live in the `_Measures` table, organised in display folders.


### 1. Financial

**Revenue**: Net sales after discount.
```dax
Revenue =
SUM ( fact_orders[Revenue] )
```
**COGS**
```dax
COGS =
SUM ( fact_orders[COGS] )
```
**Gross Profit**
```dax
Gross Profit =
SUM ( fact_orders[GrossProfit] )
```
**Gross Margin %**
```dax
Gross Margin % =
DIVIDE ( [Gross Profit], [Revenue] )
```
**Revenue LY**
```dax
Revenue LY =
CALCULATE ( [Revenue], DATEADD ( dim_date[Date], -1, YEAR ) )
```
**Revenue YoY %**
```dax
Revenue YoY % =
DIVIDE ( [Revenue] - [Revenue LY], [Revenue LY] )
```
**Revenue at Risk**: Revenue on orders that were late or short-shipped (failed strict OTIF).
```dax
Revenue at Risk =
CALCULATE ( [Revenue], fact_orders[OTIF_Strict] = 0 )
```
**Revenue at Risk %**
```dax
Revenue at Risk % =
DIVIDE ( [Revenue at Risk], [Revenue] )
```
**Return Value**
```dax
Return Value =
SUM ( fact_orders[ReturnValue] )
```
**Waste Cost**
```dax
Waste Cost =
SUM ( fact_orders[WasteCost] )
```
**Expired Stock Value**
```dax
Expired Stock Value =
SUM ( fact_inventory[ExpiredValue] )
```
**Cost of Quality**: Returns + order waste + expired warehouse stock.
```dax
Cost of Quality =
[Return Value] + [Waste Cost] + [Expired Stock Value]
```
**Net Gross Profit**
```dax
Net Gross Profit =
SUM ( fact_orders[NetGrossProfit] )
```

### 2. Delivery (OTIF)

**Orders**
```dax
Orders =
COUNTROWS ( fact_orders )
```
**OTIF % (Source)**: Source flag: on-time only.
```dax
OTIF % (Source) =
AVERAGE ( fact_orders[OTIF_Flag] )
```
**OTIF % (Strict)**: On-time AND no stockout (in full).
```dax
OTIF % (Strict) =
AVERAGE ( fact_orders[OTIF_Strict] )
```
**OTIF Target**: 95% target, shown only where orders exist.
```dax
OTIF Target =
IF ( NOT ISBLANK ( [Orders] ), 0.95 )
```
**OTIF Gap vs Target**
```dax
OTIF Gap vs Target =
[OTIF % (Strict)] - [OTIF Target]
```
**Late Orders**
```dax
Late Orders =
SUM ( fact_orders[IsLate] )
```
**Late Rate %**
```dax
Late Rate % =
DIVIDE ( [Late Orders], [Orders] )
```
**Avg Days Late**
```dax
Avg Days Late =
CALCULATE ( AVERAGE ( fact_orders[LateDays] ), fact_orders[IsLate] = 1 )
```
**Avg Lead Time (Days)**
```dax
Avg Lead Time (Days) =
AVERAGE ( fact_orders[LeadTimeDays] )
```
**Avg Planned Lead Time (Days)**
```dax
Avg Planned Lead Time (Days) =
AVERAGE ( fact_orders[PlannedLeadDays] )
```
**Orders Shipped**: Orders counted by ship date (inactive relationship).
```dax
Orders Shipped =
CALCULATE ( [Orders], USERELATIONSHIP ( fact_orders[ShipDate], dim_date[Date] ) )
```

### 3. Quality & Incidents

**Stockout Orders**
```dax
Stockout Orders =
SUM ( fact_orders[StockoutFlag] )
```
**Stockout Rate %**
```dax
Stockout Rate % =
DIVIDE ( [Stockout Orders], [Orders] )
```
**Return Rate %**
```dax
Return Rate % =
DIVIDE ( SUM ( fact_orders[ReturnQty] ), SUM ( fact_orders[OrderQty] ) )
```
**Waste Rate %**
```dax
Waste Rate % =
DIVIDE ( SUM ( fact_orders[WasteQty] ), SUM ( fact_orders[OrderQty] ) )
```
**Quality Issue Rate %**
```dax
Quality Issue Rate % =
DIVIDE ( SUM ( fact_orders[QualityIssueFlag] ), [Orders] )
```
**Incident Rate %**
```dax
Incident Rate % =
DIVIDE ( SUM ( fact_orders[HasIncident] ), [Orders] )
```

### 4. Inventory

**Inventory Stockout Risk %**: Share of SKU-warehouse-months with closing stock < 55% of reorder point.
```dax
Inventory Stockout Risk % =
AVERAGE ( fact_inventory[StockoutFlag] )
```
**Below Reorder Point %**
```dax
Below Reorder Point % =
AVERAGE ( fact_inventory[BelowReorderFlag] )
```
**Replenishment Ratio**: Inbound units / outbound units. Below 1 = stock is being drawn down.
```dax
Replenishment Ratio =
DIVIDE ( SUM ( fact_inventory[ReceivedQty] ), SUM ( fact_inventory[ShippedQty] ) )
```
**Expired Units**
```dax
Expired Units =
SUM ( fact_inventory[ExpiredQty] )
```

### 5. UI Helpers

**OTIF Color**
```dax
OTIF Color =
SWITCH ( TRUE (), [OTIF % (Strict)] >= 0.95, "#15803D", [OTIF % (Strict)] >= 0.90, "#D97706", "#B91C1C" )
```
**Selected Supplier**
```dax
Selected Supplier =
SELECTEDVALUE ( dim_supplier[SupplierName], "All suppliers" )
```
**Drill Title**
```dax
Drill Title =
"Supplier Scorecard  |  " & [Selected Supplier] & "  (" & SELECTEDVALUE ( dim_supplier[RiskTier], "-" ) & " risk)"
```

## 4. Report pages


| Page | Question it answers | Visuals |
|---|---|---|
| **1. Executive Overview** | *Are we on target, and what does it cost?* | 6 slicers (Year, Quarter, Channel, Category, Warehouse, Supplier risk tier) · 7 KPI cards · combo chart Revenue vs. strict OTIF vs. 95% target by month · strict OTIF by supplier (traffic-light colours from the `OTIF Color` measure) · revenue at risk by channel · warehouse scorecard matrix · key-insight text box |
| **2. Operations Deep-Dive** | *Where does the chain break?* | 7 KPI cards (stockout, inventory risk, replenishment ratio, waste, return, quality, cost of quality) · late orders by quarter × risk tier · supplier risk matrix (scatter OTIF vs. quality, bubble = revenue) · waste & return rate by category · warehouse × category inventory stockout-risk matrix · expired stock value by category · planned vs. actual lead time by supplier |
| **3. Supplier Detail** *(drill-through, field `dim_supplier[SupplierName]`)* | *Who exactly, and which orders?* | Dynamic title (`Drill Title`) · back button · 7 supplier KPI cards · strict OTIF by quarter vs. target · late rate by receiving warehouse (lane view) · table of every incident order (visual filter `HasIncident = 1`) |

**How to drill through:** on page 1 or 2, right-click a supplier bar or bubble → **Drill through → Supplier Detail**. The page opens pre-filtered on *Value Foods Wholesale* as a demo state.

**Storytelling path:** KPI (page 1) → pattern (page 2) → exact supplier, lane and orders to act on (page 3).


![Executive Overview](screenshots/1_Executive_Overview.png)

![Operations Deep-Dive](screenshots/2_Operations_Deep_Dive.png)

![Supplier Drill-through](screenshots/3_Supplier_Drillthrough.png)

## 5. Rebuilding by hand (if you prefer a .pbix from scratch)

1. **Get data → Text/CSV**, load every file in `02_Data/processed/`.
2. In **Model view**, create the relationships listed above; mark `dim_date` as a date table (column `Date`).
3. Set **Sort by column**: `MonthName` → `MonthNo`, `DayName` → `DayOfWeekNo`, `YearMonth` → `MonthStart`.
4. Create a blank table `_Measures` and paste the DAX measures above.
5. Apply the theme: **View → Themes → Browse** → `FnB_Supply_Chain.Report/StaticResources/RegisteredResources/*.json`.
6. Build the pages following section 4 (canvas 1280 × 720, 16:9).
