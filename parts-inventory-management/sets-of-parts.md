---
label: Sets Of Parts
order: 8
---

# Sets of parts

**Path:** left sidebar › **Parts/Inventory** › **Sets of Parts** (or the **Sets Of Parts** tab of the Parts & Inventory page)

A **set of parts** is a group of parts often used together: a kit, a bundle or a package. Example: an *Engine yearly service* set with the oil filter, the air filter and the V-belt.

Sets save time when you add parts to a work order: you select the set, and all its parts are added at once. Nothing is forgotten.

## The Sets Of Parts tab

![The Sets Of Parts tab and the + Sets of Parts button](../static/img/image77.png)

The table shows, for each set: **ID**, **Name**, **Parts** (the parts it contains), **Total Cost** (the sum of the costs of its parts) and **Date Created**. As for parts, you can switch between **List View** and **Card View**.

When you have no set yet, the page shows *Manage your inventory by combining inventory part items into a single item which can be a kit, bundle or package*.

## Create a set

Create the parts first: a set can only contain existing parts. See [Adding New Parts](parts/adding-new-parts.md).

1. On the **Sets Of Parts** tab, click **+ Sets of Parts** (top right).
2. In the **Add Set** window, type the **Name** of the set (required).
3. Under **Parts**, click **+ Add Parts**.

![The Add Set window](../static/img/image78.png)

4. The **Select Parts** window opens. Check the parts to include. You can:
    - use **Search** to find a part by its name;
    - open the **Sets Of Parts** tab and check an existing set to add all its parts at once.
5. Click **Add Parts**.

![The Select Parts window](../static/img/image79.png)

6. Back in the **Add Set** window, click **Create Set**.

A green message *The Set has been created successfully* confirms it.

## Edit or delete a set

Click a set in the list to open its details: its parts and its total cost.

- To edit it, click the **pencil** icon. The **Edit Set** window opens: change the name or the parts, then save.
- To delete it, click the **trash** icon and confirm *Are you sure you want to delete this Set?*. The parts themselves are not deleted.

## Use a set in a work order

In a work order, open the parts selection: the **Select Parts** window has the same **Parts** and **Sets Of Parts** tabs. Checking a set adds **each of its parts** to the work order, with a quantity of 1. You can then change the quantity of each part.

Each part is then deducted from the stock like any part added on its own. See [Automatic Update](updating-inventory-quantities/automatic-update.md).
