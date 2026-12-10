---
label: Managing PM
order: 1
---

# Managing preventive maintenance

**Path:** left sidebar › **Preventive Maintenance**

## Accessing Preventive Maintenance

In the left sidebar, click **Preventive Maintenance**.

![The Preventive Maintenance entry in the left sidebar](../../static/img/image120.png)

## The list of preventive maintenances

![The Preventive Maintenance page](../../static/img/image121.png)

| Element | What it does |
|---|---|
| **None, Low, Medium, High** | Filters by priority of the work orders. |
| **Search** | Searches by the text you type. |
| **⋮** (three dots) | **Export**: downloads a CSV file of your preventive maintenances. |
| **+ Create Trigger** | Creates a preventive maintenance. See [Create a preventive maintenance](#create-a-preventive-maintenance). |
| **▾** (arrow next to + Create Trigger) | **Import from a spreadsheet or CSV**. The import works like the [import of assets](../../assets-management/adding-new-asset/importing-from-a-template.md). |

The table shows, for each preventive maintenance:

| Column | Meaning |
|---|---|
| **ID** | Number of the preventive maintenance, for example *PM000001*. |
| **Name** | Name of the trigger, used to recognize the schedule, for example *Weekly Generator Check*. |
| **Work Order Title** | Title of the work orders it creates, for example *Generator Checkup*. |
| **Priority** | Priority of the work orders. |
| **Description** | Description of the work orders. |
| **Next Work Order** | Date of the next work order. Click the header to sort by this date. |
| **Worker**, **Assigned To** | Primary worker and other people of the work orders. |
| **Location Name**, **Category**, **Asset Name** | Location, category and asset of the work orders. |

!!!info Name or Work Order Title?
The **Name** identifies the schedule in this list (*Quarterly HVAC Inspection*). The **Work Order Title** is what technicians see on each work order created (*HVAC Inspection*).
!!!

The priority filter works like the one of work orders:

![The priority filter](../../static/img/image271.png)

The **⋮** and **▾** menus:

![The Export option](../../static/img/image269.png)

![The Import from a spreadsheet or CSV option](../../static/img/image270.png)

## Create a preventive maintenance

1. Click **+ Create Trigger** (top right).
2. The **Schedule Work Order** form opens. It has two parts: **Trigger Configuration** (when) and **Work Order Configuration** (what).

![The Schedule Work Order form: Trigger Configuration and first fields of the work order](../../static/img/image123.png)

### Trigger Configuration

| Field | Description |
|---|---|
| **Trigger Name** * | Name of the schedule. Make it say what, on what and how often, for example *Monthly Conveyor Belt Inspection*. |
| **Based on** * | **Scheduled date**: the work orders are created at fixed dates, whether the previous one is finished or not. **Completed on**: the next work order is created a given time **after the previous one is completed**. See [Scheduled date or Completed on?](#scheduled-date-or-completed-on) |
| **Starts On** * | Date and time of the first work order. The following ones keep the same time of day. |
| **Ends On** | Date after which no more work orders are created. Leave it empty for a schedule without end. |
| **Frequency** * and unit | Every how many **Days**, **Weeks**, **Months** or **Years**. The frequency must be greater than 0. See [Annex 1: Frequency for a PM task](../../tips-annexes/annex-1-frequency-for-a-pm-task.md). |
| **On** | Only with **Weeks** and **Scheduled date**: the day(s) of the week, for example *Thursday*. Required in this case. |

### Work Order Configuration

These fields describe the work order that Atlas creates at each date. Most of them work like in a manual work order: see [Creating A Manual Work Order](../work-order/managing-manual-work-orders/creating-a-manual-work-order.md#fill-in-the-form).

![Work Order Configuration: Due Date delay, Asset, people](../../static/img/image272.png)

| Field | Description |
|---|---|
| **Title** * | Title of each work order created. |
| **Description** | Instructions for the technician. |
| **Location** | Where the work is done. |
| **Due Date delay** | Number of **days** between the creation of the work order and its due date. For example *4*: a work order created on June 1 is due on June 5. It is not the duration of the job. |
| **Asset** * | The asset to maintain. **Required** for a preventive maintenance. |
| **Priority**, **Estimated Duration in Hours**, **Category** | As in a manual work order. |
| **Primary Worker**, **Team** | Who will receive the work orders. |
| **Image**, **Files** | Pictures and documents copied on each work order. |
| **Requires Signature** | Each work order will need a signature to be completed. |
| **Tasks** | The steps to fill in at each occurrence, often a [checklist](../../initial-setup-and-configuration/setting/checklist-setting.md). The **Add Tasks** window is the same as for work orders: see [Add tasks](../work-order/managing-manual-work-orders/creating-a-manual-work-order.md#add-tasks). |

Custom fields of work orders appear in the form only if they have the option **Copy the values of this field on repeating Work Orders**. See [Work Orders settings](../../initial-setup-and-configuration/setting/features/work-orders.md#custom-fields).

3. Click **Add** at the bottom of the form.

![Requires Signature, Tasks and the Add button](../../static/img/image273.png)

### Scheduled date or Completed on?

| | **Scheduled date** | **Completed on** |
|---|---|---|
| When is the next work order created? | At a fixed date: Starts On + frequency, + frequency… | Frequency after the **completion** of the previous work order. |
| If a work order is late | The next one is created anyway, at its date. | The next one waits: it is created only once the previous one is completed. |
| Choose it for | Legal or calendar inspections (every January, every Monday). | Work that depends on the last intervention (every 3 months after the last oil change). |
| Example | Every 2 weeks on Thursday, starting Dec 5: Dec 5, Dec 19, Jan 2… | Every 30 days: completed on March 10 → next on April 9. |

## Example

A coordinator schedules an alignment check on a conveyor:

| Setting | Value |
|---|---|
| Based on | Scheduled date |
| Starts On | June 1, 2024, 12:00 |
| Frequency | 9 Days |
| Due Date delay | 4 |
| Estimated Duration in Hours | 2 |
| *Pre-work order notifications* (General settings) | 2 days |

What happens:

| Date | Event |
|---|---|
| May 30, 12:00 | The assigned technician and the administrators receive a reminder email: a work order is coming in 2 days. |
| June 1, 12:00 | Atlas creates the work order. |
| June 5, 12:00 | Due date (June 1 + 4 days). Not complete after this date, the work order is **overdue**. |
| June 10, 12:00 | Atlas creates the next work order (June 1 + 9 days). |

The number of days of the reminder is set by an administrator in **Pre-work order notifications for scheduled ones**. See [General Settings](../../initial-setup-and-configuration/setting/general-settings.md#the-settings).

## Preventive maintenance details

Click a preventive maintenance in the list to open its panel.

![The panel of a preventive maintenance](../../static/img/image122.png)

| Element | What it shows or does |
|---|---|
| Name and **Paused** | The name of the trigger. **Paused** appears when the schedule is stopped (see [Paused preventive maintenance](#paused-preventive-maintenance)). |
| **Details** tab | **Trigger details** (Based on, Starts On, Frequency, for example *Every 2 weeks on Thursday*, Created By) and **Work Order details** (Title, Description, Priority, Due Date delay, Estimated Duration, Category, Asset, Assigned To…). |
| **Recent Work Orders** tab | The work orders already created by this preventive maintenance. Click one to open it. |
| **⋮** | **Copy** and **Trigger Work Order**. |
| Pencil | Edits the preventive maintenance. |
| Trash | Deletes the preventive maintenance. |

### The ⋮ menu

![The menu: Copy and Trigger Work Order](../../static/img/image274.png)

| Action | What it does |
|---|---|
| **Copy** | Opens the form filled in with this preventive maintenance, to create a similar one (another asset, another frequency…). |
| **Trigger Work Order** | Creates a work order **now**, without waiting for the next date. Useful to do the maintenance earlier. |

## Edit a preventive maintenance

1. Open the preventive maintenance and click the **pencil**.
2. The **Edit Work Order Trigger** form opens with the current values. Change the schedule (for example the frequency, or the days in **On**) or the work order template.

![The Edit Work Order Trigger form: Frequency and On](../../static/img/image275.png)

3. Click **Save**.

![The Tasks line and the Save button](../../static/img/image276.png)

The changes apply to the **next** work orders. The work orders already created are not changed: edit them one by one if needed (see [Editing and reassigning a work order](../work-order/managing-manual-work-orders/editing-work-orders/reassign-work-order.md)).

## Paused preventive maintenance

Atlas **pauses** a preventive maintenance automatically when its **last 5 work orders** were all left untouched (nobody changed their status or worked on them). This avoids filling the list with work orders that nobody handles. **Paused** then appears under its name, and no more work orders are created.

**To restart it:** open it, click the **pencil**, check the settings, and click **Save**. Saving reactivates the schedule.

A preventive maintenance also stops after its **Ends On** date.

## Work orders created by a preventive maintenance

The work orders created by a preventive maintenance are normal work orders: carry them out, print or archive them as described in [Managing Manual Work Orders](../work-order/managing-manual-work-orders/readme.md).

- In the list of work orders, filter them with **More Filters** › **Type** › **Preventive**. See [More Filters](../work-order/managing-manual-work-orders/viewing-work-orders.md#more-filters).
- The next occurrences also appear in the [Calendar View](../work-order/managing-manual-work-orders/viewing-work-orders.md#calendar-view).
- When such a work order is completed and the PM is based on **Completed on**, Atlas schedules the next one.

## Permissions and notifications

**Permissions.** Creating, editing and deleting preventive maintenances depends on the user's **role** (see [Roles](../../initial-setup-and-configuration/setting/roles-setting.md)). The work orders created follow the rules of work orders: see [Work Order Permissions and Notifications](../work-order/managing-manual-work-orders/work-order-permissions-and-notifications.md).

**Notifications.** The assigned users are notified:

- a few days **before** each work order, by email, if **Pre-work order notifications for scheduled ones** is set (see [Example](#example)). The administrators (users who can view the **Settings**) receive this reminder too;
- when each work order is **created**, like for any new work order (in the app, on mobile and by email).

!!!info Availability
Preventive maintenance requires a plan that includes it.
!!!
