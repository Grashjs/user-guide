---
label: Managing Meters
order: 1
---

# Managing meters

**Path:** left sidebar › **Meters**

## Accessing Meters

In the left sidebar, click **Meters**.

![The Meters entry in the left sidebar](../../static/img/image125.png)

## The list of meters

![The Meters page](../../static/img/image126.png)

| Element | What it does |
|---|---|
| **Search** | Searches the meters by the text you type. |
| **⋮** (three dots) | **Export** (a CSV file of your meters) and **Import**. |
| **+ Meter** | Creates a meter. See [Create a meter](#create-a-meter). |
| **▾** (arrow next to + Meter) | **Import from a spreadsheet or CSV**. The import works like the [import of assets](../../assets-management/adding-new-asset/importing-from-a-template.md). |

The table shows, for each meter:

| Column | Meaning |
|---|---|
| **Name** | Name of the meter, for example *Generator Hours*. |
| **Next Reading Due** | Date of the next reading. A red **PAST DUE** tag means a reading can be entered now: the meter has no reading yet, or the reading date has come. |
| **Unit of Measurement** | Unit of the readings, for example *hours* or *km*. |
| **Last Reading** | Date of the last reading. |
| **Location**, **Asset** | Where the meter is and the asset it measures. |
| **Created By**, **Date Created** | Who created the meter and when. |

Click a meter to open it. See [Meter details](#meter-details).

## Create a meter

1. Click **+ Meter** (top right).
2. Fill in the **Add Meter** form.

![The Add Meter form](../../static/img/image129.png)

| Field | Description |
|---|---|
| **Name** * | Name of the meter. Say what it measures and on what, for example *Pump 3 Flow* or *Boiler Temperature*. |
| **Unit** * | Unit of the readings: *hours*, *km*, *liters*, *°C*, *bar*, *kWh*, *cycles*… |
| **Update Frequency** * | Every how many **days** a reading must be taken. For example *4*: one reading every 4 days. |
| **Category** | Category of the meter. See [Meter Categories](../../initial-setup-and-configuration/configurations/categories-configuration.md#meter-categories). |
| **Image** | A picture of the meter, to find it easily. |
| **Location** | Where the meter is installed. |
| **Asset** * | The asset the meter measures. Required. |
| **Workers** | The users who take the readings. They receive a notification when the meter is assigned to them, and when a trigger creates a work order. |

3. Click **Add**.

A new meter shows **PAST DUE** until its first reading.

## Meter details

Click a meter in the list to open its panel.

![The panel of a meter](../../static/img/image127.png)

| Element | What it shows or does |
|---|---|
| **Details** / **History** | The meter information, or the list of all its readings. See [History of readings](#history-of-readings). |
| Date range (for example *Dec 02, 2026 to Dec 09, 2026*) | Period of the chart of readings shown below. Click it to change the period. *No data* means no reading in this period. |
| **Reading** and **Add Reading** | Enter a new reading. See [Enter a reading](#enter-a-reading). |
| **Meter details** | **Asset name**, **Reading Frequency** (for example *Every 4 days*), **Category**, and the location and assigned workers when filled in. |
| **Work Order Triggers** and **+ Add Trigger** | The rules that create work orders from the readings. See [Create a work order trigger](#create-a-work-order-trigger). |
| Pencil / copy / trash icons | Edit, copy or delete the meter. |

## Enter a reading

1. Open the meter.
2. In **Reading**, type the value read on the counter, for example *1250*.
3. Click **Add Reading**.

The reading is saved with the date and the user who entered it. It also appears in the **Meters** tab of the asset (see [Asset Details](../../assets-management/asset-details.md#meters-tab)).

!!!warning One reading per period
You cannot enter a new reading before the end of the **Update Frequency**. For example, with a frequency of 4 days and a last reading on Monday, the next reading is possible from Friday. Before that, Atlas refuses the reading with *The update frequency has not been respected*.
!!!

The next reading date is the date of the last reading plus the **Update Frequency**. For example: last reading on January 1, frequency 30 days → next reading due on January 31.

### History of readings

Click the **History** tab to see all the readings of the meter: value, date and author. You can **edit** a reading (to correct a typo) or **delete** it.

## Create a work order trigger

A trigger creates a work order **automatically** when a reading is above or below a value. For example: when *Generator Hours* is greater than *250*, create a *Generator oil change* work order.

1. Open the meter and click **+ Add Trigger** (under **Work Order Triggers**).
2. Fill in the **Add Work Order Trigger** form.

![The Add Work Order Trigger form: Trigger Name, condition and value, work order](../../static/img/image131.png)

| Field | Description |
|---|---|
| **Trigger Name** * | Name of the rule, for example *Oil change at 250 h*. |
| **When Meter Reading is** * | **Greater than** or **Lower than**. |
| **Value** * | The threshold, in the unit of the meter (here *hours*). |
| **Work Order Configuration** | The work order to create: **Title** *, Description, Location, **Asset** *, Priority, Due Date, Expected start date, Estimated Duration, Category, Primary Worker, Team, Image, Files. These fields work like in a [manual work order](../work-order/managing-manual-work-orders/creating-a-manual-work-order.md#fill-in-the-form). |

3. Click **Add** at the bottom of the form.

![The Add button of the trigger form](../../static/img/image279.png)

The trigger appears under **Work Order Triggers**. You can add several triggers to the same meter (for example one at *Greater than 250* and one at *Lower than 10*).

### What happens when a reading meets the condition

When a reading is entered and meets the condition of a trigger (for example a reading of *260* with *Greater than 250*):

1. Atlas **creates the work order** described in the trigger.
2. The **workers** of the meter receive a notification, and the people assigned to the work order are notified like for any new work order.

!!!info Every matching reading creates a work order
The check is done at **each reading**. If the next reading is still above the threshold, Atlas creates **another** work order. After the maintenance, reset the counter if possible, or edit the trigger value (for example from 250 to 500).
!!!

### Edit or delete a trigger

Under **Work Order Triggers**, use the pencil next to a trigger to open **Edit Work Order Trigger**, change it and click **Save**. Use the trash icon to delete it.

## Edit a meter

1. Open the meter and click the **pencil**.
2. The **Edit Meter** form opens with the same fields as the creation form. Change what you need, for example the **Update Frequency**.
3. Click **Save**.

![The Edit Meter form](../../static/img/image134.png)

Users newly added in **Workers** receive a notification.

## Copy a meter

Use it to create the same meter on another asset (for example *Hours* on each generator).

1. Open the meter and click the **copy** icon.
2. A **Copy Meter** form opens, filled in with the information of the original meter.
3. Change the **Name** and the **Asset**, then click **Add**.

![The Copy Meter form](../../static/img/image278.png)

## Delete a meter

Open the meter, click the **trash** icon and confirm.

## Work orders created by meters

The work orders created by triggers are normal work orders: find them in **Work Orders**, and carry them out as described in [Managing Manual Work Orders](../work-order/managing-manual-work-orders/readme.md).

## Permissions

Creating, editing and deleting meters, and entering readings, depend on the user's **role**. See [Roles](../../initial-setup-and-configuration/setting/roles-setting.md).

!!!info Availability
Meters require a plan that includes them.
!!!
