---
label: Vendors
order: 20
---

# Vendors settings

The **Vendors settings** let an administrator add custom fields to the vendor form, and turn the Vendors module on or off.

A **vendor** is a supplier your company buys from, for example a spare parts distributor. See [Vendor configuration](../../vendors-contractors-records/vendor-configuration.md).

**To open the settings:** click **Settings** in the side menu, open the **Features** tab, then click **Set Preferences** on the **Vendors** line.

[!badge variant="warning" text="Administrators only"]

The page contains one part: **Customize the form**, with a link to **Custom Fields**.

![The Vendors settings page](../../../static/img/image203.png)

## Turn the Vendors module on or off

On the **Features** tab, the **Vendors** line has an **Enabled** switch. When it is off, the **Vendors & Contractors** menu item disappears from the side menu for all users. The existing vendors are not deleted, and they come back when you turn the switch on again.

!!!warning Vendors and Contractors share one switch
**Vendors** and **Contractors** use the **same** switch. Turning off Vendors also turns off Contractors, and the other way round.
!!!

See [Features](index.md#turn-a-module-on-or-off).

## Custom Fields

**Custom fields** are fields that your company adds to the **vendor form**, in addition to the standard fields. For example: *Customer account number*, *Payment terms*, *Delivery lead time*, *Online catalog link*.

**To open them:** in the Vendors settings, under **Customize the form**, click **Custom Fields**.

![The Custom Fields page for vendors](../../../static/img/image204.png)

### Add a custom field to vendors

1. Click **Add Custom Field**.
2. In **Label**, type the name of the field, as users will see it. This field is required.
3. In **Field Type**, choose the type of value: **Short Text**, **Long Text**, **Number**, **Single Choice**, **Date**, **Date & Time** or **Link**.
4. Choose **Required** (users must fill the field to save the vendor) or **Optional**.
5. Click **Add**.

![The Add Custom Field window for vendors](../../../static/img/image205.png)

Once created, the custom fields are listed on the **Custom Fields** page, where you can **reorder** them by dragging, **edit** them or **delete** them.

For a description of each field type, with examples, see [Custom Fields in the Work Orders settings](work-orders.md#custom-fields).
