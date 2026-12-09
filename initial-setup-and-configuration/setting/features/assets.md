---
label: Assets
order: 80
---

# Assets settings

The **Assets settings** let an administrator generate barcodes automatically for new assets and add custom fields to the asset form.

**To open them:** click **Settings** in the side menu, open the **Features** tab, then click **Set Preferences** on the **Assets** line.

[!badge variant="warning" text="Administrators only"]

The page has two parts: **Preferences** (switch) and **Customize the form** (link to Custom Fields).

![The Assets settings page](../../../static/img/image182.png)

## Preferences

| Preference | When it is on | Default |
|---|---|:---:|
| **Auto-generate Barcodes** | When a user creates an asset and leaves its **Barcode** field empty, Atlas generates a unique barcode for it automatically. If the user enters a barcode, Atlas keeps it. | Off |

The switch is saved immediately: blue means **on**.

!!!tip When to use it
Turn on **Auto-generate Barcodes** if your assets don't already have barcode labels. Each new asset then gets a unique code that you can print and stick on the equipment, then scan with the mobile app.
!!!

## Custom Fields

**Custom fields** are fields that your company adds to the **asset form**, in addition to the standard fields. For example: *Serial number*, *Manufacturer*, *Installation date*, *Warranty end date*.

**To open them:** in the Assets settings, under **Customize the form**, click **Custom Fields**.

![The Custom Fields page for assets](../../../static/img/image183.png)

### Add a custom field to assets

1. Click **Add Custom Field**.
2. In **Label**, type the name of the field, as users will see it. This field is required.
3. In **Field Type**, choose the type of value: **Short Text**, **Long Text**, **Number**, **Single Choice**, **Date**, **Date & Time** or **Link**.
4. Choose **Required** (users must fill the field to save the asset) or **Optional**.
5. Click **Add**.

![The Add Custom Field window for assets](../../../static/img/image184.png)

Once created, the custom fields are listed on the **Custom Fields** page, where you can **reorder** them by dragging, **edit** them or **delete** them.

For a description of each field type, with examples, see [Custom Fields in the Work Orders settings](work-orders.md#custom-fields).

!!!info Difference with work orders
The asset custom field window has no **Copy the values of this field on repeating Work Orders** option: this option only exists for work orders.
!!!
