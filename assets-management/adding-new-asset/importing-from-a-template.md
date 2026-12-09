---
label: Importing From A Template
order: 9
---

# Importing assets from a spreadsheet

**Path:** left sidebar › **Assets** › **▾** (arrow next to **+ Asset**) › **Import from a spreadsheet or CSV**

To create or update many assets at once, import them from a spreadsheet (**CSV** or **Excel** file) instead of creating them one by one.

!!!info Availability
The import is available only if your role can view the **Settings** and your plan includes spreadsheet import.
!!!

## 1. Open the import page

On the **Assets** page, click the **▾** arrow next to **+ Asset**, then **Import from a spreadsheet or CSV**.

![The Import from a spreadsheet or CSV option](../../static/img/image244.png)

The **Import Data** page opens with **Assets** already selected in the list. The same page imports work orders, locations, parts, meters and preventive maintenance: change the type in the list if needed.

## 2. Download and fill in the template

1. Click **Download template**. Atlas downloads a CSV file with one column per asset field.

![The Import Data page: type of data, Start Import Process and Download template](../../static/img/image86.png)

2. Open it with Excel, Google Sheets or LibreOffice and add one row per asset. The columns are described in the table [below](#columns-of-the-template).
3. Save the file (CSV or Excel).

## 3. Import the file

1. Click **Start Import Process**. The import window opens with four steps: **Upload**, **Match Columns**, **Review** and **Done**.
2. **Upload**: drag and drop your file, or click to choose it on your computer. Atlas reads the first sheet of the file.

![The Import window: the four steps and the Upload area](../../static/img/image89.png)

3. **Match Columns**: Atlas links each column of your file to an asset field. It matches the columns automatically when their names are close to the field names. Check the matches and correct them if needed, then click **Next**. At least one column must be matched.

4. **Review**: check the data that will be imported. Click **Go back** to correct the matches, or **Import** to start.

5. **Done**: a message tells you how many assets were created and how many were updated, for example *5 Assets have been created and 2 have been updated*.

Back on the **Assets** page, click the **refresh** button to see the imported assets.

## Columns of the template

Only **Name** is required. Leave a cell empty when you have no value.

| Column | What to write | Example |
|---|---|---|
| **ID** | Leave **empty to create** a new asset. Write the ID of an existing asset to **update** it (get the IDs with [Export](../viewing-assets.md#export)). | *(empty)* |
| **Name** * | Name or code of the asset. Required. | `GEN-001` |
| **Archived** | `Yes` for an old or decommissioned asset (see below). Empty or `No` for an active asset. | `No` |
| **Description** | Free text. | `Backup Generator` |
| **Location name** | Name of an **existing** location. If no location has this name, the asset is created without location. | `Production Floor` |
| **Parent Asset** | Name of the parent asset: an asset of the same file or an existing one. | `TRUCK-01` |
| **Area** | Precise place inside the location. | `Bay 3` |
| **Barcode** | Must be unique: two assets with the same barcode stop the import. | `GEN-001-BC` |
| **Model**, **Power**, **Manufacturer**, **Serial Number** | Free text. | `F-150` |
| **Category** | Category name. If it does not exist, Atlas **creates** it. | `Generator` |
| **Primary Worker** | **Email** of the user responsible for the asset. | `tech@company.com` |
| **Assigned To** | **Emails** of the additional workers, separated by commas. | `a@company.com,b@company.com` |
| **Teams**, **Contractors**, **Vendors**, **Parts** | **Names** of existing teams, contractors, vendors or parts, separated by commas. | `Electrical Team` |
| **Warranty Expiration date** | End of the warranty. Enter it as a **date cell** of your spreadsheet (not as text). | `12/31/2027` |
| **Additional Information** | Free text. | |
| **Status** | One of the [statuses](../asset-status-and-downtimes.md#the-statuses), written as in Atlas. Empty or unknown: **Operational**. | `Down` |
| **Acquisition Cost** | Number, without currency symbol. | `12000` |

!!!warning Names and emails must match exactly
Atlas looks for locations, parents, teams, vendors, contractors and parts **by their name**, and for users **by their email**. A value that matches nothing is ignored without error. In lists, write the commas **without spaces**: `Team A,Team B`.
!!!

## Parent and child assets in the same file

You can put parent and child assets in the same file, in any order: Atlas creates the parents first, then their children. The **Parent Asset** column must contain the exact **Name** of the parent.

## Archived assets

Write `Yes` in the **Archived** column for assets that are no longer used (sold, scrapped, replaced) but whose history you want to keep.

- Archived assets are **hidden** from the list of assets. To see them, use the **Archived** filter. See [Filter](../viewing-assets.md#filter).
- Their data (work orders, costs, downtimes) is kept.
- Leave the column empty or write `No` for the assets in use.
