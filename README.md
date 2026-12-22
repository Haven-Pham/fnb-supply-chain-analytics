# 🥬 F&B Supply Chain Analytics: NordFresh Distribution Case Study

![Animated illustration: Suppliers, OTIF clock, Power BI dashboard](https://raw.githubusercontent.com/Haven-Pham/Haven-Pham/main/assets/scenes/fnb-supply-chain-analytics.svg)

[![Python](https://img.shields.io/badge/Python-pandas%20·%20plotly-3776AB?style=flat-square&logo=python&logoColor=white)](03_Python/FnB_Supply_Chain_Analysis.ipynb)
[![Power BI](https://img.shields.io/badge/Power%20BI-37%20DAX%20measures-F2C811?style=flat-square&logo=powerbi&logoColor=black)](04_PowerBI/PowerBI_Build_Guide.md)
[![Portfolio](https://img.shields.io/badge/Portfolio-haven--portfolio02-0EA5E9?style=flat-square&logo=vercel&logoColor=white)](https://haven-portfolio02.vercel.app/?scroll=projects)
[![GitHub](https://img.shields.io/badge/More%20projects-Haven--Pham-181717?style=flat-square&logo=github)](https://github.com/Haven-Pham)

[繁體中文摘要](#繁體中文摘要)

> **TL;DR:** Strict OTIF is **89.4% vs a 95% target** and falling. Two suppliers handle 26% of orders but cause **55% of late orders**, and **$64.0K (10.6%) of revenue** was delivered late or short. Five costed actions recover about **+4 pp OTIF**.

![Executive Overview](04_PowerBI/screenshots/1_Executive_Overview.png)

## 🎯 1. Context & Objectives

NordFresh Distribution (fictional) supplies food & beverage products from **8 suppliers** through **5 distribution centres** to Retail, HoReCa, E-commerce and Distributor customers. This project analyses **2,200 order lines** and **5,040 monthly inventory snapshots** (Jan 2024 – Dec 2025). The goal is to find where the supply chain breaks and what that costs.

**Business questions**
* 🚚 **Delivery reliability:** How reliable is delivery (OTIF, late orders), and which way is it trending?
* 📦 **Operational failures:** Where do stockouts, returns, waste and expiry happen?
* 🏭 **Under-performers:** Which suppliers, warehouses or channels drag performance down?
* 💰 **Financial impact:** How do operational issues hit revenue and gross profit?

## 🗂️ 2. Repository Structure

```
Project 1 - FnB Supply Chain Analytics/
├── 01_Problem_Statement/   Problem_Statement_FnB_Supply_Chain.docx  (case brief)
├── 02_Data/
│   ├── raw/                F&B Supply Chain Dataset.xlsx            (original)
│   └── processed/          star schema CSVs: 2 facts + 6 dims        (notebook output)
├── 03_Python/              FnB_Supply_Chain_Analysis.ipynb          (audit → cleaning → EDA → insights)
│   └── outputs/            data_quality_log.csv, supplier_scorecard.csv, monthly_kpis.csv, metrics.json
├── 04_PowerBI/             FnB_Supply_Chain.pbip (+ .Report / .SemanticModel), PowerBI_Build_Guide.md, screenshots/
└── 05_Presentation/        NordFresh_Supply_Chain_Review.pptx       (17-slide executive deck)
```

## 💻 3. Tech Stack

* **Python** 🐍: `pandas`, `numpy` (cleaning, feature engineering) · `plotly` (interactive EDA charts) · Jupyter Notebook
* **Power BI** 📊: Power Query (typed CSV loads), star-schema model, **37 DAX measures**, PBIP / TMDL / PBIR project format, drill-through
* **PowerPoint**: executive storytelling with native, editable charts

**Run it:** open the notebook and *Run All* (it reads `02_Data/raw`, writes `02_Data/processed` and `03_Python/outputs`), then open `04_PowerBI/FnB_Supply_Chain.pbip` and click **Refresh** (see the build guide).

## 🧹 4. Data Quality: What Had to Be Fixed

The data reconciles to the cent (0 nulls, 0 duplicate keys, 0 orphans; Revenue, COGS and GP all tie out), but five semantic traps would have distorted the dashboard:

| Issue | Treatment |
|---|---|
| Dates stored as text | Converted to datetime |
| `Dim_Channel` = 2,200 duplicated rows (4 distinct) | Rebuilt as a 4-row dimension |
| 54 ship / required dates in Jan-2026 (outside calendar) | `dim_date` extended to 31-Jan-2026 |
| 69 stockout orders still flagged `OTIF_Flag = 1` | New **`OTIF_Strict`** = on time **and** no stockout |
| Inventory opening ≠ prior closing | Month-level ratios only (documented) |

## 💡 5. Key Insights

### 🚚 5.1 Delivery reliability is below target and falling
* **Strict OTIF = 89.4%** (source flag 92.5%) vs. a 95% target. It fell from **91.0% in 2024 to 87.8% in 2025**.
* **Q3 is the weak quarter every year** (87.7% in Q3-2024, **83.3% in Q3-2025**). Summer volume is about a third higher and stockouts peak at the same time.

### 🏭 5.2 Two suppliers are the weak link
* **Value Foods Wholesale (78.5%)** and **Eastern Frozen Logistics (81.9%)** are both High-risk. They handle **26% of orders but cause 55% of late orders**.
* Every required date = order date + planned lead time, so **there is zero buffer**, and **88% of late orders are only 1–3 days late**.
* **Riga Central DC** has the same supplier mix as the other DCs, but High-risk inbound there is **24.3% late vs. 8.6% in Berlin**. That is a local lane problem.

### 📦 5.3 Three failure modes in three places
* **Waste follows shelf life:** Bakery wastes 0.86% of units and Dairy 0.40%.
* **Expiry is a Dairy problem:** Dairy is **86% of the $12.7K** of expired stock value.
* **Systemic under-replenishment:** inbound covers only **61% of outbound**, 69% of SKU-months close below the reorder point, and 23% are flagged at stockout risk.

### 💰 5.4 Financial impact
* **$64.0K (10.6%) of revenue** was delivered late or short: the revenue most exposed to churn.
* The direct cost of quality is **$14.6K (7% of GP)**, and 87% of it is expiry.
* **Promotions:** an 11.9% average discount cuts GM from **35.1% to 29.7%** for only **+8.7% units**, which gives away about **$4.2K of GP**.

## 🚀 6. Recommendations

1. **Supplier corrective plans** (Procurement): 90-day plans for Value Foods and Eastern Frozen with an OTIF ≥ 95% clause; dual-source Snacks and Beverages via Global Snacks / Baltic Fresh. *Impact: about +4 pp OTIF (89.4% → 93.5%).*
2. **Promise-date buffer** (Planning): +2 days for High-risk suppliers and +1 day for Frozen; audit Riga inbound slot booking.
3. **Replenishment reset** (Inventory planning): raise reorder points and safety stock; pre-build summer stock in May.
4. **Freshness discipline** (Warehouse ops): FEFO and more frequent Dairy / Bakery replenishment. *Target: halve Dairy expiry.*
5. **Promotion guardrails** (Commercial): cap discounts at 8%, and approve a promo only if its uplift exceeds the margin given away.

## 📊 7. Dashboard

| Page | Purpose |
|---|---|
| Executive Overview | KPI cards, revenue vs. OTIF trend, supplier ranking, revenue at risk, warehouse scorecard |
| Operations Deep-Dive | Risk-tier trend, supplier risk matrix, waste by category, inventory stockout heat-map, lead time |
| Supplier Detail (drill-through) | KPIs, lane-level late rate and every incident order for one supplier |

## 📁 8. Data

NordFresh Distribution is a **fictional company**. The dataset is an educational case dataset supplied with the course brief; no employer data is used.

## 繁體中文摘要

本專案分析一家虛構食品飲料經銷商的 2,200 筆訂單與 5,040 筆每月庫存紀錄，找出供應鏈的問題與其成本。原始資料將 69 筆缺貨訂單仍計為 OTIF 達成；改以「準時且未缺貨」嚴格計算後，OTIF 為 89.4%，低於 95% 的目標。兩家供應商僅占 26% 的訂單，卻造成 55% 的延遲訂單；若兩家皆改善至 95%，整體 OTIF 可提升至約 93.5%。此外，88% 的延遲訂單僅晚 1–3 天，而承諾日期完全沒有緩衝。成果包含 Python 分析、37 個 DAX 量值的 Power BI 儀表板與主管簡報。

---
*Project by **Pham Hong Hieu (Haven)**, supply chain & data analyst. See the full portfolio at [haven-portfolio02.vercel.app](https://haven-portfolio02.vercel.app) and other work on [GitHub](https://github.com/Haven-Pham).* 🖋️
