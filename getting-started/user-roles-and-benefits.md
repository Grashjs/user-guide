---
label: User Roles And Benefits
order: 10
---

# User roles

In Atlas CMMS, every user has a **role**. The role defines what the user can **see**, **create**, **edit** and **delete** in each module (work orders, assets, parts, settings…).

Atlas comes with **six default roles**. An administrator assigns one of them to each user when inviting or creating them, and can also create custom roles.

## Default roles

| Role | What this user can do | Counts as a paid user |
|---|---|:---:|
| **Administrator** | Everything: see, create, edit and delete in all modules, including **Settings**. | Yes |
| **Limited Administrator** | Sees everything except **Settings**. Can create and edit in all modules, except people and teams. Cannot create requests. Cannot delete what other users created. | Yes |
| **Technician** | Creates work orders, assets, locations and files. Sees the work orders, parts, locations and assets of the whole company. Edits and deletes **only what they created**. | Yes |
| **Limited Technician** | Sees **only the work orders assigned to them**. Sees assets, parts and locations, but creates nothing except files. | Yes |
| **View Only** | Sees everything except **Settings**. Cannot create, edit or delete anything. | No |
| **Requester** | Submits requests and follows **their own** requests. Sees nothing else. | No |

!!!tip Free roles
**View Only** and **Requester** users do not count toward the user limit of your subscription. You can give access to as many requesters and viewers as you need, for example to let all production staff report problems.
!!!

## Which role for which job?

The table below suggests a default role for common jobs in a maintenance organization. Adapt it to how your company works.

| Role | Typical jobs | Why this role |
|---|---|---|
| **Administrator** | Maintenance Manager, Engineering Manager, Facility Manager, IT Support / Systems Analyst | Full access for strategic management, cost tracking and system configuration |
| **Limited Administrator** | Maintenance Supervisor, Team Leader / Shift Leader, Maintenance Planner / Scheduler, Spare Parts Responsible / Inventory Clerk, Project Manager (new installations), Quality Control Inspector, Reliability Engineer | They manage teams, plan work and update inventory, but don't need to change the system settings |
| **Technician** | Skilled Technician / Specialist | Carries out repairs and updates work orders and equipment status |
| **Limited Technician** | Maintenance Operator / Entry-Level Technician, Engineering Technician, External Contractor Technician | Only needs to work on the tasks assigned to them |
| **Requester** | Production Team Leader, Operations Staff, Health & Safety Officer | Reports equipment issues and follows the requests they submitted |
| **View Only** | Financial Analyst / Controller, Operations Manager | Reviews maintenance costs, reports and progress without changing anything |

## Custom roles

If the default roles don't match your organization, an administrator can create **custom roles** and choose, module by module, what users with that role can see, create, edit and delete.

See [New Role Setting](../initial-setup-and-configuration/setting/roles-setting.md#create-a-custom-role).

To find which chapters of this guide each role should read, see the [Training Matrix](../atlas-cmms-training-matrix.md).
