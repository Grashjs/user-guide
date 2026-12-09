---
label: Asset Details
order: 5
---

# Asset details

**Path:** left sidebar › **Assets** › click an asset

When you click an asset, its page opens. At the top, the name of the asset and seven tabs: **Details**, **Work Orders**, **Parts**, **Files**, **Meters**, **Downtimes** and **Statistics**. At the top right, **Edit** and **Delete**.

![The asset page: tabs, status, copy icon, + Work Order, Edit and Delete](../static/img/image246.png)

| Element | What it does |
|---|---|
| **Edit** | Opens the **Edit Asset** form. See [Edit an asset](modifying-existing-assets-details.md#edit-an-asset). |
| **Delete** | Deletes the asset after confirmation. |
| Status (next to *Asset Information*) | Shows and changes the status of the asset. See [Asset Status and Downtimes](asset-status-and-downtimes.md). |
| Copy icon (next to the status) | Creates a new asset from a copy of this one. See [Copy an asset](modifying-existing-assets-details.md#copy-an-asset). |
| **+ Work Order** | Opens the work order creation form with this asset already filled in. |

## Details tab

Shows the information of the asset in two blocks:

- **Asset Information**: Name, Description, Category, Model, Manufacturer, Power, Serial Number, Barcode, Area, Acquisition Cost…
- **More Informations**: Location (click it to open the location), Primary Worker, Assigned To, Teams, Vendors, Contractors, Placed in service, Warranty expiration, Additional information…

Only the filled fields are shown.

## Work Orders tab

The work orders linked to the asset. For each one: its title and number, its due date, its primary worker and its status. Click a work order to open it.

![The Work Orders tab of an asset](../static/img/image252.png)

## Parts tab

The parts linked to the asset (see [Link parts to the asset](adding-new-asset/manual-creation.md#link-parts-to-the-asset)), with their **Name**, **Cost** and **Description**. The **Actions** column lets you remove a part from the asset: the part itself is not deleted.

![The Parts tab of an asset](../static/img/image253.png)

## Files tab

The documents attached to the asset. To add files, use **Edit** › **Files**.

![The Files tab of an asset](../static/img/image254.png)

The tables of the Parts, Files, Meters and Downtimes tabs have the same toolbar: **Columns** (choose the columns), **Filters**, **Density** (row height) and **Export** (download the table).

## Meters tab

The [meter](../workflows-management/meters/managing-meters.md) readings of the asset.

1. In **Select Meter**, choose one of the meters linked to this asset, for example *Generator Hours*.
2. The table shows its readings: **Reading** (the value), **Date** and **Added By**.
3. To record a new value, click **+ Add Reading**, type the value and confirm.

![The Meters tab: Select Meter and Add Reading](../static/img/image255.png)

## Downtimes tab

The periods when the asset was down. See [Asset Status and Downtimes](asset-status-and-downtimes.md#record-a-downtime-manually).

## Statistics tab

Key figures of the asset for a period.

1. Click the date range (by default, the last 30 days) to choose another period.
2. Read the figures:

![The Statistics tab of an asset](../static/img/image258.png)

| Figure | What it means |
|---|---|
| **MTBF** | *Mean Time Between Failures*: the average number of days between the end of a downtime and the start of the next one, during the period. It needs at least 2 downtimes; otherwise it shows 0. |
| **MTTR** | *Mean Time To Repair*: the average time logged by technicians (labor) per work order of the asset, in minutes. |
| **Downtime(h)** | Total hours during which the asset was down. |
| **Uptime(h)** | Total hours during which the asset was running: the period (from the creation of the asset at the earliest) minus the downtime. |
| **Total Cost** | Total cost of the work orders of the asset created during the period: parts and additional costs, plus labor if **Include labor cost in the total cost** is on (see [Work Orders settings](../initial-setup-and-configuration/setting/features/work-orders.md)). |

A high MTBF and a low MTTR are good signs: the asset breaks down rarely and is repaired quickly.
