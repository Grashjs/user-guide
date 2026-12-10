---
label: General navigation tips
order: 9
---

# Navigating Atlas CMMS

This page explains how the Atlas CMMS screen is organized and gives a few tips to move around efficiently.

## The side menu

The **side menu**, on the left of the screen, gives access to every module of Atlas. It stays visible on every screen.

![The side menu](../static/img/image16.png)

| Menu item | What you find there | Learn more |
|---|---|---|
| **Work Orders** | All work orders, in list, calendar, column or workload view | [Work orders](../workflows-management/work-order/definition.md) |
| **Preventive Maintenance** | Scheduled maintenance tasks that create work orders automatically | [Preventive maintenance](../workflows-management/preventive-maintenance-pm/definition.md) |
| **Statistics** ▾ | Dashboards to analyze your maintenance activity | [Statistics](../analytics/index.md) |
| › Work Orders › Status Report | Work orders by status | [Status report](../analytics/work-orders/status-report.md) |
| › Work Orders › Work Order analysis | Work order trends and breakdowns | [Work order analysis](../analytics/work-orders/work-order-analysis-dashboard.md) |
| › Work Orders › Work Order Aging | How long work orders stay open | [Work order aging](../analytics/work-orders/work-order-aging-dashboard.md) |
| › Work Orders › Time and Cost | Time spent and costs of work orders | [Time and cost](../analytics/work-orders/time-and-cost-dashboard.md) |
| › Assets › Reliability Dashboard | Downtime and reliability of your assets | [Reliability dashboard](../analytics/assets/reliability-dashboard.md) |
| › Assets › Total Maintenance Cost | Maintenance costs per asset | [Total maintenance cost](../analytics/assets/asset-cost-analysis.md) |
| › Parts › Parts Consumption | Parts used and their cost | [Parts consumption](../analytics/parts/parts-consumption.md) |
| › Requests › Request Analysis | Volume, priority and trends of requests | [Request analysis](../analytics/request-analysis-dashboard/request-analysis.md) |
| **Requests** | Requests submitted by users | [Requests](../workflows-management/work-requests/introduction.md) |
| **Assets** | Your equipment and machines | [Assets](../assets-management/introduction-to-assets/definition.md) |
| **Locations** | Your sites, buildings and areas | [Locations](../locations-management/introduction-to-locations/definition.md) |
| **Parts/Inventory** ▾ | Your spare parts stock | |
| › Parts | Individual spare parts and their quantities | [Viewing parts inventory](../parts-inventory-management/parts/viewing-parts-inventory.md) |
| › Sets of Parts | Groups of parts often used together | [Sets of parts](../parts-inventory-management/sets-of-parts.md) |
| **Purchase Requests** | Requests to buy parts from a vendor | [Purchase Requests](../purchase-requests.md) |
| **Meters** | Readings such as hours of use, temperature or mileage | [Meters](../workflows-management/meters/definition.md) |
| **People & Teams** ▾ | The users of your company | |
| › People | Users, their roles and invitations | [People configuration](../initial-setup-and-configuration/people-and-teams-configuration/people-configuration.md) |
| › Teams | Groups of users who work together | [Teams configuration](../initial-setup-and-configuration/people-and-teams-configuration/teams-configuration.md) |
| **Vendors & Contractors** ▾ | Your external partners | |
| › Vendors | Your suppliers | [Vendor configuration](../initial-setup-and-configuration/vendors-contractors-records/vendor-configuration.md) |
| › Contractors | External companies doing maintenance work | [Contractor configuration](../initial-setup-and-configuration/vendors-contractors-records/contractor-configuration.md) |
| **Categories** | Categories used to classify work orders, assets, parts, meters and more | [Categories](../initial-setup-and-configuration/configurations/categories-configuration.md) |
| **Files** | All the files uploaded in Atlas | *Coming soon* |
| **Settings** | Company-wide configuration | [Settings](../initial-setup-and-configuration/setting/general-settings.md) |

Items with an arrow (▾) contain a sub-menu: click the item to open it, then select a sub-item. Sub-items are shown above with a **›**.

!!!info Tabs inside a page
Some pages also have **tabs** at the top instead of a sub-menu: for example the **Work Orders** views (List, Calendar, Column, Workload) and the **Settings** tabs (General, Features, Roles, Checklists, Integrations). They are described in the chapter of each module.
!!!

!!!info You don't see every item?
The menu only shows what your **role** allows you to see. Some items also depend on your **subscription plan** or on your company's settings. See [User Roles And Benefits](user-roles-and-benefits.md).
!!!

### Counters

A number next to a menu item tells you that something needs your attention:

| Counter next to… | Shows the number of… |
|---|---|
| **Work Orders** | Work orders not completed and due within the next 2 days, or already overdue |
| **Requests** | Requests waiting for approval (not shown to Requesters) |

### Shortcuts at the bottom of the menu

The bar at the bottom of the side menu contains four buttons, from left to right:

| Button | Action |
|---|---|
| Arrow | **Upgrade Now**: opens the subscription plans |
| Question mark | **Documentation**: opens this user guide |
| Calendar | **Work Orders Calendar**: opens the work orders in calendar view |
| Power | **Sign out** |

## The top bar

At the top of the screen, you find:

- on the left, a **back arrow** and the **name of the current page**;
- on the right, the **notifications** bell and your **user icon**, which opens the user menu (My account, My company, Documentation, Get Mobile App, Sign out).

![The back arrow and the page name](../static/img/image18.png)

!!!warning Use the back arrow, not your browser's
Your browser's **Back** button does not always take you to the previous screen in Atlas. To go back reliably, use the **back arrow** at the top left of the page.
!!!

## Lists

Most modules display their items in a list (a table). In every list:

- **Rows per page**: at the bottom right, choose how many items to display per page: 10, 20 or 50.
- **Columns**: drag the edge of a column header to make it wider or narrower.
- **Filters**: in Work Orders, Preventive Maintenance and Requests, the filters you set are kept when you leave the page and come back.

![The Rows per page selector](../static/img/image17.png)

## Leaving a form without saving

If you close a work order, asset, location or meter form while it contains unsaved changes, Atlas asks you to confirm: **Discard unsaved changes?** Choose **Discard changes** to leave without saving, or stay on the form to keep your changes.

## Refreshing data

After a large change, such as an [import](../assets-management/adding-new-asset/importing-from-a-template.md), refresh the page in your browser to make sure you see the latest data.

## Getting help

- **Documentation**: available from the user menu and from the bottom of the side menu.
- **Mobile app**: select **Get Mobile App** in the user menu and scan the QR code with your phone.
