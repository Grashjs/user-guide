---
label: Parent Asset Child Asset Hierarchy
order: 1
---

# Parent and child assets

Atlas organizes assets as a **hierarchy**:

- a **parent asset** is a complete system or piece of equipment, for example a truck, a production line or an HVAC system;
- a **child asset** is a component of it that you want to follow on its own, for example the engine of the truck or a conveyor of the line.

A child asset can itself have children, as many levels as you need.

For example, **TRUCK-01** is a parent asset located in **Main Building**. **TRUCK-01-ENG** (engine) and **TRUCK-01-BRK** (brakes) are its child assets. It works like the [hierarchy of locations](../../locations-management/introduction-to-locations/parent-location-child-location-hierarchy.md).

## Examples

| Parent asset | Child assets |
|---|---|
| Manufacturing line | Conveyor belts · Assembly robots · Inspection cameras · Packaging machines |
| HVAC system | Chillers · Air handlers · Thermostats · Ductwork |
| Water treatment plant | Pumps · Filters · Chemical feed systems · Clarifiers |
| Electrical substation | Transformers · Circuit breakers · Voltage regulators · Control equipment |
| Truck or forklift | Engine · Transmission · Tires · Brakes |

## Why use a hierarchy?

- **Follow each component**: each child asset has its own work orders, parts, meters and downtimes.
- **Keep long lists readable**: in the list of assets, child assets are folded under their parent. See [Viewing Assets](../viewing-assets.md#hierarchy).
- **See the impact of a breakdown**: when a child asset goes down, its parent goes down too (see below).

## How status changes spread in the hierarchy

| What you do | What Atlas does automatically |
|---|---|
| You set a child asset to **Down** or **Emergency Shutdown** | Its parent assets (up to the top) also go down, and a downtime starts for each of them. |
| You set a parent asset back to an operational status | Its child assets also go back to **Operational**, and their running downtimes stop. |

See [Asset Status and Downtimes](../asset-status-and-downtimes.md).

## Create a child asset

When you create or edit an asset, choose its parent in the **Parent Asset** field, in the **Structure** section at the bottom of the form. Leave the field empty for a top-level asset. See [Manual Creation](../adding-new-asset/manual-creation.md).
