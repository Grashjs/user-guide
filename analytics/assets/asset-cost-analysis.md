---
label: Total Maintenance Cost
order: 10
---

# Total Maintenance Cost

**Path:** left sidebar › **Statistics** › **Assets** › **Total Maintenance Cost**

The **Total Maintenance Cost** dashboard compares the maintenance cost of your assets with their purchase price, and with their downtime.

![The Total Maintenance Cost dashboard](../../static/img/image294.png)

## Asset Lifecycle Cost Analysis

| Figure | What it means |
|---|---|
| **Total Maintenance Cost** | Cost of the work orders on the assets during the period: parts, additional costs, and labor if **Include labor cost in the total cost** is on (see [Work Orders settings](../../initial-setup-and-configuration/setting/features/work-orders.md#preferences)). |
| **Total Purchase Price** | Sum of the **Acquisition Cost** of the assets. |
| **Total cost as Pct of RAV** | (maintenance cost of the assets ÷ their purchase price) × 100. *RAV* stands for *Replacement Asset Value*. |

!!!tip The 3 % benchmark
The industry standard for **Total cost as Pct of RAV** is about **3 %** per year. Much higher: the assets are expensive to maintain; consider replacing the worst ones. Much lower: check that all costs are recorded in the work orders.
!!!

This figure needs the **Acquisition Cost** of the assets. Fill it in the asset form (see [Manual Creation](../../assets-management/adding-new-asset/manual-creation.md#asset-information)).

## The charts

| Chart | What it shows |
|---|---|
| **Downtime and Costs** | For each asset: its **total downtime in hours** (bars) and its **maintenance cost** (line). |
| **Downtime and Costs trends** | For each date: the **total maintenance cost** and the **total downtime** in hours. |

## How to use this dashboard

- An asset with both **high cost** and **high downtime** is a candidate for replacement.
- An asset with **high cost but low downtime** is well maintained but expensive: check its parts and contractors.
- Compare the trends before and after a change (new preventive plan, new contractor) to measure its effect.
