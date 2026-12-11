---
label: Purchase Requests
icon: checklist
order: 992
---

# Purchase Requests

**Path:** left sidebar › **Purchase Requests**

A **purchase request** is a request to **buy parts** from a vendor. It lists the parts and quantities to order, the vendor, the delivery address and the terms. An administrator **approves** or **rejects** it. When it is approved, the ordered quantities are **added to the stock** of the parts.

In the left sidebar, click **Purchase Requests**.

![The Purchase Requests entry in the left sidebar](static/img/image299.png)

Use it, for example, when a [low stock alert](parts-inventory-management/parts/adding-new-parts.md#low-stock-alerts) tells you that a part is running out.

## The list of purchase requests

![The Purchase Requests page](static/img/image296.png)

| Element | What it does |
|---|---|
| **Search** | Searches the purchase requests by the text you type. |
| **+ Purchase Request** | Opens the form to create a purchase request. |

The table shows, for each purchase request: **ID**, **Name**, **Number of Items**, **Total Cost**, **Total Quantity**, **Category**, **Status** (**Pending**, **Approved** or **Rejected**), **Shipping To**, **Shipping Address**, **Phone**, **Created By** and **Date Created**.

When there is none yet, the page shows *Manage your Purchase Requests in a single place*.

## Create a purchase request

1. Click **+ Purchase Request** (top right).
2. Fill in the **New Purchase Request** form (see the tables below). Only **Name** is required, and you must add **at least one part**.
3. Click **+ Add Parts**, check the parts to order in the **Select Parts** window (or a whole [set of parts](parts-inventory-management/sets-of-parts.md) in the **Sets Of Parts** tab), then click **Add Parts**.

![The Select Parts window](static/img/image298.png)

4. Set the **quantity** to order for each part. The **Total** shows the cost of the order (quantity × unit cost of each part).
5. Click **Submit** at the bottom of the form.

![The New Purchase Request form](static/img/image297.png)

### Purchase Request Details

| Field | Description |
|---|---|
| **Name** * | Name of the purchase request, for example *Filters – Q1 restock*. Required. |
| **Category** | Type of purchase. See [Purchase Request Categories](initial-setup-and-configuration/configurations/categories-configuration.md#purchase-request-categories). |
| **Due Date** | Date by which the parts are needed. |
| **Additional Details** | Any information for the approver or the vendor. |
| **Vendor** | The [vendor](initial-setup-and-configuration/vendors-contractors-records/vendor-configuration.md) to order from. |
| **+ Add Parts** and **Total** | The parts to order, their quantities and the total cost. |

### Shipping Information

Where the vendor must deliver: **Company Name**, **Ship To** (person or department), **Address**, **City**, **State**, **Zip Code**, **Phone** and **Fax Number**.

### Additional Information

| Field | Description |
|---|---|
| **Purchase Request Date** | Date of the request. |
| **Notes** | Free notes. |
| **Requisitioner** | The person who asks for the purchase. |
| **Terms** | Payment or delivery terms agreed with the vendor. |
| **Shipping Method** | How the parts are shipped, for example *Express courier*. |
| **Approve while submitting** | Only for administrators. On: the purchase request is approved at once when you submit it, and the stock is updated. |

When a purchase request is created, the administrators and the **Limited Admins** receive a notification with its name and total cost, and an email.

## Approve or reject a purchase request

Who can decide: the administrators (users whose role can view the **Settings**).

1. Click a **pending** purchase request in the list to open it. It has four tabs: **Details**, **Parts**, **Shipping Information** and **Additional Information**.
2. Check the parts and quantities in the **Parts** tab. While the request is pending, the quantities can still be changed.
3. Click **Approve** or **Reject**.

| Decision | What happens |
|---|---|
| **Approve** | The status becomes **Approved**, and the ordered quantity of each part is **added to its stock** right away. |
| **Reject** | The status becomes **Rejected**. The stock does not change. |

!!!warning Approve when the parts are ordered or received
Approval adds the quantities to the stock **immediately**, not when the parts are delivered. Agree in your team on when to approve: when the order is sent, or when the parts arrive. An approved purchase request cannot be approved again.
!!!

If the parts arrive in a different quantity, correct the stock of the part. See [Manual Update](parts-inventory-management/updating-inventory-quantities/manual-update.md).

## Automate with workflows

A [workflow](initial-setup-and-configuration/setting/features/workflows.md) can react when *a purchase request is created* or *updated*, for example to notify a manager.

!!!info Availability
Purchase Requests require a plan that includes them, and a role that gives access to them. See [Roles](initial-setup-and-configuration/setting/roles-setting.md).
!!!
