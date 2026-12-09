---
label: Adding New Parts
order: 9
---

# Adding new parts

**Path:** left sidebar › **Parts/Inventory** › **Parts** › **+ Parts**

## Create a part

1. On the **Parts** tab, click **+ Parts** (top right). See the button in the [toolbar](viewing-parts-inventory.md#toolbar).
2. The **Add Part** form opens. Fill in the fields (see the table below). Only **Name** is required.

![The Add Part form, top](../../static/img/image70.png)

3. Scroll down and click **Create Part**.

![The Create Part button, bottom of the form](../../static/img/image71.png)

The part appears in the list.

## Fields of the part form

| Field | Description |
|---|---|
| **Name** * | Name of the part, for example *Air Filter*. Required. |
| **Description** | Free text describing the part. |
| **Category** | Category of the part, for example *Filters* or *Belts*. Part categories are managed in [Categories](../../initial-setup-and-configuration/configurations/categories-configuration.md#parts-categories). |
| **Cost** | Cost of one unit, in your company currency. Used to calculate the cost of work orders. |
| **Quantity** | Number of units in stock today. |
| **Unit** | Unit of the quantity, for example *pcs*, *liters* or *meters*. Shown next to the quantity and the cost. |
| **Minimum Quantity** | Stock level under which Atlas sends a low stock alert. See [Low stock alerts](#low-stock-alerts). |
| **Non Stock** | Check it for a part whose stock you don't track (consumables bought when needed, for example). Atlas then never changes its quantity. |
| **Barcode** | Barcode or reference of the part, for example *AF-001*. |
| **Area** | Where the part is stored, for example *Shelf B3*. Free text. |
| **Additional Part Details** | Any other information (supplier reference, compatible models…). |
| **Workers** | Users responsible for this part. They also receive the low stock alerts. |
| **Teams** | Teams responsible for this part. |
| **Vendors** | Vendors who sell this part. |
| **Contractors** | Contractors linked to this part. |
| **Image** | One picture of the part, shown in the **Card View**. |
| **Files** | Documents about the part: datasheet, manual, safety sheet… |

## Low stock alerts

When a work order uses a part and its quantity goes **below the Minimum Quantity**, Atlas sends a notification and an email to:

- the users whose role can view the **Settings** (administrators);
- the users chosen in the **Workers** field of the part.

The email links directly to the part. Then [restock](../updating-inventory-quantities/manual-update.md) the part or create a purchase request.

To choose a good minimum quantity, think about:

- **how fast the part is used**: how many units per week or per month;
- **the delivery time** of your supplier: the longer it is, the higher the minimum;
- **the minimum order quantity** of your supplier.

!!!info Self-hosted installations
Low stock alerts depend on the licence of your Atlas installation. If you don't receive them, contact your administrator.
!!!

## Import many parts at once

To create many parts from a spreadsheet, click the **▾** arrow next to **+ Parts**, then **Import from a spreadsheet or CSV**, and follow the steps of the import page.
