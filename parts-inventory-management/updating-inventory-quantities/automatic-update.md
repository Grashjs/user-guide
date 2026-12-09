---
label: Automatic Update
order: 9
---

# Automatic stock updates

Atlas updates the stock of a part **as soon as it is added to a work order**, not when the work order is completed.

| What happens in the work order | Effect on the stock |
|---|---|
| You add a part | 1 unit is removed from the stock. |
| You change the quantity used (for example from 1 to 3) | The difference is removed (here 2 more units). |
| You lower the quantity or remove the part | The units are put back in the stock. |

Example: *Air Filter* has 10 units in stock. A technician adds it to a work order and sets the quantity to 2. The stock goes down to **8**, and the cost of the 2 filters is added to the cost of the work order.

!!!warning Not enough stock
If the quantity used is higher than the stock, Atlas refuses the change with the message *There is not enough of this part*. [Restock](manual-update.md) the part first, or correct its quantity.
!!!

When the stock goes below the **Minimum Quantity** of the part, Atlas sends a low stock alert. See [Low stock alerts](../parts/adding-new-parts.md#low-stock-alerts).

Parts marked **Non Stock** are never deducted.

All these movements are recorded and can be downloaded with **⋮** › **Export Part Transactions**.
