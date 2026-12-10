---
label: Status Report
order: 40
---

# Status Report

**Path:** left sidebar › **Statistics** › **Work Orders** › **Status Report**

The **Status Report** gives a quick overview of the work orders **created during the selected period**: how many, in which status, how much work remains and how much time was spent. For the period and the general rules, see [Statistics](../index.md#how-all-dashboards-work).

![The Status Report dashboard](../../static/img/image142.png)

## The numbers

| Figure | What it means |
|---|---|
| **Count** | Number of work orders created in the period. |
| **Complete** | Number of them that are completed. |
| **Compliant** | Number of completed work orders that were completed **before their due date**. |
| **Average Cycle Time (Days)** | Average number of days between the creation and the completion of the completed work orders. |
| **MTTA** | *Mean Time To Acknowledge*: average number of **hours** between the creation of a work order and the first action on it (a status change, a part added…). It shows how fast your team reacts. |

Click a figure to see the list of the work orders concerned.

## Work Order Status (donut)

![The Work Order Status donut](../../static/img/image143.png)

The share of the **work orders not yet completed** by status: **Open** (grey), **In Progress** (green), **On Hold** (orange). In this example, 60 % are still *Open*. Click a part of the donut to see these work orders.

## Work Remaining

![The Work Remaining chart](../../static/img/image144.png)

The work orders **not yet completed**, by priority:

- the **bars** (left axis) give their number for **High**, **Medium**, **Low** and **None**;
- the **line** (right axis) gives their total **estimated duration in hours**.

It shows how much work is waiting and how urgent it is. Click a bar to see the work orders.

## Work Order Status (by day)

The large chart below shows, for each day of the period, the number of work orders in each status (**Complete**, **On Hold**, **In Progress**, **Open**). Use it to see whether the backlog grows or shrinks.

## Hours Worked

![The Hours Worked block](../../static/img/image145.png)

| Figure | What it means |
|---|---|
| **Estimated Hours** | Sum of the **estimated durations** of the work orders of the period. |
| **Total time spent (Hours)** | Sum of the **time logged** (timer and added time) on these work orders. |
| **Estimation accuracy ratio** | Estimated hours ÷ time spent. **1** = perfect estimates. **Above 1** = the jobs took less time than estimated (here 22 ÷ 2 = 11). **Below 1** = the jobs took longer than estimated. |

## How to use this dashboard

| What you see | What to do |
|---|---|
| **Complete** much lower than **Count** | The team does not keep up: check the workload and the priorities. |
| **Compliant** much lower than **Complete** | Work orders are completed late: check that due dates are realistic. |
| High **MTTA** | Work orders wait before anyone acts: check notifications and assignments. |
| Many **High** priority work orders in **Work Remaining** | Re-plan the work or add resources. |
| **Estimation accuracy ratio** far from 1 | Improve the estimated durations, or check that technicians log their time. |
