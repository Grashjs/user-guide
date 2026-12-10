---
label: Time and Cost
order: 10
---

# Time and Cost

**Path:** left sidebar › **Statistics** › **Work Orders** › **Time and Cost**

The **Time and Cost** dashboard adds up the costs and the time of the work orders created in the period.

![The Time and Cost dashboard](../../static/img/image148.png)

## Costs

| Figure | What it means |
|---|---|
| **Total Cost** | Part costs + labor cost + additional costs. |
| **Part Costs** | Cost of the [parts](../../workflows-management/work-order/managing-manual-work-orders/editing-work-orders/add-parts.md) used in the work orders. |
| **Labor Cost** | Time logged × hourly rate of each user. See [Add Labor Information](../../workflows-management/work-order/managing-manual-work-orders/editing-work-orders/add-labor-information.md). |
| **Additional Costs** | [Additional costs](../../workflows-management/work-order/managing-manual-work-orders/editing-work-orders/add-additional-cost.md) entered in the work orders. |
| **Hours Worked** | Total time logged on the work orders. |

## The charts

| Chart | What it shows |
|---|---|
| **Cost trends** | For each date: the **Part Costs**, **Additional Costs** and **Labor Cost**. |
| **Hours and Cost By Asset** | For each asset: the **hours** worked (bars) and the **cost** (line). |

!!!info Why is Labor Cost 0?
Labor cost needs an **hourly rate** on the time entries (or on the users). Without it, the time is counted in **Hours Worked** but its cost is 0.
!!!

## How to use this dashboard

- **Budget**: follow **Total Cost** month after month.
- **Cost drivers**: *Cost trends* shows whether parts, labor or other costs drive the spending.
- **Expensive assets**: *Hours and Cost By Asset* points to the assets that cost the most. Compare with [Total Maintenance Cost](../assets/asset-cost-analysis.md) to decide whether to repair or replace them.
