---
label: Home Screen
order: 10
---

# The Atlas CMMS mobile app

The **mobile app** gives you Atlas on your phone, for the work done on site: open a work order, fill in its tasks, take photos, scan an asset. You sign in with the **same email address and password** as on the web version, and you find the same data.

To install it, open the **user menu** in the web version, select **Get Mobile App** and scan the QR code with your phone.

This page describes the **Home** screen, which opens when you start the app.

![The Home screen of the mobile app, with a number on each element](img/image313.png){width="400"}

| No. | Element | What it does |
|---|---|---|
| 1 | **Gear icon** | Opens the **Settings**: your profile, offline mode, sign out, and the version of the app. |
| 2 | **Scan** | Finds an asset by scanning its code. See [Scan an asset](#scan-an-asset). |
| 3 | **Statistics** (bars) | Shows the figures of completed work orders. See [Statistics](#statistics). |
| 4 | **Notifications** (bell) | Opens your notifications. A red number shows how many are unread. |
| 5 | **Assets** (box) | Opens the list of your [assets](../assets-management/introduction-to-assets/definition.md). |
| 6 | **Only assigned to me** | Limits the figures below to the work orders assigned to you. |
| 7 | **Work order counters** | The number of work orders by status, due date and priority. See [Work order counters](#work-order-counters). |
| 8 | **Work Orders** | Opens the list of [work orders](../workflows-management/work-order/definition.md). |
| 9 | **+** | Creates something new. See [Create from your phone](#create-from-your-phone). |
| 10 | **Requests** | Opens the list of [requests](../workflows-management/work-requests/introduction.md), to follow them or answer them. |
| 11 | **More** | Opens the other modules. See [The More menu](#the-more-menu). |

!!!info Some buttons may be missing
The app only shows what your [role](../initial-setup-and-configuration/setting/roles-setting.md) allows. For example, a user who cannot view assets does not see **Scan** (2) and **Assets** (5).
!!!

## Work order counters

Each line shows a number of work orders. **Tap a line** to open the list of these work orders.

| Line | Work orders counted |
|---|---|
| **Open** | Work not started yet. |
| **On Hold** | Work paused, for example while waiting for a part. |
| **In Progress** | Work under way. |
| **Complete** | Work finished. |
| **Today** | Work orders **due today** that are not complete. |
| **High priority** | Work orders with a **High** priority that are not complete. |

By default, the numbers cover the work orders of the whole company. Turn on **Only assigned to me** to see only yours: the numbers change, and so do the lists that open when you tap a line. The app remembers your choice.

To refresh the numbers, pull the screen down.

## Scan an asset

Scanning opens an asset without searching for it in the list.

1. Tap the **Scan** icon (2).
2. Choose **NFC** to read an NFC tag, or **Barcode/QR code** to use the camera.
3. Hold the phone near the tag, or point the camera at the code. The asset opens.

If no asset has this code, the app tells you. Scanning requires a plan that includes it.

## Statistics

The **Statistics** icon (3) shows two figures, each for **This week** (the last 7 days) and for **All time**:

- **Complete Work Orders**: the number of work orders completed;
- **Compliant Work Orders**: the share of work orders completed **before their due date**. A work order without a due date counts as compliant.

These figures cover the whole company, even when **Only assigned to me** is on. For detailed dashboards, use [Statistics](../analytics/index.md) in the web version.

## Create from your phone

Tap **+** (9), then choose what to create: **Work Order**, **Request**, **Asset**, **Location**, **Part**, **Meter** or **User**. The list only contains what your role allows you to create.

![The Create menu, opened with the + button](img/image316.png){width="300"}

Without a connection, you can only create a work order, and only if [offline mode](offline-mode.md#create-a-work-order-offline) is on.

## The More menu

**More** (11) opens the other modules of Atlas:

| Module | What you find there |
|---|---|
| **Locations** | Your sites, buildings and zones |
| **Assets** | Your equipment and machines |
| **Parts** | Your spare parts and their stock |
| **Meters** | Your meters and their readings |
| **People & Teams** | The users and teams of your company |
| **Vendors & Contractors** | Your suppliers and service providers |

## Work without a connection

You can prepare work orders on your phone and carry them out without Internet. See [Working offline with the mobile app](offline-mode.md).
