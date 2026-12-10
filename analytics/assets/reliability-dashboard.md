---
label: Reliability Dashboard
order: 20
---

# Reliability Dashboard

**Path:** left sidebar › **Statistics** › **Assets** › **Reliability Dashboard**

The **Reliability Dashboard** shows how long your assets were **down** during the period, and how reliable they are. It uses the **downtimes** of the assets: those created automatically when an asset goes **Down** or **Emergency Shutdown**, and those added by hand. See [Asset Status and Downtimes](../../assets-management/asset-status-and-downtimes.md).

![The Reliability Dashboard](../../static/img/image149.png)

## Downtime and availability

| Figure | What it means |
|---|---|
| **Total Downtime (hours)** | Total time the assets were down during the period. |
| **Availability percentage** | Share of the time the assets were operational: (time − downtime) ÷ time × 100. **100** = no downtime. |
| **Downtime Events** | Number of downtimes during the period. |

## The charts

| Chart | What it shows |
|---|---|
| **Downtime By Asset** | For each asset: the number of **downtime events** (bars) and the **% of downtime** (line). |
| **MTTR** | *Mean Time To Repair*, in hours, for each asset (bars), with the **average** of all assets (line). |
| **MTBF** | *Mean Time Between Failures*, in hours, for each asset. |
| **Downtimes trends** | The evolution of the mean time between failures over the period. |

| Indicator | Good sign | Bad sign |
|---|---|---|
| **MTTR** (how long a repair takes) | Low | High: repairs are long (missing parts, skills, procedures). |
| **MTBF** (how long an asset works between two failures) | High | Low: the asset fails often. |

!!!info Empty charts
The charts stay empty until assets have **downtimes** in the period. Record them by changing the status of the assets when they break down.
!!!

## How to use this dashboard

- Start with the assets at the top of **Downtime By Asset**: they cost the most production time.
- An asset with a **low MTBF** needs more [preventive maintenance](../../workflows-management/preventive-maintenance-pm/definition.md) or a root cause analysis.
- An asset with a **high MTTR** needs better preparation: spare parts in stock, [checklists](../../initial-setup-and-configuration/setting/checklist-setting.md), trained technicians.
