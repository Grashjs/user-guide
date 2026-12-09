---
label: Creating A Request
order: 7
---

# Creating a request

**Path:** left sidebar › **Requests** › **+ Request**

## Send a request

1. Click **+ Request** (top right).
2. Fill in the **Add Request** form.

![The Add Request form](../../static/img/image137.png)

| Field | Description |
|---|---|
| **Title** * | Short summary of the problem, for example *Office is too cold*. Required. |
| **Description** | Details: what you see, since when, how it affects the work. |
| **Location** | Where the problem is. |
| **Asset** | The equipment concerned. If you chose a **Location** first, the list only shows the assets of this location. |
| **Priority** | **None**, **Low**, **Medium** or **High**. See [Tip 1: Priority assignment](../../tips-annexes/tip-1-priority-assignment.md). |
| **Due Date** | Date by which the work should be done. |
| **Expected start date** | When the work could start. |
| **Estimated Duration in Hours** | How long you think the job takes, if you know. |
| **Category** | Type of request. Requests use the [work order categories](../../initial-setup-and-configuration/configurations/categories-configuration.md#work-order-categories). |
| **Primary Worker**, **Team** | Who you would like to handle the work. |
| **Image**, **Files** | A photo of the problem and other documents. |

3. Click **Add** at the bottom of the form.

![The Add button of the request form](../../static/img/image281.png)

The request is created with the status **Pending**, and the managers are notified.

!!!info The form can differ
An administrator can make some fields **required** (for example **Asset**, shown with *) or **hidden**. See [Requests settings](../../initial-setup-and-configuration/setting/features/requests.md#configure-fields).
!!!

## Approve or reject a request

Who can decide: users whose role can view the **Settings** (administrators) or with the **Limited Admin** role, and who can create work orders.

1. Open the **pending** request from the list. Its panel shows the **Request details** and two buttons: **Reject** and **Approve**.
2. Read the request: description, asset, location, photos.

### Approve

1. Click **Approve**.
2. If the request concerns an asset, choose the new **Asset status** (for example **Down** if the asset does not work), then click **Approve** again. Click **Go back** to cancel.
3. Atlas **creates the work order** right away, with the information of the request (title, description, priority, asset, location, people, files…), and opens it.

Then complete the work order if needed: primary worker, tasks, dates… See [Editing and reassigning a work order](../work-order/managing-manual-work-orders/editing-work-orders/reassign-work-order.md).

The new work order shows **Requested By** (who sent the request) and **Approved By** (who approved it).

![A work order created from a request: Requested By and Approved By](../../static/img/image285.png)

!!!tip Automatic assignment
If **Auto-assign requests** is on in the [Requests settings](../../initial-setup-and-configuration/setting/features/requests.md#preferences), the work order is assigned automatically to the person who approved the request.
!!!

### Reject

1. Click **Reject**.
2. In the window, write a **Feedback** (required): why the request is rejected, for example *To be planned as a CAPEX project*.
3. Click **Reject**.

The request becomes **Rejected** and shows *Cancelled*. The requester receives a notification and an email, and can read the feedback.
