---
label: Viewing Assets
order: 8
---

# Viewing assets

**Path:** left sidebar › **Assets**

## Toolbar

![Toolbar and table of the Assets page](../static/img/image82.png)

| Element | What it does |
|---|---|
| **Search** | Searches the assets by name, description, model, barcode or additional information. While you search, the hierarchy is replaced by a flat list of results. |
| :icon-sync: **Refresh** | Reloads the list. Use it after an import. |
| **⋮** (three dots) | Opens a menu with **Export** and **Filter**. See [Export](#export) and [Filter](#filter). |
| **+ Asset** | Opens the form to create an asset. See [Manual Creation](adding-new-asset/manual-creation.md). |
| **▾** (arrow next to + Asset) | Opens **Import from a spreadsheet or CSV**. See [Importing From A Template](adding-new-asset/importing-from-a-template.md). |

## The table

The table shows, for each asset: **ID**, **Name**, **Status**, **Location**, **Image**, **Area**, **Model**, **Barcode**, **Category**, **Description**, **Primary Worker**, **Assigned To**, **Teams**, **Vendors** and more. Scroll to the right to see all the columns.

The **Status** column shows the current state of each asset with a colored tag, for example *Operational* (green), *Down* (red) or *Emergency Shutdown* (dark red). See [Asset Status and Downtimes](asset-status-and-downtimes.md).

Click a row to open the asset. See [Asset Details](asset-details.md).

### Hierarchy

An asset that has child assets shows an arrow **›** at the start of its row (here *TRUCK-01*). Click the arrow to unfold its child assets. Click it again to fold them. See [Parent Asset Child Asset Hierarchy](introduction-to-assets/parent-asset-child-asset-hierarchy.md).

### Column options

Hover a column header and open its menu to:

![The column menu: Show columns, Pin, Hide](../static/img/image245.png)

| Option | What it does |
|---|---|
| **Show columns** | Choose which columns are displayed. |
| **Pin** | Keeps the column visible on the left when you scroll to the right. |
| **Hide** | Hides this column. Show it again with **Show columns**. |

## Export

1. Click **⋮** (three dots), then **Export**.

![The Export and Filter options of the three-dots menu](../static/img/image243.png)

2. Atlas prepares an **Assets.csv** file and opens it in a new browser tab to download.

Export is available only if your role allows you to view the assets of other users.

## Filter

Click **⋮** › **Filter** to open the filter panel. You can filter the assets by:

| Group | Filters |
|---|---|
| Asset | **Category**, **Location** (one or several), **Area**, **Model** |
| People | **Created By**, **Requested By**, **Team**, **Primary Worker**, **Additional Workers**, **Contractors**, **Vendors** |
| Archived | Check **Archived** to see the archived assets |
| Dates | **Created At**, **Updated At** (date ranges) |

!!!info Archived assets
By default, the list only shows active assets. Archived assets are old or decommissioned equipment kept for history: they are hidden from the list but their data is kept. To see them, use the **Archived** filter.
!!!

## Import

Click the **▾** arrow next to **+ Asset**, then **Import from a spreadsheet or CSV**.

![The Import from a spreadsheet or CSV option](../static/img/image244.png)

See [Importing From A Template](adding-new-asset/importing-from-a-template.md).
