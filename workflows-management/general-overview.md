---
label: General Overview
order: 10
---

# Workflows management: overview

This part of the guide covers the **day-to-day maintenance work** in Atlas: how a need is reported, turned into a job, planned, carried out and closed.

## The four tools

| Tool | What it is | When to use it | Menu |
|---|---|---|---|
| [**Requests**](work-requests/introduction.md) | A need reported by anyone: *something is broken or needs attention*. | When an operator, an employee or a visitor notices a problem. | **Requests** |
| [**Work orders**](work-order/definition.md) | A job to do: what, where, on which asset, by whom, by when. Technicians record their time, parts, costs and tasks on it. | For any maintenance work, planned or not. | **Work Orders** |
| [**Preventive maintenance**](preventive-maintenance-pm/definition.md) | A schedule that creates work orders automatically at regular intervals (every 2 weeks, every 3 months…). | For periodic inspections and servicing. | **Preventive Maintenance** |
| [**Meters**](meters/definition.md) | Counters read on the assets (hours, km, temperature…). A trigger creates a work order when a reading crosses a threshold. | For maintenance based on the real use or condition of an asset. | **Meters** |

## How they fit together

Everything leads to a **work order**: it is the only place where the work is carried out and recorded.

| Where the work order comes from | Type of maintenance | Example |
|---|---|---|
| A user creates it by hand | **Reactive** (corrective) | A technician creates *Fix leaking pipe* after finding a leak. |
| A **request** is approved | **Reactive** | An operator reports *Office is too cold*; the manager approves it. |
| A **preventive maintenance** reaches its date | **Preventive** (time-based) | *Generator Checkup* is created every Monday. |
| A **meter** reading meets a trigger | **Condition-based** | *Generator Hours* goes above 250 h: *Oil change* is created. |

Once created, all work orders follow the same life cycle: **Open → In Progress → On Hold → Complete**. See [Using The Timer and Work Orders Status Effectively](work-order/managing-manual-work-orders/editing-work-orders/using-timer-effectively.md).

In the list of work orders, **More Filters › Type** separates *Reactive* work orders (created by hand or from a request) from *Preventive* ones (created by a preventive maintenance).

## Why it matters

- **Nothing is lost**: every need is recorded, from the request to the completed job.
- **The right person does the job**: each work order has a primary worker, a team, a due date and a priority.
- **Planning is easier**: preventive maintenance and the [Workload View](work-order/managing-manual-work-orders/viewing-work-orders.md#workload-view) show the work ahead.
- **Reports are reliable**: time, parts and costs recorded on work orders feed the asset statistics and the analytics.

!!!info Workflows management or Workflows?
This part of the guide is called *Workflows management* because it describes how maintenance work flows. It is different from the **Workflows** feature in the settings, which automates actions with *if… then…* rules (for example: when a request is approved, assign the work order to a team). See [Workflows](../initial-setup-and-configuration/setting/features/workflows.md).
!!!

## Order of the chapters

1. [Work orders](work-order/definition.md): the heart of the daily work.
2. [Preventive maintenance](preventive-maintenance-pm/definition.md).
3. [Meters](meters/definition.md).
4. [Requests](work-requests/introduction.md).
