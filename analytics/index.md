---
label: Statistics
order: 994
icon: graph
---

# Statistics

**Path:** left sidebar › **Statistics**

The **Statistics** menu contains ready-made dashboards about your maintenance: work orders, assets, parts and requests. They help you see what is late, what costs the most, which assets break down, and how fast your team works.

## The dashboards

In the left sidebar, click **Statistics**. The menu opens four groups and eight dashboards.

![The Statistics menu and its four groups](../static/img/image141.png)

| Group | Dashboard | What it answers |
|---|---|---|
| **Work Orders** | [Status Report](work-orders/status-report.md) | How many work orders, in which status, how much work remains? |
| | [Work Order analysis](work-orders/work-order-analysis-dashboard.md) | Who completes the work orders, of which priority and category, on time or not? |
| | [Work Order Aging](work-orders/work-order-aging-dashboard.md) | Which work orders have been waiting the longest, on which assets and for which workers? |
| | [Time and Cost](work-orders/time-and-cost-dashboard.md) | How much does maintenance cost, and where does the money go? |
| **Assets** | [Reliability Dashboard](assets/reliability-dashboard.md) | How long were the assets down, and how reliable are they (MTTR, MTBF)? |
| | [Total Maintenance Cost](assets/asset-cost-analysis.md) | How much does each asset cost in maintenance compared with its purchase price? |
| **Parts** | [Parts Consumption](parts/parts-consumption.md) | Which parts are used the most, on which assets, for how much? |
| **Requests** | [Request Analysis](request-analysis-dashboard/request-analysis.md) | How many requests are approved, pending or rejected, and how fast are they resolved? |

## How all dashboards work

**The period.** At the top of each dashboard, a date range (by default the **last 30 days**, for example *Nov 09, 2026 to Dec 09, 2026*). Click it to choose another period. All figures and charts of the dashboard are calculated for this period.

!!!info Which work orders are counted?
For work orders and requests, the period applies to their **creation date**: a dashboard on *November* counts the work orders **created** in November, even if they are completed later.
!!!

**The ⓘ icons.** Hover the ⓘ next to a block title to read how its figures are calculated.

**Click to see the details.** On many blocks (for example the numbers of the **Status Report**), click a figure or a part of a chart to open the list of the work orders behind it.

**Hover the charts.** Hover a bar or a point to see its exact value.

## Who can see the Statistics

The **Statistics** menu appears only:

- if the user's **role** gives access to analytics (see [Roles](../initial-setup-and-configuration/setting/roles-setting.md));
- and if your **plan** includes analytics.

!!!tip Reliable data, reliable dashboards
The dashboards are only as good as the data entered in the work orders: **due dates**, **estimated durations**, **time** logged, **parts** and **costs**, **downtimes** on assets. Ask your technicians to fill them in, or make them required (see [Work Orders settings](../initial-setup-and-configuration/setting/features/work-orders.md#configure-fields)).
!!!

To build your own reports, export the data to a spreadsheet. See [Doing Own Analytics Using Exported Data](../doing-own-analytics-using-exported-data.md).
