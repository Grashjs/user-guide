---
label: Definition
order: 1
---

# What is an asset?

In Atlas CMMS, an **asset** is a piece of equipment that your team maintains: a machine, a vehicle, a generator, an HVAC unit, a pump, a server…

Assets answer the question **"what?"**. When a technician opens a work order, the asset tells them which equipment to repair or inspect. Over time, each asset keeps its own history: its work orders, the parts used on it, its meter readings, its downtimes and its maintenance costs.

## What you can link to an asset

| Item | Example |
|---|---|
| **Location** | *GEN-001* is installed in *Production Floor* |
| **Work orders** | The annual inspection of *GEN-001* |
| **Parts** | The air filter and the V-belt used on *TRUCK-01* |
| **Meters** | *Generator Hours*, read every week |
| **People and teams** | The technician responsible for the asset (**Worker**) and other workers |
| **Vendors and contractors** | The vendor who sold it, the contractor who services it |
| **Files** | The manual, the warranty, the safety sheet |
| **Parent asset** | *TRUCK-01-ENG* (engine) is part of *TRUCK-01* |

## Organize your assets

Assets can be nested: a **parent asset** (a truck, a production line) contains **child assets** (its engine, its conveyors). See [Parent Asset Child Asset Hierarchy](parent-asset-child-asset-hierarchy.md).

!!!tip In which order should you create your data?
Create your [locations](../../locations-management/introduction-to-locations/definition.md) and your [parts](../../parts-inventory-management/accessing-parts-inventory.md) **first**, then your assets. You can then attach each asset to its location and its parts from the start.
!!!
