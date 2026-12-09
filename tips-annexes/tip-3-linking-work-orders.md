---
label: "Tip 3: Linking Work Orders"
order: 4
---

# Tip 3: When to link work orders

**Links** show how work orders depend on each other. To create one, open a work order and use **⋮** › **Link**, or **Link Work Orders** in the **Links** block. The steps and the list of link types are in [Link Work Order](../workflows-management/work-order/managing-manual-work-orders/editing-work-orders/link-work-order.md).

![The menu of a work order, with Link](../static/img/rev6/image130.png)

The links appear in the **Links** block of both work orders, with the status of the other one.

![A link shown in the Links block](../static/img/image154.png)

## Which link for which situation

| Situation | Link | Example |
|---|---|---|
| A job cannot start before another one is done | **Blocked by** / **Blocks** | *Replace the motor* is **blocked by** *Cut the power* (and *Cut the power* **blocks** *Replace the motor*). |
| The same problem was reported twice | **Duplicate of** / **Duplicated by** | Two operators report the same leak: link the second work order as a **duplicate of** the first, then archive it. |
| A large job is divided into smaller ones | **Split to** / **Split from** | A *Line overhaul* is **split to** *Mechanical part* and *Electrical part*. |
| Jobs are connected without dependency | **Related to** | *Repair the leak* and *Inspect the pipeline* on the same pipe. |

## Good practices

- **Shutdowns**: during a planned shutdown, link the work orders with **Related to** to coordinate the teams.
- **Emergencies**: when a breakdown blocks other jobs, use **Blocked by** and reschedule them.
- **Projects**: use **Split to** / **Split from** to follow a large project step by step.
