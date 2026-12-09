---
label: Work Order Completion And Feedback
order: 30
---

# Completing a work order: feedback and signature

**Path:** left sidebar › **Work Orders** › click a work order › status › **Complete**

## Complete a work order

1. Open the work order and click its status (under **Details**).
2. Choose **Complete**.
3. If a **Close Work Order** window opens, fill it in (see below) and click **Close**.

![The Close Work Order window](../../../../static/img/rev6/image127.png)

The **Close Work Order** window opens only when it is needed:

| Field | When it appears |
|---|---|
| **Feedback** (required) | When **Ask for feedback when Work Order is closed** is on in the [Work Orders settings](../../../../initial-setup-and-configuration/setting/features/work-orders.md#preferences). Describe the work done, the problems met, the root cause, your recommendations for next time. |
| **Signature** (required) | When the work order has **Requires Signature** on. Sign in the box. Signature requires a plan that includes it. |

## Completion requirements

Your administrator can require some information before a work order can be completed (see [Completing A Work Order](../../../../initial-setup-and-configuration/setting/features/work-orders.md#completing-a-work-order)):

| Requirement | What must be done before **Complete** |
|---|---|
| **Files** | At least one file attached to the work order or to a comment. |
| **Tasks** | Every task has an answer. |
| **Time** | At least one time entry in **Labors**. |
| **Parts** | At least one part added. |
| **Cost** | At least one additional cost added. |

If something is missing, Atlas shows a message and the status does not change.

## What happens when a work order is completed

- The **timer stops** if it was running.
- Atlas records **who** completed it (**Completed By**) and **when** (**Completed On**).
- If the work order is linked to an **asset** and it was the last work order not complete on this asset, the asset's **downtime stops** and the asset goes back to **Operational**. See [Asset Status and Downtimes](../../../../assets-management/asset-status-and-downtimes.md).
- If the work order comes from a **preventive maintenance**, the next occurrence is scheduled.
- If it comes from a **request**, the requester can be notified of the status change.
- The administrators (users who can view the **Settings**) receive a notification.
- [Workflows](../../../../initial-setup-and-configuration/setting/features/workflows.md) that start *when a work order is closed* run.

By default, complete work orders are hidden from the list. To see them, check **Complete** in the [status filter](../viewing-work-orders.md#priority-and-status-filters).
