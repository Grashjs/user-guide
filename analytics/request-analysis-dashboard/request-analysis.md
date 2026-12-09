---
label: Request Analysis
order: 40
---

# Request Analysis

**Path:** left sidebar › **Statistics** › **Requests** › **Request Analysis**

The **Request Analysis** dashboard shows the [requests](../../workflows-management/work-requests/introduction.md) created during the period: how many were approved, rejected or are still waiting, and how fast they are resolved.

![The Request Analysis dashboard](../../static/img/image152.png)

## The numbers

| Figure | What it means |
|---|---|
| **Approved Requests (%)** | Requests approved, that is turned into a work order, with their share of the total. |
| **Pending Requests (%)** | Requests still waiting for a decision. |
| **Cancelled Requests (%)** | Requests **rejected**. |
| **Average Cycle Time** | Average number of days between the creation and the completion of the work orders created from requests (only the completed ones). |
| **Total** | Number of requests created in the period. |

## The charts

| Chart | What it shows |
|---|---|
| **Requests by Priority** | The requests by priority: **High**, **Medium**, **Low**, **None**. |
| **Grouped by Category** | The requests by category. |
| **Resolution rate** | For each date: the requests **received** (**Count**, not rejected), those **resolved** (their work order is complete), and the **resolution rate** in % (line). Hover a date to see the values. |
| **Requests trends** | The evolution of the **Average Cycle Time** in days. |

## How to use this dashboard

- Many **Pending** requests: decisions take too long. Check who can approve (see [Approve or reject a request](../../workflows-management/work-requests/creating-a-work-request.md#approve-or-reject-a-request)).
- Many **Cancelled** requests: requesters may not know what to report. Explain it, or adjust the [request form](../../initial-setup-and-configuration/setting/features/requests.md#configure-fields).
- A low **Resolution rate** or a rising **Average Cycle Time**: requests wait too long before being solved. Your requesters notice it.
