---
label: Work Orders
order: 100
---

# Work Orders settings

The **Work Orders settings** let an administrator adapt work orders to the company: automatic assignment, notifications, costs, mobile display, and the fields of the work order form.

**To open them:** click **Settings** in the side menu, open the **Features** tab, then click **Set Preferences** on the **Work Orders** line.

[!badge variant="warning" text="Administrators only"]

The page has two parts: **Preferences** (switches) and **Customize Work order form** (links to Custom Fields and Configure fields).

![The Work Orders settings page](../../../static/img/image178.png)

## Preferences

Each preference is a switch: blue means **on**. Changes are saved immediately.

| Preference | When it is on | Default |
| --- | --- | :---: |
| **Auto-assign Work Orders** | New work orders are automatically assigned to the person who creates them. | Off |
| **Disable closed Work Order notifications** | Users are no longer notified when a work order that is already closed is updated. | Off |
| **Ask for feedback when Work Order is closed** | Users are asked to give feedback on the job done when they close a work order. | On |
| **Include labor cost in the total cost** | When a user logs time on a work order and has an hourly rate, the labor cost is added to the work order's total cost. | On |
| **Simplify Work Orders in the mobile app** | In the mobile app, the work order details hide the time controls, costs and parts. Useful for technicians who only need to carry out and close the work. | Off |

!!!tip Labor costs and hourly rates
**Include labor cost in the total cost** only works for users who have an **hourly rate**. The hourly rate is set on each user's profile in **People & Teams**.
!!!

## Custom Fields

**Custom fields** are fields that your company adds to the work order form, in addition to the standard fields. For example: *Machine serial number*, *Shift*, *Customer reference*.

**To open them:** in the Work Orders settings, under **Customize Work order form**, click **Custom Fields**.

![The Custom Fields page](../../../static/img/image179.png)

### Add a custom field

1. Click **Add Custom Field**.
2. In **Label**, type the name of the field, as users will see it. This field is required.
3. In **Field Type**, choose the type of value (see the table below).
4. Choose **Required** (users must fill the field to save the work order) or **Optional**.
5. Choose whether to **Copy the values of this field on repeating Work Orders** or **Do not copy**. Repeating work orders are the work orders created automatically by a preventive maintenance schedule.
6. Click **Add**.

![The Add Custom Field window](../../../static/img/image180.png)

| Field Type | What users enter | Example |
| --- | --- | --- |
| **Short Text** | A few words | Serial number |
| **Long Text** | A longer text, on several lines | Detailed observations |
| **Number** | A number | Machine hours |
| **Single Choice** | One option from a list that you define. Type each option and press **Enter** to add it. | Shift: Morning / Afternoon / Night |
| **Date** | A date | Warranty end date |
| **Date & Time** | A date and a time | Time of the incident |
| **Link** | A web address | Link to the machine manual |

### Manage custom fields

Once created, custom fields are listed on the **Custom Fields** page. From this list, you can:

- **Reorder** the fields: drag a field by its handle (⋮⋮). The order of the list is the order in the work order form.
- **Edit** a field: change its label, type or options, then click **Save**.
- **Delete** a field: Atlas asks you to confirm.

If no custom field exists yet, the page shows *No custom fields found*.

## Configure fields

**Configure fields** lets you decide, for each **standard field** of the work order, whether it is **Optional**, **Hidden** or **Required**.

**To open it:** in the Work Orders settings, under **Customize Work order form**, click **Configure fields**.

| Option | Effect on the field |
| --- | --- |
| **Optional** | The field is shown. Users can leave it empty. |
| **Required** | The field is shown. Users must fill it, otherwise they cannot save. |
| **Hidden** | The field is not shown at all. Use it for fields your company never uses. |

The page has two tabs: **Creating A Work Order** and **Completing A Work Order**.

### Creating A Work Order

These fields appear when a user **creates** a work order: **Description**, **Priority**, **Images**, **Asset**, **Primary Worker**, **Additional Workers**, **Team**, **Location**, **Due Date**, **Category**, **Purchase Request**, **Files** and **Signature**.

![The Creating A Work Order tab](../../../static/img/image20.png)

### Completing A Work Order

These fields appear when a user **completes** a work order: **Files**, **Tasks**, **Time**, **Parts** and **Cost**.

![The Completing A Work Order tab](../../../static/img/image21.png)

!!!tip Make completion data reliable
If your reports rely on time and costs, set **Time**, **Parts** and **Cost** to **Required** in the **Completing A Work Order** tab. Technicians then have to enter them when they complete a work order.
!!!
