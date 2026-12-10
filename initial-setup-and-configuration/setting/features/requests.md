---
label: Requests
order: 90
---

# Requests settings

The **Requests settings** let an administrator decide what happens when a request is approved, keep requesters informed, and choose which fields appear in the request form.

**To open them:** click **Settings** in the side menu, open the **Features** tab, then click **Set Preferences** on the **Requests** line.

[!badge variant="warning" text="Administrators only"]

The page has two parts: **Preferences** (switches) and **Customize the form** (link to Configure fields).

![The Requests settings page](../../../static/img/image181.png)

## Preferences

Each preference is a switch: blue means **on**. Changes are saved immediately.

| Preference | When it is on | Default |
|---|---|:---:|
| **Auto-assign requests** | When a request is approved, the new work order is automatically assigned to the person who approved the request. | Off |
| **Enable work order updates for Requesters** | Requesters get updates for the work orders created from their requests. | On |

!!!tip Keep requesters informed
Leave **Enable work order updates for Requesters** on: requesters then know that their request is being handled, and they don't need to ask the maintenance team.
!!!

## Configure fields

**Configure fields** lets you decide, for each field of the **request form**, whether it is **Optional**, **Hidden** or **Required**.

**To open it:** in the Requests settings, under **Customize the form**, click **Configure fields**. Then, for each field, open the drop-down list on the right and choose an option.

![The Configure fields page for requests](../../../static/img/image22.png)

| Option | Effect on the field |
|---|---|
| **Optional** | The field is shown. Requesters can leave it empty. |
| **Required** | The field is shown. Requesters must fill it, otherwise they cannot submit the request. |
| **Hidden** | The field is not shown at all. |

The request form has six configurable fields:

| Field | What the requester enters |
|---|---|
| **Asset** | The equipment concerned by the request |
| **Location** | The place where the problem is |
| **Primary Worker** | The person the requester would like to handle the work |
| **Due Date** | The date by which the work should be done |
| **Category** | The type of request, for example *Electrical* or *Safety* |
| **Team** | The team that should handle the request |

!!!tip Keep the form short
Requesters are often not maintenance specialists. Make **Location** or **Asset** required so the team knows where to go, and hide the fields your requesters can't fill in, such as **Primary Worker**.
!!!

!!!info No custom fields for requests
Unlike work orders, requests have no **Custom Fields**: only the six fields above can be configured.
!!!
