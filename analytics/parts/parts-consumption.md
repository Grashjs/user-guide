---
label: Parts Consumption
order: 30
---

# Parts Consumption

**Path:** left sidebar › **Statistics** › **Parts** › **Parts Consumption**

The **Parts Consumption** dashboard shows the parts **used in work orders** during the period: how many, for how much, on which assets and for which kinds of work. A part is *consumed* when it is added to a work order (see [Add Parts](../../workflows-management/work-order/managing-manual-work-orders/editing-work-orders/add-parts.md)).

![The Parts Consumption dashboard](../../static/img/image151.png)

## The numbers

| Figure | What it means |
|---|---|
| **Total Consumption Cost** | Total cost of the parts used: quantity × unit cost. |
| **Parts Consumed** | Total quantity of parts used. |

## The charts

| Chart | What it shows |
|---|---|
| **Pareto by total price** | The parts sorted from the most to the least expensive in total (**bars**), with the **cumulative percent** (line). It shows the few parts that make most of the spending. |
| **Part consumption by asset** | The cost of the parts used on each asset. |
| **Grouped by Category** | The consumption by **part category** (*Filters*, *Belts*…). |
| **Grouped by work order category** | The consumption by **work order category** (*Electrical*, *Plumbing*…). |
| **Consumed Parts Costs** | The cost of the parts used, day by day. Hover a bar to see the date and the cost. |

## How to use this dashboard

| Goal | Where to look |
|---|---|
| **Reduce costs** | The first parts of the **Pareto**: often 20 % of the parts make 80 % of the cost. Negotiate their price or look for alternatives. |
| **Plan purchases and stock** | **Consumed Parts Costs** shows peaks and seasonality. Adjust the **Minimum Quantity** of the most used parts (see [Low stock alerts](../../parts-inventory-management/parts/adding-new-parts.md#low-stock-alerts)). |
| **Spot problem assets** | An asset that uses many parts in **Part consumption by asset** may need a root cause analysis. |
| **Budget by trade** | **Grouped by work order category** shows which kind of work uses the most parts. |
