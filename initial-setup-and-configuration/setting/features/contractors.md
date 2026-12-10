---
label: Contractors
order: 30
---

# Contractors settings

The **Contractors settings** let an administrator add custom fields to the contractor form, and turn the Contractors module on or off.

A **contractor** is an external company that carries out maintenance work for your company, for example an elevator maintenance company or an electrical installer. See [Contractor configuration](../../vendors-contractors-records/contractor-configuration.md).

**To open the settings:** click **Settings** in the side menu, open the **Features** tab, then click **Set Preferences** on the **Contractors** line.

[!badge variant="warning" text="Administrators only"]

The page contains one part: **Customize the form**, with a link to **Custom Fields**.

![The Contractors settings page](../../../static/img/image200.png)

## Turn the Contractors module on or off

On the **Features** tab, the **Contractors** line has an **Enabled** switch. When it is off, the **Vendors & Contractors** menu item disappears from the side menu for all users. The existing contractors are not deleted, and they come back when you turn the switch on again.

!!!warning Contractors and Vendors share one switch
**Contractors** and **Vendors** use the **same** switch. Turning off Contractors also turns off Vendors, and the other way round.
!!!

See [Features](index.md#turn-a-module-on-or-off).

## Custom Fields

**Custom fields** are fields that your company adds to the **contractor form**, in addition to the standard fields. For example: *Contract number*, *Contract end date*, *Insurance certificate link*, *Emergency phone*.

**To open them:** in the Contractors settings, under **Customize the form**, click **Custom Fields**.

![The Custom Fields page for contractors](../../../static/img/image201.png)

### Add a custom field to contractors

1. Click **Add Custom Field**.
2. In **Label**, type the name of the field, as users will see it. This field is required.
3. In **Field Type**, choose the type of value: **Short Text**, **Long Text**, **Number**, **Single Choice**, **Date**, **Date & Time** or **Link**.
4. Choose **Required** (users must fill the field to save the contractor) or **Optional**.
5. Click **Add**.

![The Add Custom Field window for contractors](../../../static/img/image202.png)

Once created, the custom fields are listed on the **Custom Fields** page, where you can **reorder** them by dragging, **edit** them or **delete** them.

For a description of each field type, with examples, see [Custom Fields in the Work Orders settings](work-orders.md#custom-fields).
