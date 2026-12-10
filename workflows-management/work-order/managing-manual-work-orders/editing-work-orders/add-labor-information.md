---
label: Add Labor Information
order: 60
---

# Adding time (labor)

**Path:** left sidebar › **Work Orders** › click a work order › **Details** › **Labors** › **Add Time**

The **Labors** block lists the time spent on the work order: the time counted by the [timer](using-timer-effectively.md#the-timer) and the time added by hand. When the user has an **hourly rate**, Atlas also calculates the **labor cost**.

Add time by hand when the timer was not used, for example:

- extra hours because of an unexpected complication;
- overtime to finish an urgent job;
- travel time to a remote site.

![The Add Time button in the Labors block](../../../../static/img/rev6/image109.png)

1. In the **Labors** block, click **Add Time**.
2. In the **Add Time** window, fill in:

| Field | Description |
|---|---|
| **Assigned To** | The user who did the work. |
| **Hourly Rate** | Cost of one hour of this user. Labor cost = hourly rate × duration. |
| **Include this time in the total time** | On: the time counts in the total time of the work order. Off: it is recorded for information only (for example administrative time). |
| **Work Started At** | Date and time the work started. |
| **Category** | Type of time, for example *Travel* or *Repair*. See [Timer Categories](../../../../initial-setup-and-configuration/configurations/categories-configuration.md#timer-categories). |
| **Hours** * / **Minutes** * | Duration of the work. Required. |

3. Click **Add**.

The time appears in the **Labors** block. Use the edit and delete icons of an entry to change or remove it.

!!!info Labor cost in the total cost
The labor cost is added to the total cost of the work order only if **Include labor cost in the total cost** is on. See [Work Orders settings](../../../../initial-setup-and-configuration/setting/features/work-orders.md#preferences).
!!!
