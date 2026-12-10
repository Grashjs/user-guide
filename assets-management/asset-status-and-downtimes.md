---
label: Asset Status and Downtimes
order: 4
---

# Asset status and downtimes

**Path:** left sidebar › **Assets** › click an asset › status menu (Details tab) or **Downtimes** tab

## The statuses

Each asset has a status, shown in the **Status** column of the list and next to *Asset Information* on the asset page.

| Status | Meaning | Counts as down? |
|---|---|:---:|
| **Operational** | The asset works normally. Default status of a new asset. | No |
| **Modernization** | The asset is being upgraded. | No |
| **Down** | The asset is broken and does not work. | **Yes** |
| **Standby** | The asset works but is not in use (backup equipment, for example). | No |
| **Inspection Scheduled** | An inspection is planned. | No |
| **Commissioning** | The asset is being installed or started for the first time. | No |
| **Emergency Shutdown** | The asset was stopped urgently (safety, critical failure). | **Yes** |

Only **Down** and **Emergency Shutdown** count as down: they start a downtime and lower the uptime of the asset in its [statistics](asset-details.md#statistics-tab).

## Change the status

1. Open the asset (**Details** tab).
2. Click the status next to *Asset Information*.
3. Choose the new status in the list.

![The status menu of an asset](../static/img/image247.png)

The change is saved immediately. You can also change the status from the **Downtimes** tab, with the same menu.

### What happens automatically

| Change | Effect |
|---|---|
| From an operational status to **Down** or **Emergency Shutdown** | A **downtime starts** now for the asset. Its parent assets also go down and get a downtime. The assigned users receive a notification. |
| From **Down** or **Emergency Shutdown** back to another status | The running **downtime stops**: its duration is calculated. The child assets go back to **Operational** and their downtimes stop too. The assigned users receive a notification. |
| Between two operational statuses (for example **Standby** → **Operational**) | No downtime. |

## Downtimes tab

![The Downtimes tab of an asset](../static/img/image256.png)

The table lists all the downtimes of the asset: **Duration**, **Started On** and **Actions** (edit or remove a downtime). It contains the downtimes created automatically by status changes and those you add manually.

## Record a downtime manually

Use it to record a past breakdown that was not entered at the time.

1. Open the **Downtimes** tab of the asset.
2. Click **+ Add Downtime**.
3. In the **Add Downtime** window, fill in:
    - **Started On**: date and time the asset stopped;
    - **Hours** * and **Minutes** * (required): how long it was down.
4. Click **Add**.

![The Add Downtime window](../static/img/image257.png)

The downtime appears in the table and is counted in the [statistics](asset-details.md#statistics-tab) of the asset.
