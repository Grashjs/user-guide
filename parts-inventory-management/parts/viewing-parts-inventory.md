---
label: Viewing Parts Inventory
order: 10
---

# Viewing the parts inventory

**Path:** left sidebar › **Parts/Inventory** › **Parts**

## Toolbar

![Toolbar of the Parts page](../../static/img/image66.png)

| Element | What it does |
|---|---|
| **Parts** / **Sets Of Parts** | Switch between individual parts and [sets of parts](../sets-of-parts.md). |
| **List View** / **Card View** | Show the parts as a table or as cards. |
| **Search** | Filters the parts by the text you type. |
| **⋮** (three dots) | Opens a menu with **Export parts**, **Export Part Transactions** and **Import**. See [Export and import](#export-and-import). |
| **+ Parts** | Opens the form to create a part. See [Adding New Parts](adding-new-parts.md). |
| **▾** (arrow next to + Parts) | Opens **Import from a spreadsheet or CSV**. |

## List View

The table shows, for each part: **Name**, **Cost**, **Quantity**, **Barcode**, **Area**, **Category**, **Description**, **Assigned To** and **Date Created**.

## Card View

Click **Card View** to see each part as a card with its picture (or *No photo*), its **ID**, **Category**, **Quantity**, **Cost**, **Barcode** and **Date created**. Use this view when your technicians recognize parts more easily by their picture.

![The Card View of the parts](../../static/img/image67.png)

At the bottom of the page: the total number of parts, the number of cards per page (**items per page**) and the page numbers.

## Part details

Click a part (a row or a card) to open its details panel.

![Details panel of a part](../../static/img/image68.png)

At the top right, four icons:

| Icon | Action | Learn more |
|---|---|---|
| :icon-pencil: Pencil | Edit the part. | [Edit a part](modifying-part-details.md#edit-a-part) |
| :icon-copy: Copy | Create a new part from a copy of this one. | [Copy a part](modifying-part-details.md#copy-a-part) |
| Cart with a + | **Restock**: add received quantities to the stock. | [Manual Update](../updating-inventory-quantities/manual-update.md) |
| :icon-trash: Trash | Delete the part. | [Delete a part](modifying-part-details.md#delete-a-part) |

The panel has four tabs:

| Tab | What it shows |
|---|---|
| **Details** | **Part details** (Name, ID, Description, Category, Additional information, Cost, Quantity, Minimum Quantity, Barcode; only filled fields are shown), **Area details** (where the part is stored) and **Assigned people** (workers, teams, vendors, contractors). |
| **Assets** | The assets that use this part. Empty: *No asset related to this part*. |
| **Files** | The documents attached to the part (datasheets, manuals…). |
| **Work Orders** | The work orders in which the part was used. Empty: *No Work Order found*. |

## Export and import

Click **⋮** (three dots, at the right above the table) to open the menu.

![The three-dots menu: Export parts, Export Part Transactions, Import](../../static/img/image72.png)

The menu contains:

| Option | Result |
|---|---|
| **Export parts** | Downloads a **Parts.csv** file with all your parts. |
| **Export Part Transactions** | Downloads the history of stock movements: parts used in work orders and restocks. |
| **Import** | Opens the import page to create many parts at once from a spreadsheet. Same as **▾** › **Import from a spreadsheet or CSV**. |

!!!info Availability
The export options appear only if your role allows you to view the parts of other users. **Import** appears only if your role can view the **Settings**, and works only if your plan includes spreadsheet import.
!!!
