---
label: Introduction
order: 10
---

# What is a request?

A **request** is a message that says: *something needs maintenance*. Anyone in the company can send one: a machine operator, a supervisor, office staff… not only the maintenance team.

Example: an operator notices that a machine vibrates. From the shop floor, on their phone, they send a request with a description, the machine concerned and a photo. The maintenance manager reviews it and decides what to do.

## Request or work order?

| | Request | Work order |
|---|---|---|
| What it is | A **need** reported by someone. | An **instruction** to do the work. |
| Who creates it | Anyone, including users with the **Requester** role, or a visitor through a request portal. | The maintenance team. |
| What happens next | It is **approved** (a work order is created) or **rejected** (with a reason). | It is carried out, then completed. |

Not every request becomes a work order: some are duplicates, not needed, or handled otherwise.

## The life of a request

| Status | Meaning |
|---|---|
| **Pending** | The request is waiting for a decision. |
| **Approved** | A manager approved it: Atlas created a **work order** from it. |
| **Rejected** | A manager rejected it, with a **feedback** explaining why. The request shows *Cancelled*. |

The requester is kept informed at each step. See [Requests Permissions And Notifications](work-requests-permissions-and-notifications.md).

!!!tip Requests from people without an account
With a **request portal**, people outside Atlas (visitors, tenants, other departments) can send requests through a link or a QR code. See [Request Portals](../../initial-setup-and-configuration/setting/features/request-portals.md).
!!!

!!!info Request, work request, maintenance request
In Atlas, the menu and the screens say **Requests**. Other tools and older documents may say *work request* or *maintenance request*: it is the same thing.
!!!
