---
label: Managing Locations
order: 9
---

# Managing locations

**Path:** left sidebar › **Locations**

This page explains how to create, edit, copy, delete, export and import locations, and how to add floor plans.

## Create a location

1. On the **Locations** page, click **+ Location** (top right).
2. The **Add location** form opens. Fill in the fields (see the table below). Only **Name** is required.
3. To make this location a child of another one, choose the parent in **Parent Location**. Leave it empty for a top-level location.

![The Name and Parent Location fields of the location form](../../static/img/image58.png)

4. Click **Add** at the bottom of the form.

![The Add button of the location form](../../static/img/image59.png)

A green message confirms the creation and the location appears in the list.

### Fields of the location form

| Field | Description |
|---|---|
| **Name** * | Name of the location, for example *Main Building* or *Warehouse A*. Required. |
| **Address** | Postal address of the location. |
| **Parent Location** | The location that contains this one. See [Parent Location Child Location Hierarchy](../introduction-to-locations/parent-location-child-location-hierarchy.md). |
| **Workers** | Users responsible for this location. |
| **Teams** | Teams responsible for this location. |
| **Vendors** | Vendors linked to this location. |
| **Contractors** | Contractors who work on this location. |
| **Put location in map** | Check it to place the location on the map. See [Place a location on the map](#place-a-location-on-the-map). |
| **Image** | One picture of the location. |
| **Files** | Documents attached to the location: plans, safety documents, manuals… |

Workers, teams, vendors and contractors chosen here appear in the **People** tab of the location.

## Edit a location

1. Open the location form in one of two ways:
    - in the table, click the **pencil** icon in the **Actions** column;
    - or open the location, then click the **pencil** icon at the top right of the details panel.
2. The **Edit location** form opens with the current values. Change the fields you need.

![The Edit location form](../../static/img/image64.png)

3. Scroll down and click **Save**.

![The Save button of the Edit location form](../../static/img/image241.png)

A green message *The changes have been saved* confirms the update.

### Place a location on the map

1. In the location form, check **Put location in map**.
2. A **Map Coordinates** section appears. Click the map to place the location. You can switch between **Plan** and **Satellite** and zoom in to place it precisely.
3. Click **Save** (or **Add** for a new location).

![Put location in map checked and the Map Coordinates section](../../static/img/image237.png)

The location now appears in the [Map View](views.md#map-view).

## Copy a location

Copying saves time when you create several similar locations (for example several floors of the same building).

1. Open the location you want to copy.
2. Click the **copy** icon at the top right of the details panel (between the pencil and the trash). See the icons in [Location details](views.md#location-details).
3. A **Copy location** form opens, filled in with the information of the original location.
4. Change what you need (at least the **Name**), then save.

Atlas creates a new location and opens it. The original location is not changed.

## Delete a location

1. Click the **trash** icon, in the **Actions** column of the table or at the top right of the details panel.
2. Confirm in the window *Are you sure you want to delete this Location?*.

!!!danger
Deletion cannot be undone.
!!!

## Add a floor plan

A floor plan is an image of the layout of a location (a floor, a building, a zone).

1. Open the location and click the **Floor Plans** tab.
2. Click **+ Floor Plan**.
3. In the **Add new Floor Plan** window, fill in:
    - **Name** * (required), for example *Ground floor*;
    - **Area**: the surface in m²;
    - **Image**: the plan itself (one file).
4. Click **Add new Floor Plan**.

![The Floor Plans tab and the Add new Floor Plan window](../../static/img/image240.png)

The plan appears in the **Floor Plans** tab. To delete it, use its delete icon and confirm.

## Export locations

1. On the **Locations** page, click **⋮** (three dots, next to the refresh button).
2. Click **Export**.

![The Export option of the three-dots menu](../../static/img/image238.png)

Atlas prepares a **Locations.csv** file and opens it in a new browser tab to download. You can open it with Excel, Google Sheets or LibreOffice.

!!!info Permissions
Export is available only if your role allows you to view the locations of other users.
!!!

## Import locations

To create many locations at once, import them from a spreadsheet.

1. On the **Locations** page, click the **▾** arrow next to **+ Location**.
2. Click **Import from a spreadsheet or CSV**.

![The Import from a spreadsheet or CSV option](../../static/img/image239.png)

3. The import page opens. Follow its steps to upload your file.
4. Back on the **Locations** page, click the **refresh** button to see the imported locations.

!!!tip Parents first
In your file, list the **parent locations before their child locations**. A child location can only be linked to a parent that already exists.
!!!

!!!info Availability
The **▾** arrow appears only if your role can view the **Settings** and your plan includes spreadsheet import.
!!!
