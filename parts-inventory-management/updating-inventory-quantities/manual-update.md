---
label: Manual Update
order: 10
---

# Updating quantities manually

**Path:** left sidebar › **Parts/Inventory** › **Parts** › click a part › **Restock** (cart icon)

When new parts arrive, add them to the stock with **Restock**.

1. Open the part: click its row in the list.
2. Click the **cart** icon at the top right of the details panel (third icon). See [Part details](../parts/viewing-parts-inventory.md#part-details).
3. In the **Restock part** window, fill in:
    - **Quantity** * (required): the number of units received. It must be greater than 0;
    - **Description**: a note, for example the delivery or invoice number.
4. Click **Restock**.

The quantity is **added** to the current stock: a part with 10 units restocked with 5 now has 15. A green message *The operation is a success* confirms it.

Each restock is recorded. You find it with the other stock movements in **⋮** › **Export Part Transactions**. See [Export and import](../parts/viewing-parts-inventory.md#export-and-import).

## Correct the quantity

If the stock in Atlas does not match the real stock (after an inventory count, for example), edit the part and change the **Quantity** field. See [Edit a part](../parts/modifying-part-details.md#edit-a-part).

!!!info Non Stock parts
Restock has no effect on a part marked **Non Stock**: Atlas does not track its quantity.
!!!
