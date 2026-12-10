---
label: Using The Timer and Work Orders Status Effectively
order: 100
---

# Carrying out a work order: details, status and timer

**Path:** left sidebar › **Work Orders** › click a work order

When a user is assigned a work order, they receive a notification (in the app, on mobile and by email). They open the work order to carry it out.

## The work order panel

Click a work order in the list: its panel opens on the right.

![The work order panel: priority, Details and Comments tabs, status, Run Timer, tasks](../../../../static/img/rev6/image110.png)

| Element | What it does |
|---|---|
| Priority tag (top left) | The priority of the work order, for example **HIGH PRIORITY**. |
| **Details** / **Comments** | The information of the work order, and its [comments](comments.md). |
| Status (under the tabs) | Shows and changes the status. See [Change the status](#change-the-status). |
| **Run Timer** | Starts the timer. See [The timer](#the-timer). |
| **⋮** | **Link**, **PDF Report**, **Email Contractors**, **Copy Work Order**, **Archive**. See [Printing and Archiving a Work Order](../printing-and-archiving-a-work-order.md). |
| Pencil | Edits the work order. See [Reassign Work Order](reassign-work-order.md). |
| Trash | Deletes the work order. |

The **Details** tab shows, from top to bottom:

1. the main information: **ID** (for example *WO000005*), **Estimated Duration in Hours**, **Category**, **Date created**, **Primary Worker**, **Created By**, **Assigned To**, and the location, asset and due date when they are filled in;
2. **Tasks**: the steps to fill in. See [Fill Out Checklists](fill-out-checklists.md);
3. **Labors**, **Additional Costs**, **Parts**, **Links** and **Files**. See [Add Labor Information](add-labor-information.md), [Add Additional Cost](add-additional-cost.md), [Add Parts](add-parts.md), [Link Work Order](link-work-order.md).

## A typical sequence

1. **Start the timer** when you start working.
2. **Fill in the tasks** as you go.
3. **Add the parts** you use, and any **additional costs**.
4. **Log extra time** if needed (for example time spent before starting the timer).
5. **Change the status** to **On Hold** if you must stop, and back to **In Progress** when you resume.
6. **Stop the timer** and set the status to **Complete** when the work is done. See [Stop Timer and Mark as Complete](stop-timer-and-mark-as-complete.md).

## The timer

Click **Run Timer** to start counting the time you spend on the work order. The button shows the time already counted, for example *Run Timer - 0:00*.

- When the timer starts, the status changes to **In Progress** automatically.
- While it runs, the button shows **Timer running**. Click it again to stop the timer.
- The counted time is added to **Labors** and to the total time of the work order.

!!!tip Measure the "wrench time"
Use the timer only for the time you actually work on the asset. Stop it during breaks, waits for parts or travel. Your reports then show the real repair time.
!!!

## Change the status

Click the status (under **Details**) and choose:

| Status | When to use it |
|---|---|
| **Open** | The work has not started. |
| **In Progress** | You are working on it. |
| **On Hold** | The work is paused: waiting for parts, an approval, an access, the next shift… |
| **Complete** | The work is done. See [Work Order Completion and Feedback](work-order-completion-and-feedback.md). |

Changing the status to **Open**, **On Hold** or **Complete** **stops the timer** if it is running.

Each status change is recorded in the [comments](comments.md), for example *Status: In Progress*.

### Examples

| Situation | What to do |
|---|---|
| A part is missing | Set **On Hold** (the timer stops). Set **In Progress** again when the part arrives. |
| End of your shift | Set **On Hold**, then [reassign](reassign-work-order.md) the work order to the next shift. |
| Safety incident during the job | Set **On Hold** until the area is safe again. |
