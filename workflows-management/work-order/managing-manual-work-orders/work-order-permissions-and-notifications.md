---
label: Work Order Permissions And Notifications
order: 80
---

# Work order permissions and notifications

## Permissions

What a user can do with work orders depends on their **role**. See [Roles](../../../initial-setup-and-configuration/setting/roles-setting.md) for the default roles and how to create custom ones.

| Action | Who can do it |
|---|---|
| **See** work orders | Users whose role can view work orders. Depending on the role, they see all the work orders, or only those they created or are assigned to. |
| **Create** a work order | Users whose role can create work orders. |
| **Edit** a work order (fields, status, timer, tasks, time, costs, parts) | Users whose role can edit the work orders of others, **plus** the creator of the work order, **plus** the users assigned to it (primary worker, additional workers, team members). |
| **Delete** a work order | Users whose role can delete the work orders of others, **plus** the creator of the work order. |

So a technician can always update the work orders they are assigned to, even if their role cannot edit the work orders of others.

## Notifications

| Event | Who is notified |
|---|---|
| A work order is **created** | Its primary worker, additional workers and the members of its team. |
| A work order is **edited** and new people are assigned | Only the **newly** assigned users. |
| A work order is **completed** | The administrators (users who can view the **Settings**). |
| The status of a work order created from a **request** changes | The requester, if **Enable work order updates for Requesters** is on (see [Requests settings](../../../initial-setup-and-configuration/setting/features/requests.md)). |

### Where notifications appear

**In the app (bell icon).** A badge on the bell (top right) shows that new notifications are waiting. Click the bell to see the list: for example *WorkOrder Daily check Motor vibration has been assigned to you*, with the date. Click a notification to open the work order. **Mark all as seen** clears the badge.

![The notifications list](../../../static/img/rev6/image106.png)

**On the mobile app.** The same notifications arrive as push notifications, even when the app is closed. Tap one to open the work order.

**By email.** Assigned users receive a *New Work Order* email with a **See more details** button that opens the work order in Atlas.

![A New Work Order email](../../../static/img/rev6/image107.png)

Emails about work orders are sent only if, in the user's profile, both **Email notifications** and **Email Updates for Work Orders and Messages** are on. See [Notifications Settings](../../../getting-started/subscription-process/company-already-using-atlas-cmms.md#notifications-settings).

**In the sidebar.** The number next to **Work Orders** shows the urgent work orders: not complete, and overdue or due within 2 days. See [Accessing Work Orders](readme.md).
