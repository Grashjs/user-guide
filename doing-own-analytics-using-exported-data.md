---
icon: database
label: Doing Own Analytics Using Exported Data
order: 992
---

# Doing your own analytics with exported data

The [Statistics](analytics/index.md) dashboards answer the most common questions. For other questions, or to build your own reports, **export** the data of Atlas to a spreadsheet (Excel, Google Sheets, LibreOffice) or a business intelligence tool (Power BI, Looker Studio…).

## What you can export

The exports are in the **⋮** (three dots) menu at the top right of each module. Atlas prepares a **CSV** file and opens it in a new browser tab to download.

| Module | Export options | Learn more |
|---|---|---|
| **Work Orders** | **Export work orders**, **Export cost and time** | [Export and import](workflows-management/work-order/managing-manual-work-orders/viewing-work-orders.md#export-and-import) |
| **Preventive Maintenance** | **Export** | [Managing PM](workflows-management/preventive-maintenance-pm/managing-pm.md#the-list-of-preventive-maintenances) |
| **Assets** | **Export** | [Export](assets-management/viewing-assets.md#export) |
| **Locations** | **Export** | [Export locations](locations-management/viewing-locations/managing-locations.md#export-locations) |
| **Parts** | **Export parts**, **Export Part Transactions** (stock movements) | [Export and import](parts-inventory-management/parts/viewing-parts-inventory.md#export-and-import) |
| **Meters** | **Export** | [The list of meters](workflows-management/meters/managing-meters.md#the-list-of-meters) |

The tables inside an asset page (**Parts**, **Files**, **Meters**, **Downtimes**) also have their own **Export** button.

!!!info Who can export
The export options appear only for users whose role can view the records **of other users** in the module.
!!!

## What to do with the data

| Area | Examples of analyses |
|---|---|
| **Work orders** | Trends in volume, types and completion times; distribution by asset, location or technician; your own definitions of KPIs. |
| **Assets** | Compare the maintenance cost of similar assets; check whether preventive maintenance reduces breakdowns. |
| **Inventory** | Consumption patterns from **Export Part Transactions**; forecast of parts needs; negotiation with suppliers on the most used parts. |
| **Budget** | Costs of labor, parts and additional costs from **Export cost and time**, by month, site or category. |
| **Meters** | Usage patterns from the readings, to adjust the thresholds of triggers and the frequency of preventive maintenance. |

## Other reasons to export

- **Reports and presentations** for management, clients or auditors.
- **Audits and compliance**: proof of the maintenance done.
- **Backup** of your maintenance records outside Atlas.
- **Integration** with other systems (ERP, accounting, BI). For automatic, real-time exchanges, prefer the [API and webhooks](initial-setup-and-configuration/setting/integrations.md).
- **Migration** to or from another system. To bring data **into** Atlas, use the import (see [Importing From A Template](assets-management/adding-new-asset/importing-from-a-template.md)).

!!!tip Keep the dashboards as reference
Use the built-in dashboards for routine follow-up, and exports for specific or advanced analyses. The figures will match only if you use the same period and the same rules (for example, the dashboards count the work orders by **creation date**).
!!!
