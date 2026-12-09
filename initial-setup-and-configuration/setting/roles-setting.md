---
label: Roles Setting
order: 6
---

# Roles Setting

A **role** defines what a user can **see** and **do** in Atlas, module by module. Every user has one role.

The **Roles** tab lists the roles of your company and lets an administrator create **custom roles**, for example *Maintenance Planner* or *Storekeeper*, when the six default roles don't match your organization.

**To open it:** click **Settings** in the side menu, then the **Roles** tab.

[!badge variant="warning" text="Administrators only"]

## Roles Management

The **Roles Management** page shows the number of roles and lists them in a table.

![The Roles Management page](../../static/img/image30.png)

| Column | What it shows |
|---|---|
| **Name** | The name of the role |
| **Users** | The number of users who have this role |
| **External ID** | An optional identifier, to match the role with another system of your company. Hidden by default. |
| **Type** | **PAID**: users with this role count toward the user limit of your subscription. **FREE**: they don't. |
| **Actions** | **Edit** and **Delete** buttons, only for custom roles |

## Default roles

Atlas comes with **six default roles**: **Administrator**, **Limited Administrator**, **Technician**, **Limited Technician** (all PAID), **View Only** and **Requester** (both FREE).

The default roles **can't be edited or deleted**: they have no action buttons. To know what each one can do, see [User Roles And Benefits](../../getting-started/user-roles-and-benefits.md).

## Create a custom role

1. On the **Roles Management** page, click **Create Role**. The **Add new role** window opens.
2. In **Name**, type the name of the role, for example *Maintenance Planner*. This field is required.
3. In **Description**, explain what the role is for, for example *Plans work orders and preventive maintenance, without deleting anything*.
4. In **External ID**, type an identifier if you need one. Otherwise, leave it empty.
5. Under **Permissions**, tick the boxes to grant the permissions, module by module (see below).
6. Scroll down and click **Add new role**.

![The Add new role window](../../static/img/image31.png)

![The end of the window, with the Add new role button](../../static/img/image214.png)

!!!warning Custom roles are paid
A custom role is always **PAID**: its users count toward the user limit of your subscription.
!!!

!!!info Plan required
Creating, editing and deleting custom roles depends on your subscription plan. If your plan doesn't include it, the button shows **Upgrade to create role**.
!!!

### Permissions

The **Permissions** table has one line per module and five columns. Tick a box to grant the permission.

| Column | The user can… |
|---|---|
| **View** | Open the module and see the items they created or that concern them |
| **View other** | See the items **created by someone else**, for example all the work orders of the company |
| **Create** | Create new items in the module |
| **Edit** | Modify the items created by someone else. Users can always edit what they created themselves. |
| **Delete** | Delete the items created by someone else |

The modules of the table are: **People & Teams**, **Categories**, **Work Orders**, **Preventative Maintenance Trigger**, **Assets**, **Parts & Sets of Parts**, **Purchase Requests**, **Meters**, **Vendors & Contractors**, **Files**, **Locations**, **Settings**, **Requests** and **Analytics**.

!!!tip You can only grant what you have
You can't give a role a permission that your own role doesn't have. For example, a Limited Administrator can't create a role with access to **Settings**.
!!!

### Example: a Maintenance Planner role

A planner prepares the work but doesn't delete anything and doesn't change the company settings.

| Module | View | View other | Create | Edit | Delete |
|---|:---:|:---:|:---:|:---:|:---:|
| Work Orders | ✅ | ✅ | ✅ | ✅ | |
| Preventative Maintenance Trigger | ✅ | ✅ | ✅ | ✅ | |
| Assets, Locations, Parts & Sets of Parts | ✅ | ✅ | | | |
| Requests | ✅ | ✅ | | | |
| Analytics | ✅ | ✅ | | | |
| Settings | | | | | |

## Edit or delete a custom role

In the **Actions** column of a custom role:

- **Edit**: the **Edit role** window opens, with the same fields as when you created it. Change them, then click **Save**.
- **Delete**: Atlas asks you to confirm.

## The table toolbar

Above the table, four buttons let you adapt the display. They work the same way in the other tables of Atlas.

| Button | What it does |
|---|---|
| **Columns** | Show or hide columns, for example **External ID**. Use **Hide all** or **Show all** to change all of them at once. |
| **Filters** | Show only some lines: choose a column, an operator (for example *contains*) and a value. |
| **Density** | Change the height of the lines: **Compact**, **Standard** or **Comfortable**. |
| **Export** | **Download as CSV** to get the table in a file, or **Print** it. |

![The Columns menu](../../static/img/image215.png)

![The Filters menu](../../static/img/image216.png)

![The Density menu](../../static/img/image217.png)

![The Export menu](../../static/img/image218.png)
