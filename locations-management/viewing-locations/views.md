---
label: Views
order: 10
---

# Location views

**Path:** left sidebar › **Locations**

The **Locations** page has two views, selected with the tabs at the top left: **List View** and **Map View**.

## Toolbar

![Toolbar of the Locations page](../../static/img/image54.png)

| Element | What it does |
|---|---|
| **List View** | Shows the locations as a table (default view). |
| **Map View** | Shows the locations on a map. |
| **Search** | Filters the table by the text you type. |
| :icon-sync: **Refresh** | Clears the search and reloads the list. Use it after an import. |
| **⋮** (three dots) | Opens a menu with **Export**. See [Export locations](managing-locations.md#export-locations). |
| **+ Location** | Opens the form to create a location. See [Create a location](managing-locations.md#create-a-location). |
| **▾** (arrow next to + Location) | Opens **Import from a spreadsheet or CSV**. See [Import locations](managing-locations.md#import-locations). |
| Pencil and trash icons (**Actions** column) | Edit or delete the location of that row. |

## List View

The table shows, for each location, its **ID**, **Name**, **Address**, **Date Created** and **Actions**.

A location that has child locations (sub-locations) shows an arrow **›** at the start of its row. Click the arrow to expand the row and see its child locations. Click it again to collapse it.

![A parent location expanded to show its child locations](../../static/img/image55.png)

In this example, **Main Building** contains two child locations. To learn how parent and child locations work, see [Parent Location Child Location Hierarchy](../introduction-to-locations/parent-location-child-location-hierarchy.md).

## Map View

Click the **Map View** tab to see your locations on a map.

![The Map View tab](../../static/img/image56.png)

A location appears on the map only if the **Put location in map** option was checked when it was created or edited, and a point was placed on the map. See [Place a location on the map](managing-locations.md#place-a-location-on-the-map).

Map View is useful when your sites are spread over several cities or regions.

!!!info Self-hosted installations
The **Map View** tab only appears if a Google Maps API key is configured on your Atlas installation. If you don't see it, contact your administrator.
!!!

## Location details

Click a row of the table (or a location on the map) to open its details panel.

![Details panel of a location](../../static/img/image57.png)

At the top right of the panel, three icons:

| Icon | Action |
|---|---|
| :icon-pencil: Pencil | Edit the location. See [Edit a location](managing-locations.md#edit-a-location). |
| :icon-copy: Copy | Create a new location from a copy of this one. See [Copy a location](managing-locations.md#copy-a-location). |
| :icon-trash: Trash | Delete the location. |

The panel has five tabs:

| Tab | What it shows | What you can do there |
|---|---|---|
| **Assets** | The assets installed in this location, with their creation date. | Click an asset to open it. **+ Asset** opens the asset creation form with this location already filled in. |
| **Files** | The files attached to the location (plans, safety documents, manuals…). | **+ File** opens the edit form, where you can add files. |
| **Work Orders** | The work orders linked to this location, with their creation date. | Click a work order to open it. **+ Work Order** opens the work order creation form with this location already filled in. |
| **Floor Plans** | The floor plans of the location. | **+ Floor Plan** adds a plan. See [Add a floor plan](managing-locations.md#add-a-floor-plan). |
| **People** | The people linked to the location: **Assigned To** (workers), **Assigned Teams**, **Assigned Vendors** and **Assigned Contractors**. | Change them from the edit form. |

When a tab is empty, it shows a message such as *No Floor Plan in this location*.
