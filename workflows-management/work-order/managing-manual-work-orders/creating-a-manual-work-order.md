---
label: Creating A Manual Work Order
order: 90
---

# Creating a work order

**Path:** left sidebar › **Work Orders** › **+ Work Order**

## Where to create a work order

| From | How |
|---|---|
| **Work Orders** page | Click **+ Work Order** (top right). See the [toolbar](viewing-work-orders.md#toolbar). |
| **Calendar View** | Click a day or a time slot: the form opens with this date as **Due Date**. See [Calendar View](viewing-work-orders.md#calendar-view). |
| An **asset** | On the asset page, click **+ Work Order**: the asset is already filled in. See [Asset Details](../../../assets-management/asset-details.md). |
| A **location** | In the **Work Orders** tab of a location, click **+ Work Order**: the location is already filled in. See [Location details](../../../locations-management/viewing-locations/views.md#location-details). |

All open the same **Add Work Order** form.

## Fill in the form

Only **Title** is required, but the more you fill in, the easier the job is for the technician.

![The Add Work Order form, top: Title, Location, Asset, Asset status, dates](../../../static/img/rev6/image103.png)

### What and where

| Field | Description |
|---|---|
| **Title** * | Short summary of the job, for example *Fix leaking pipe*. Required. |
| **Description** | Details of the work to do: instructions, symptoms, safety notes. |
| **Image** | One picture, for example of the problem. |
| **Location** | Where the work is done. |
| **Asset** | The equipment concerned. If you chose a **Location** first, the list only shows the assets of this location. |
| **Asset status** | New status to give to the asset, for example **Down**. The asset status changes as soon as the work order is created. See [Asset Status and Downtimes](../../../assets-management/asset-status-and-downtimes.md). |

### When and how urgent

| Field | Description |
|---|---|
| **Due Date** | Date and time by which the work must be done. A work order not complete after this date is **overdue**. |
| **Expected start date** | Date and time the work should start. It places the work order in the [Calendar View](viewing-work-orders.md#calendar-view) and the [Workload View](viewing-work-orders.md#workload-view). |
| **Estimated Duration in Hours** | Time you expect the job to take, for example *1* or *2.5*. Used to plan the workload of each user. |
| **Priority** | **None**, **Low**, **Medium** or **High**. See [Tip 1: Priority assignment](../../../tips-annexes/tip-1-priority-assignment.md). |
| **Category** | Type of work, for example *Electrical*, *Plumbing*, *HVAC*. See [Work Order Categories](../../../initial-setup-and-configuration/configurations/categories-configuration.md#work-order-categories). |

### Who

![The Add Work Order form, bottom: people, Tasks, Requires Signature and Add](../../../static/img/image262.png)

| Field | Description | Example |
|---|---|---|
| **Primary Worker** | The person responsible for the work order: they do it or organize it, and they are the main contact. | The senior HVAC technician on an air conditioning repair. |
| **Additional Workers** | Other users who help, often for a specific part of the job. | An electrician and a plumber who help the HVAC technician. |
| **Contractors** | External companies that take part in the job. | The company that maintains the elevators. |
| **Team** | A team responsible for the work order. All its members can see and update it. | The *Facilities* team for a building-wide job. |

All the assigned users (primary worker, additional workers and team members) receive a notification. See [Work Order Permissions and Notifications](work-order-permissions-and-notifications.md).

### Tasks, files and signature

| Field | Description |
|---|---|
| **Tasks** | A list of steps for the technician to fill in. See [Add tasks](#add-tasks). |
| **Files** | Documents: manual, plan, procedure… |
| **Requires Signature** | When it is on, the work order can only be completed with a **signature**. See [Work Order Completion and Feedback](editing-work-orders/work-order-completion-and-feedback.md). |

If your administrator added [custom fields](../../../initial-setup-and-configuration/setting/features/work-orders.md#custom-fields) or made some fields **required** or **hidden** (see [Configure fields](../../../initial-setup-and-configuration/setting/features/work-orders.md#configure-fields)), the form may look slightly different.

Click **Add** at the bottom of the form. The work order appears in the list.

## Add tasks

Tasks are the steps the technician must follow and fill in, for example *Check the oil level* or *Read the pressure*.

1. In the form, click the **+** on the **Tasks** line (*Assign Custom Tasks for technicians to fill out*).
2. The **Add Tasks** window opens on the **Edit** tab.

![The Add Tasks window, Edit tab](../../../static/img/image263.png)

3. Add tasks in one of two ways:
    - click **+ Task** to add an empty task, type its name and choose its type in the list next to it (by default **Sub-task Status**);
    - click **+ Checklist**, then choose a ready-made checklist in **Select Checklist**: all its tasks are added at once. See [Checklist Setting](../../../initial-setup-and-configuration/setting/checklist-setting.md).
4. For each task, you can:
    - drag the **⠿** handle to change the order;
    - click the red **−** to remove the task;
    - click **⋮** to **assign a user** or **assign an asset** to this task.
5. Click **Preview** to see the tasks as the technician will see them.

![The Add Tasks window, Preview tab](../../../static/img/image264.png)

6. Click **Add Tasks**.

The **Tasks** line of the form now shows the number of tasks, for example *1 Tasks*.

### Task types

| Type | What the technician fills in |
|---|---|
| **Sub-task Status** | A status: **Open**, **In Progress**, **On Hold** or **Complete**. |
| **Text Field** | Free text. |
| **Number Field** | A number, for example a temperature. |
| **Inspection Check** | **Pass**, **Flag** or **Fail**. |
| **Multiple Choices** | One of the options you define. |
| **Meter Reading** | A reading of the [meter](../../meters/managing-meters.md) you choose. |

!!!info Availability
The **+ Checklist** button works only if your plan includes checklists. Otherwise it shows *Please Upgrade to use Checklists*.
!!!
