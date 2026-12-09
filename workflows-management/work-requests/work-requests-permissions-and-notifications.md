---
label: Requests Permissions And Notifications
order: 6
---

# Request permissions and notifications

## Permissions

What a user can do with requests depends on their **role**. See [Roles](../../initial-setup-and-configuration/setting/roles-setting.md).

| Action | Who can do it |
|---|---|
| **Send** a request | Users whose role can create requests, including the **Requester** role. People without an account can use a [request portal](../../initial-setup-and-configuration/setting/features/request-portals.md). |
| **See** requests | Users whose role can view requests: all of them, or only their own, depending on the role. |
| **Edit** a pending request | Its creator, the users assigned to it, and users whose role can edit the requests of others. |
| **Approve** or **reject** | Administrators (role that can view the **Settings**) and **Limited Admins**, if they can also create work orders. |
| **Delete** a request | Its creator, and users whose role can delete the requests of others. |

## Notifications

| Event | Who is notified |
|---|---|
| A request is **sent** | The administrators (users who can view the **Settings**) and the **Limited Admins**: notification in the app and email. |
| A request is **approved** | The requester (notification and email), and the other **Limited Admins**. |
| A request is **rejected** | The requester (notification and email, with a link to the request), and the other **Limited Admins**. |
| The **work order** of a request changes status | The requester, if **Enable work order updates for Requesters** is on. |

The work order created from a request then follows the rules of work orders: see [Work Order Permissions and Notifications](../work-order/managing-manual-work-orders/work-order-permissions-and-notifications.md).
