---
label: Manual Creation
order: 10
---

# Creating an asset

**Path:** left sidebar › **Assets** › **+ Asset**

## Create an asset

1. On the **Assets** page, click **+ Asset** (top right). See the button in the [toolbar](../viewing-assets.md#toolbar).
2. The **Add Asset** form opens. Fill in the fields (see the tables below). Only **Name** is required, but choose a **Location** too: it tells technicians where the asset is.

![The Add Asset form, Asset Information section](../../static/img/image84.png)

3. Scroll down. In the **Structure** section, add the parts used by the asset and its parent asset if needed (see [Structure](#structure)).
4. Click **Create Asset**.

![The Structure section and the Create Asset button](../../static/img/image85.png)

The asset appears in the list.

## Fields of the asset form

The form has four sections.

### Asset Information

| Field | Description |
|---|---|
| **Name** * | Name or code of the asset, for example *GEN-001*. Required. |
| **Location** | Where the asset is installed. Choose an existing [location](../../locations-management/introduction-to-locations/definition.md). |
| **Acquisition Cost** | Purchase price of the asset. |
| **Description** | Free text, for example *Backup Generator*. |
| **Manufacturer** | Brand of the asset. |
| **Power** | Power rating, for example *50 kW*. Free text. |
| **Model** | Model reference. |
| **Barcode** | Barcode of the asset. It must be unique in your company. If **Auto-generate Barcodes** is on, Atlas fills it when you leave it empty. See [Assets settings](../../initial-setup-and-configuration/setting/features/assets.md). |
| **Serial Number** | Serial number given by the manufacturer. |
| **Category** | Category of the asset, for example *Generator* or *Vehicle*. See [Asset Categories](../../initial-setup-and-configuration/configurations/categories-configuration.md#asset-categories). |
| **Area** | Precise place inside the location, for example *Bay 3*. Free text. |
| **Image** | One picture of the asset. |

### Assigned To

| Field | Description |
|---|---|
| **Worker** | The main person responsible for the asset (shown as **Primary Worker** in the list). |
| **Additional Workers** | Other users who work on the asset. |
| **Teams** | Teams responsible for the asset. |

The assigned users receive a notification when the asset is assigned to them and when its status changes (down or back to operational).

### More Informations

| Field | Description |
|---|---|
| **Contractors** | Contractors who service the asset. |
| **Vendors** | Vendors who sold the asset or its parts. |
| **Placed in Service date** | Date the asset started working. |
| **Warranty Expiration date** | End date of the warranty. |
| **Files** | Documents: manual, warranty, safety sheet… |
| **Additional Information** | Any other information. |

### Structure

| Field | Description |
|---|---|
| **+ Add Parts** | Links [parts](../../parts-inventory-management/accessing-parts-inventory.md) to the asset: the spare parts it uses. They appear in the **Parts** tab of the asset. |
| **Parent Asset** | The asset this one belongs to. Leave it empty for a top-level asset. See [Parent Asset Child Asset Hierarchy](../introduction-to-assets/parent-asset-child-asset-hierarchy.md). |

If your administrator added [custom fields](../../initial-setup-and-configuration/setting/features/assets.md#custom-fields), they appear at the end of the form.

## Link parts to the asset

1. In the **Structure** section, click **+ Add Parts**.
2. The **Select Parts** window opens on the **Parts** tab. Check the parts to link. Use **Search** to find a part by its name.
3. Click **Add Parts**.

![The Select Parts window, Parts tab](../../static/img/image250.png)

To add all the parts of a [set of parts](../../parts-inventory-management/sets-of-parts.md) at once, open the **Sets Of Parts** tab and check the set. Click the arrow next to its name to see the parts it contains.

![The Select Parts window, Sets Of Parts tab](../../static/img/image251.png)

!!!info Linking is not consuming
Linking a part to an asset does **not** change the stock. The stock only changes when a part is used in a [work order](../../parts-inventory-management/updating-inventory-quantities/automatic-update.md).
!!!
