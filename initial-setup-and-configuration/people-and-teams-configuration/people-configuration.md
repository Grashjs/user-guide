---
label: People Configuration
order: 1
---

# People

The **People** page lists all the users of your company. From there, an administrator invites new users, changes their role, hourly rate and working hours, and disables the users who no longer work with the company.

**To open it:** in the side menu, click **People & Teams**, then **People**.

![People & Teams in the side menu](../../static/img/image42.png)

## The list of users

![The People page](../../static/img/image43.png)

| Column | What it shows |
|---|---|
| **Name** | First and last name |
| **Email address** | The address used to sign in |
| **Phone** | Phone number |
| **Job Title** | The user's job, for example *Technician* or *Engineer* |
| **Role** | The role, which defines what the user can see and do. See [User Roles And Benefits](../../getting-started/user-roles-and-benefits.md). |
| **Hourly Rate** | The cost of one hour of work. It is used to calculate labor costs in work orders. |
| **Scheduled** | **Yes** if working hours have been set for the user, otherwise **No** |
| **Last Login** | The date and time of the last sign-in |
| **Actions** | **Edit** (pencil) and **Working hours** (clock) |

Use the **Search** field to find a user by name. The **Enabled Only** switch hides the disabled users; turn it off to see them too.

Click a user's line to open the **User Details** panel, with two tabs: **Overview** (the user's information) and **Activity**.

![The User Details panel](../../static/img/image227.png)

## Invite users

1. Click **+ People**. The **Invite Users** window opens.
2. Under **Select user role**, choose the role of the new users. A short description under each role explains what it can do.
3. In **Enter email address**, type the email address of a user, then press **Tab** or **Enter**. Repeat for each user: you can invite up to **20 users** at a time, all with the same role.
4. Click **Invite**.

![The Invite Users window: choosing the role](../../static/img/image44.png)

![The Invite Users window: entering the email addresses](../../static/img/image45.png)

Duplicate addresses and addresses already registered in Atlas are removed automatically.

Each user receives an email titled **Invitation to use Atlas CMMS**, with a **Join Company** button. They click it, create their account, then sign in. See [Company already using Atlas CMMS](../../getting-started/subscription-process/company-already-using-atlas-cmms.md).

![The invitation email](../../static/img/image46.png)

### Pending invitations

When invitations sent during the last week have not been accepted yet, a banner at the top of the list shows them. Click **Resend invitations** to send the emails again.

!!!info Installations without email
On some self-hosted installations, Atlas doesn't send emails. In that case, the **Invite Users** window lets the administrator **create the account directly**, with a password, and give the sign-in details to the user.
!!!

## Edit a user

Click the **pencil** icon on the user's line. In the **Edit user** window, you can change the user's details, **Role** and **Hourly Rate**, then click **Save**.

!!!tip Hourly rate and labor costs
When a user logs time on a work order, Atlas multiplies the time by their **Hourly Rate** to calculate the labor cost. Set an hourly rate for every technician if you want reliable costs. See [Work Orders settings](../setting/features/work-orders.md#preferences).
!!!

## Set working hours

Click the **clock** icon on the user's line. In the **Customize Shift** window, choose the days the user works and how many hours per day:

- **Default Schedule**: the same hours every week;
- **Custom Capacity by Week**: different hours for specific weeks.

The total weekly capacity is shown at the bottom. Click **Save**: the **Scheduled** column then shows **Yes**.

Working hours are used by the **Workload** view of work orders, to compare each technician's planned work with their available time.

## Disable a user

When a user leaves the company, **disable** them instead of deleting them: they can no longer sign in, but their history (work orders, comments, time logged) is kept. Atlas asks you to confirm and shows *User disabled successfully*.

Disabled users are hidden by the **Enabled Only** switch. You can **enable** them again at any time.
