---
label: Integrations
order: 5
---

# Integrations

The **Integrations** tab lets you connect Atlas to the other software of your company: an ERP, a business intelligence tool, a messaging tool, an in-house application… It has three sub-tabs: **Connectors**, **API Keys** and **Webhooks**.

**To open it:** click **Settings** in the side menu, then the **Integrations** tab.

[!badge variant="warning" text="Administrators only"]

!!!info Plan required
Access to the API, connectors and webhooks depends on your subscription plan. If your plan doesn't include it, Atlas shows *Upgrade to get access to the API, connectors, and webhooks*.
!!!

## Connectors

**Connectors** will offer ready-made connections to other software. This sub-tab currently shows *Coming soon…*.

![The Connectors sub-tab](../../static/img/image219.png)

## API Keys

An **API** (*Application Programming Interface*) lets another software read and write data in Atlas automatically, without going through the screens: for example, create work orders from your ERP, or copy your assets into a reporting tool.

To use the API, that software needs an **API key**: a secret code that identifies your company. Each key can be created, renewed or deleted at any time.

The **API Keys** sub-tab lists your keys. The **Open API docs** link opens the technical documentation of the API, for developers.

![The API Keys sub-tab](../../static/img/image220.png)

### Create an API key

1. Click **Create API Key**.
2. In **API Key Label**, type a name that says what the key is used for, for example *ERP connection*.
3. In **Expiration (optional)**, choose a date and time after which the key will stop working. Leave it empty for a key without expiry date.
4. Click **Create**.

![The Create API Key window](../../static/img/image221.png)

Atlas shows *API Key created successfully* and displays the key in the **API Key Code** window. Click the copy icon, paste the key in the other software, then click **Close**.

![The API Key Code window](../../static/img/image222.png)

!!!danger The key is shown only once
Copy the key **before** closing the window: Atlas never shows it again. If you lose it, rotate it to get a new one (see below).

Treat the key like a password: anyone who has it can access your company's data through the API. Never share it by email or in a document.
!!!

### The list of API keys

![An API key in the list](../../static/img/image223.png)

| Column | What it shows |
|---|---|
| **API Key Label** | The name you gave to the key |
| **Expiration** | The date and time when the key stops working, if you set one |
| **Status** | **Active**: the key works. **Expired**: its expiration date has passed. **Revoked**: it was replaced by a rotation. |
| **Last used** | The last time a software used the key, or **Never** |
| **Actions** | **Rotate** (circular arrows) and **Delete** (red bin) |

| Action | What it does |
|---|---|
| **Rotate** | Revokes the current key and generates a new one. The old key **stops working immediately**: update the other software with the new key right away. Use it if a key may have been seen by someone else, or if you lost it. |
| **Delete** | Deletes the key. The software that used it can no longer access Atlas. Atlas asks you to confirm. |

!!!tip One key per software
Create one key per connected software, with a clear label. If you stop using a software, delete its key without affecting the others.
!!!

## Webhooks

A **webhook** works the other way round from the API: instead of another software asking Atlas for data, **Atlas warns the other software** as soon as something happens. For example, when a work order changes status, Atlas immediately sends a message to an address (a URL) of your choice.

The **Webhooks** sub-tab lists your webhook endpoints, with their **ID**, **URL**, **User** (who created it), **Type** (the event), **Last triggered** and **Secret**.

![The Webhooks sub-tab](../../static/img/image224.png)

### Create a webhook endpoint

1. Click **Create Webhook Endpoint**.
2. In **URL**, type the address of the other software that will receive the messages. Your IT team or the software provider gives you this address.
3. In **Event**, choose the event that triggers the message (see the list below).
4. Depending on the event, set the extra options that appear (see below).
5. Click **Create**.

![The Create Webhook Endpoint window](../../static/img/image225.png)

### The events

![The list of events](../../static/img/image226.png)

| Module | Events |
|---|---|
| **Work orders** | New Work Order · Work Order Change · Work Order Status Change · Work Order Overdue · Work Order Delete · New Comment on Work Order · New Category on Work Order |
| **Requests** | New Request · Work Request Status Change |
| **Assets** | New Asset · Asset Status Change |
| **Meters** | Meter Trigger Status Change |
| **Locations** | New Location |
| **Parts** | New Part · Part Change · Part Quantity Changed · Part Delete |
| **Purchase requests** | New Purchase Order · Purchase Order Change · Purchase Order Status Change |
| **Vendors** | New Vendor |

### Extra options for some events

Some events let you limit the messages to what interests you:

| Event | Extra option |
|---|---|
| Asset Status Change | **Asset Statuses**: only send a message for the chosen statuses |
| Work Order Status Change | **Work Order Statuses**: only for the chosen statuses |
| Work Request Status Change | **Only approved requests** |
| New Category on Work Order | **Work Order Categories**: only for the chosen categories |
| Work Order Change | **Work Order Fields**: only when the chosen fields change |
| Part Change | **Part Fields**: only when the chosen fields change |
| New … events, Part Delete, Work Order Delete | **Serialize payload**: if checked, the message contains the complete data of the item |

### The secret

Each webhook endpoint has a **Secret**. The receiving software uses it to check that the messages really come from Atlas. Give it to your IT team with the URL. From the list, you can **show** the secret, **copy** it, or **rotate** it to generate a new one.
