---
label: Request Portals
order: 60
---

# Request Portals

A **request portal** is a public web form that lets **anyone submit a request without an Atlas account**: visitors, tenants, production staff, subcontractors… Each portal has its own link and **QR code**. For example, you can stick the QR code on a machine so that anyone who notices a problem can report it from their phone.

Each request sent from a portal arrives in the **Requests** module, like any other request, where it can be approved or rejected.

**To open the portals:** click **Settings** in the side menu, open the **Features** tab, then click **Go to Request Portals** on the **Request Portals** line.

[!badge variant="warning" text="Administrators only"]

## The list of portals

The **Request Portals** page lists all the portals of your company, with their **Title**, **Asset**, **Location** and **Date created**. If you have none yet, the page shows *Looks like you don't have any Request Portals yet*.

![The Request Portals page](../../../static/img/image188.png)

In the **Actions** column, each portal has two buttons:

- **Share**: get the portal's link and QR code (see [Share a portal](#share-a-portal)).
- **Delete**: delete the portal. Atlas asks you to confirm.

To **edit** a portal, click its line in the list.

## Create a portal

1. Click **Create Request Portal**. The **Create Request Portal** window opens on the **Edit** tab.
2. In **Title**, type the name of the portal, for example *Building A – Maintenance requests*.
3. In **Welcome Message**, type the text that visitors will read at the top of the form, for example *Report any problem in Building A. Our team will handle it as soon as possible.*
4. Under **Configure form fields**, choose which fields appear in the form (see the table below).
5. Click the **Preview** tab to see the form as visitors will see it.
6. Click **Create**. Atlas shows *Request Portal created successfully* and the new portal appears in the list.

![The Edit tab of the Create Request Portal window](../../../static/img/image189.png)

### Configure the form fields

Each field has two switches:

- the switch on the **left** shows the field in the form (blue) or hides it (grey);
- the **Required** switch on the right makes the field mandatory: visitors cannot submit the request without filling it.

| Field | What the visitor enters | Notes |
|---|---|---|
| **Request title** | A short title for the problem | Always shown and always required. |
| **Location** | Where the problem is | When the field is shown, choose **Allow selection from all locations** or **Restrict to a specific location**. |
| **Asset** | Which equipment is concerned | When the field is shown, choose **Allow selection from all assets** or **Restrict to a specific asset**. |
| **Description** | A description of the problem | |
| **Contact** | How to contact the visitor (name, email or phone) | Useful because visitors have no Atlas account. |
| **Image** | One photo of the problem | |
| **Files** | One or more files | |

!!!warning Portals are public
A portal doesn't require any sign-in. If you allow selection from **all assets** or **all locations**, their names are visible to **anyone who has the link**. To limit what is shown, restrict the portal to a specific asset or location.
!!!

Atlas also displays this warning in the form when you choose **Allow selection from all assets**:

![Location restricted to one location, Asset open to all assets, with the public portal warning](../../../static/img/image191.png)

!!!tip One portal per machine
To let people report a problem on a specific machine, create a portal **restricted to that asset**, then stick its QR code on the machine. Requests then arrive already linked to the right asset.
!!!

### Preview the form

The **Preview** tab shows the form exactly as visitors will see it, with a **Submit request** button. Required fields are marked *(Required) \**.

![The Preview tab of the Create Request Portal window](../../../static/img/image190.png)

## Share a portal

In the list of portals, click the **Share** button of a portal (in the **Actions** column).

![A new portal in the list, with the success message and the Share button](../../../static/img/image192.png)

The **Share Portal** window offers two options:

| Option | What it does |
|---|---|
| **Get Portal Link** | Shows the portal's web address. Click **Copy** to copy it, then send it by email, put it on your intranet, etc. Only people with this link can access the portal. |
| **Print QR Code** | Shows the portal's QR code. **Download** or **Print** it, then stick it on the installation, so users can scan it with their phone and open the portal. |

![The Share Portal window](../../../static/img/image193.png)

## What happens when a visitor submits a request

1. The visitor opens the link or scans the QR code, fills in the form and clicks **Submit request**.
2. Atlas checks that the visitor is not a robot (reCAPTCHA), then shows *Your request has been submitted successfully*.
3. The request appears in the **Requests** module of your company, like any other request.
4. Your team approves or rejects it. An approved request becomes a work order.

See [Requests](../../../workflows-management/work-requests/introduction.md).
