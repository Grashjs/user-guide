---
label: Checklist Setting
order: 7
---

# Checklist Setting

A **checklist** is a reusable list of **tasks** that technicians fill in when they carry out a work order: checks, measurements, notes, meter readings… Create a checklist once, then add it to as many work orders or preventive maintenance schedules as you need. Every technician then follows the same steps, in the same order.

**To open the checklists:** click **Settings** in the side menu, then the **Checklists** tab.

[!badge variant="warning" text="Administrators only"]

The **Checklists** tab lists the checklists of your company, with their **Name**, **Description**, **Category** and number of **Tasks**. If there are none yet, the table shows *No Content*.

![The Checklists tab](../../static/img/image23.png)

!!!info Plan required
Checklists depend on your subscription plan. If your plan doesn't include them, Atlas shows *Please Upgrade to use Checklists*.
!!!

## Create a checklist

1. Click **Create Checklist**. The **Create Checklist** window opens on the **Edit** tab.
2. In **Name**, type the name of the checklist, for example *Monthly pump inspection*. This field is required.
3. In **Description**, explain what the checklist is for, for example *Monthly checks on centrifugal pumps*.
4. In **Category**, type a category, for example *Preventive inspection*. This is free text, to help you sort your checklists. It is not linked to the **Categories** menu.
5. Add the tasks with **+ Task** (see below).
6. Click **Save Checklist**.

![The Create Checklist window](../../static/img/image24.png)

## Add tasks

1. Click **+ Task**. A new task line appears.
2. Type the name of the task, for example *Check for leaks*.
3. In the list on the right, choose the **task type**: it defines what the technician enters.

![The list of task types](../../static/img/image25.png)

| Task type | What the technician enters | Example |
|---|---|---|
| **Sub-task Status** | A status: **Open**, **In Progress**, **On Hold** or **Complete** | *Replace the filter* |
| **Text Field** | Free text | *Notes* |
| **Number Field** | A number | *Bearing temperature (°C)* |
| **Inspection Check** | **Pass**, **Flag** or **Fail** | *Check for leaks* |
| **Multiple Choices** | One option from a list you define. Type each option on its own line. | *Vibration level*: Normal / High / Critical |
| **Meter Reading** | A new reading for a meter that you select | *Compressor running hours* |

You can mix task types in the same checklist. To **reorder** the tasks, drag them by their handle (⋮⋮). To **remove** a task, click the red **–** button next to it.

!!!tip Blank tasks
When you save, Atlas can offer to **remove blank tasks** (tasks without a name) and **blank options** (empty choices of a Multiple Choices task).
!!!

### Assign a user or an asset to a task

For some tasks, you may want to name the person responsible or the equipment concerned.

1. Click the **⋮** button at the end of the task line.
2. Choose **Assign User** to assign the task to a specific user, or **Assign Asset** to link it to a specific asset.

![The task menu, with Assign User and Assign Asset](../../static/img/image27.png)

For example, assign the task *Lubricate the bearings* to the technician trained for it, or link *Check the motor* to the motor asset.

### Reuse an existing checklist

To add the tasks of an existing checklist to the one you are editing:

1. Click **+ Checklist**. A **Select Checklist** list appears.
2. Choose the checklist to reuse. Its tasks are added to the current checklist.

![The Select Checklist list](../../static/img/image26.png)

For example, build a *Quarterly pump overhaul* checklist that starts with all the tasks of *Monthly pump inspection*, then add the quarterly tasks.

## Preview a checklist

Click the **Preview** tab to see the checklist as technicians will see it in a work order. Each task shows its input (list, number, text…) and buttons to **add notes** and **add files**.

The preview is only a display: what you enter there is not saved. Click **Edit** to go back to editing.

![The Preview tab](../../static/img/image28.png)

## Edit or delete a checklist

- **Edit**: click the checklist's line in the list. The **Edit Checklist** window opens, with the same tabs and buttons. Make your changes, then click **Save Checklist**.
- **Delete**: click the red bin icon in the **Actions** column, then confirm.

![A saved checklist in the list](../../static/img/image29.png)

## Use a checklist

Once saved, a checklist can be added to:

- a **work order**, so the technician fills in the tasks while doing the job;
- a **preventive maintenance** schedule, so every work order it creates comes with the checklist.

A workflow can also add a checklist automatically, with the **Add checklist** action. See [Workflows](features/workflows.md).
