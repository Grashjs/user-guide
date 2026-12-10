---
label: Viewing Work Orders
order: 100
---

# Viewing work orders

**Path:** left sidebar › **Work Orders**

## Toolbar

![Toolbar of the Work Orders page](../../../static/img/rev6/image94.png)

| Element | What it does |
|---|---|
| **List View** / **Calendar View** / **Workload View** | Show the work orders as a table, on a calendar or as a workload plan per user. **Column View** is shown but not available yet. |
| Funnel icon | Opens **More Filters**. See [More Filters](#more-filters). |
| **None, Low, Medium, High** | Filters by priority. See [Priority and status filters](#priority-and-status-filters). |
| **Open, In Progress, On Hold** | Filters by status. By default, complete work orders are hidden. |
| **Search** | Searches the work orders by the text you type. |
| **⋮** (three dots) | Opens **Export work orders** and **Export cost and time**. See [Export and import](#export-and-import). |
| **+ Work Order** | Opens the form to create a work order. See [Creating a Manual Work Order](creating-a-manual-work-order.md). |
| **▾** (arrow next to + Work Order) | Opens **Import from a spreadsheet or CSV**. |

## List View

The table shows, for each work order: **ID**, **Status**, **Title**, **Priority**, **Description**, **Assigned To**, **Location Name**, **Location Address**, **Category**, **Asset Name**, **Due Date**, **Days Since Creation**, **Files**, **Requested By** and more. Scroll to the right to see all the columns.

- The **status** is shown with a colored dot: grey for *Open*, green for *In Progress*, orange for *On Hold*.
- The **priority** is shown with a colored tag: *High* (red), *Medium* (orange), *Low* (blue), *None*.

Click a row to open the work order. See [Using The Timer and Work Orders Status Effectively](editing-work-orders/using-timer-effectively.md).

## Priority and status filters

Click the priority filter (**None, Low, Medium, High**) and check the priorities to show.

![The priority filter](../../../static/img/rev6/image100.png)

Click the status filter (**Open, In Progress, On Hold**) and check the statuses to show. Check **Complete** to see the finished work orders too.

![The status filter](../../../static/img/image266.png)

## More Filters

Click the **funnel** icon to open **More Filters**.

![More Filters: Type, Asset, Category, Team, Location, People, Archived](../../../static/img/rev6/image101.png)

| Group | Filters |
|---|---|
| General | **Type**: *All*, *Reactive* (created manually or from a request) or *Preventive* (created by a preventive maintenance), **Asset**, **Category**, **Team**, **Location** |
| People | **Created By**, **Completed By**, **Primary Worker**, **Additional Workers**, **Contractor** |
| Archived | Check **Archived** to see the archived work orders, which are hidden by default. See [Archiving a work order](printing-and-archiving-a-work-order.md#archive-a-work-order). |
| Dates | **Due Date**, **Date created**, **Completed On**, **Updated At** (date ranges) |

Click **Save** to apply the filters, or **Reset** to clear them.

![The Dates filters and the Save and Reset buttons](../../../static/img/image265.png)

You can combine filters. For example: the work orders of the *Electrical Team*, created last month, on the asset *HVAC-001*.

## Calendar View

Click **Calendar View** to see the work orders on a calendar.

![The Calendar View, week display](../../../static/img/rev6/image96.png)

- Each work order is placed on its **Expected start date**, or on its **Due Date** if it has no expected start date.
- Its color shows its **priority**: red for *High*, orange for *Medium*, blue for *Low*, purple for *None*. Complete work orders are grey.
- The next occurrences of [preventive maintenance](../../preventive-maintenance-pm/definition.md) are shown too.
- Today is highlighted in light yellow.

| Control | What it does |
|---|---|
| **←** / **→** | Previous or next period. |
| Calendar icon (between the arrows) | Back to today. |
| Funnel icon | Filters the calendar. |
| Four icons (top right) | Choose the display: **month**, **week**, **day** or **list** (agenda of the week). |

**Click a day or a time slot** to create a work order with this date as its due date.

Click a work order on the calendar to open it.

## Workload View

The **Workload View** shows, for each day of the week, how busy each user is, and lets you schedule work orders by drag and drop.

![The Workload View](../../../static/img/image268.png)

| Block | What it shows |
|---|---|
| **This Week**, **←** / **→** | The week displayed (here *7 Dec – 13 Dec, 2026*). |
| **Users** (top right) | Choose the users or teams to display. |
| **Total Resource Capacity** | For each day, the percentage of the working time of the displayed users that is already planned. |
| **Unscheduled Work Orders** | Work orders not complete that have no expected start date, no estimated duration or nobody assigned. The counters show them by status (**On Hold**, **In Progress**, **Open**), plus **Overdue** and **Due Soon** (due within 2 days). Click a counter to see the work orders. |
| **User Capacity** | For each user and each day, a bar of the planned time and the time left, for example *0h00 left*. |

**To schedule a work order:** drag it from **Unscheduled Work Orders** and drop it on a user and a day. Atlas sets this user as **Primary Worker** and this day as **Expected start date**. If the work order has no estimated duration, Atlas asks for one first. If the user does not have enough time left that day, Atlas refuses and shows the minutes available.

!!!info Working hours
The capacity of each user comes from their **working hours**. A user with no working hours shows *0h00 left* every day. See [Set working hours](../../../initial-setup-and-configuration/people-and-teams-configuration/people-configuration.md#set-working-hours).
!!!

!!!info Availability
The **Workload View** is available only if your plan includes resource planning, and only for users who can view the work orders of others and the **People & Teams**.
!!!

## Export and import

Click **⋮** (three dots) to export:

![The export options](../../../static/img/image260.png)

| Option | Result |
|---|---|
| **Export work orders** | A CSV file with all the work orders. |
| **Export cost and time** | A CSV file with the costs and the time logged on the work orders. |

To create many work orders from a spreadsheet, click the **▾** arrow next to **+ Work Order**, then **Import from a spreadsheet or CSV**. The import works like the [import of assets](../../../assets-management/adding-new-asset/importing-from-a-template.md).

![The Import from a spreadsheet or CSV option](../../../static/img/image261.png)
