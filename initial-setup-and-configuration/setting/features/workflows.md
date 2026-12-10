---
label: Workflows
order: 10
---

# Workflows

A **workflow** is an automatic rule that Atlas applies for you, built like a sentence: **If** something happens, **And** some conditions are met, **Then** Atlas does an action.

For example: *If a work order is created, and its priority is High, then assign it to the Maintenance team.* Once saved, the rule runs on its own every time the event happens: nobody has to think about it.

**To open the workflows:** click **Settings** in the side menu, open the **Features** tab, then click **Set Preferences** on the **Workflows** line.

[!badge variant="warning" text="Administrators only"]

![The Workflows page](../../../static/img/image206.png)

!!!info Number of workflows per plan
All plans can create **1 workflow**. To create more, your company needs the **Business** plan.
!!!

## How a workflow is built

A workflow has four parts:

| Part | Required | What it is |
|---|:---:|---|
| **Title** | Yes | The name of the workflow, to recognize it in the list. Describe what it does, for example *High priority work orders to Maintenance team*. |
| **If** | Yes | The **event** that starts the workflow, for example *A Work Order is created*. |
| **And (Optional)** | No | One or more **conditions**. The workflow only runs if **all** the conditions are met. Without condition, it runs every time the event happens. |
| **Then** | Yes | The **action** Atlas performs, with its value, for example *Assign the team* → a team. |

![The workflow creation form](../../../static/img/image207.png)

## Create a workflow

This example automatically assigns every new **High priority** work order to a team.

1. Click **Create Workflow**.
2. In **Title**, type a name, for example *High priority work orders to Maintenance team*.
3. Under **If**, choose the event: **A Work Order is created**.

![The If list, with the ten events](../../../static/img/image208.png)

4. Under **And (Optional)**, click **Add condition**, then choose **The priority is**.

![The list of conditions for work orders](../../../static/img/image209.png)

5. In the list that appears below the condition, choose the value: **High**.

![The values of the priority condition](../../../static/img/image210.png)

6. Under **Then**, choose the action: **Assign the team**.

![The list of actions for work orders](../../../static/img/image211.png)

7. In the list that appears below the action, choose the team.
8. Click **Save**.

![The completed workflow, ready to be saved](../../../static/img/image212.png)

Atlas shows *Workflow created successfully* and the new workflow appears in the list.

![The new workflow in the list, with the success message](../../../static/img/image213.png)

To add more conditions, click **Add condition** again. To remove a condition, click the red bin icon next to it.

## Manage your workflows

- **Edit** a workflow: click its title in the list, change it, then click **Save**.
- **Delete** a workflow: click **Delete** on its line, then confirm.

!!!warning Disabled workflows
If your company moves from the Business plan to a plan that allows only 1 workflow, Atlas keeps the **first workflow you created** active and **disables the others**. A disabled workflow shows the label **Disabled** in the list and can't be opened. It becomes active again if you return to the Business plan.
!!!

## All events, conditions and actions

The conditions and actions you can choose depend on the event chosen under **If**.

### Work order events

**If:** *A Work Order is created*, *A Work Order is closed* or *A Work Order is archived*.

| And (conditions) | Then (actions) |
|---|---|
| The priority is · The asset is · The location is · The user is · The team is · The category is · Is created between · The Due date is between · The Due date is after · The status is · The title contains | Assign the priority · Assign the Asset · Assign the Location · Assign the user · Assign the team · Assign the category · Add checklist · Send reminder email |

### Request events

**If:** *A request is created*, *A request is approved* or *A request is rejected*.

| And (conditions) | Then (actions) |
|---|---|
| The priority is · The asset is · The location is · The user is · The team is · The category is · Is created between · The Due date is between · The Due date is after · The title contains | Assign the priority · Assign the Asset · Assign the Location · Assign the user · Assign the team · Assign the category · Add checklist · **Approve** · Send reminder email |

For *A request is rejected*, the condition **The status is** is also available.

### Purchase request events

**If:** *A purchase request is created* or *A purchase request is updated*.

| And (conditions) | Then (actions) |
|---|---|
| The vendor is · The category is · The status is · The Due date is between · The Due date is after | Assign the vendor · Assign the category · Approve · Reject · Send reminder email |

### Task event

**If:** *A task is updated*. A task is a line of a work order checklist.

| And (conditions) | Then (actions) |
|---|---|
| The name is · The name contains · The value is · The value contains · The value is superior to · The value is inferior to | Create a request · Create a Work Order · Set asset status |

### Part event

**If:** *A part is updated*.

| And (conditions) | Then (actions) |
|---|---|
| The Part is · The quantity is inferior to | Create a Purchase Request |

## Workflow ideas

| Need | If | And | Then |
|---|---|---|---|
| Send urgent work to the right person | A Work Order is created | The priority is → High | Assign the user → a senior technician |
| Route requests by location | A request is created | The location is → Building A | Assign the team → Building A team |
| Approve trusted requests automatically | A request is created | The category is → Cleaning | Approve |
| Never run out of a critical part | A part is updated | The Part is → Filter X · The quantity is inferior to → 5 | Create a Purchase Request → 10 |
| React to an abnormal inspection value | A task is updated | The name is → Temperature · The value is superior to → 80 | Create a Work Order |
