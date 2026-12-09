---
label: Parent Location Child Location Hierarchy
order: 1
---

# Parent and child locations

Atlas organizes locations as a **hierarchy**, like folders and sub-folders:

- a **parent location** is a large area, for example a factory, a building or a campus;
- a **child location** is a smaller area inside it, for example a floor, a room, a warehouse or a production line.

A child location can itself have children, as many levels as you need: *Factory › Building A › 2nd floor › Room 204*.

![A parent location with two child locations and an asset](../../static/img/image236.svg)

In this example, **Main Building** is the parent location. **Warehouse A** and **Production Floor** are its child locations. The asset **HVAC-001** is installed in **Warehouse A**.

## Why use a hierarchy?

- **Find the right place quickly**: a work order on *HVAC-001* tells the technician to go to *Warehouse A*, in *Main Building*.
- **Read the reports at the right level**: see the costs of a single room, or of the whole building.
- **Keep long lists readable**: in the list of locations, the child locations are folded under their parent.

## Examples

| Parent location | Child locations | Next level |
|---|---|---|
| Manufacturing plant | Assembly Line 1 · Quality Control · Warehouse | *Shipping Dock* inside the Warehouse |
| University campus | Science Building · Library · Canteen · Student Center | *Chemistry Lab* inside the Science Building |
| Office building | Ground floor · 1st floor · 2nd floor | *Meeting room 2B* on the 2nd floor |

## Create a child location

When you create or edit a location, choose its parent in the **Parent Location** field. Leave the field empty for a top-level location. See [Managing Locations](../viewing-locations/managing-locations.md).
