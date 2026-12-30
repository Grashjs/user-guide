---
label: Offline Mode
order: 9
---

# Working offline with the mobile app

**Path:** mobile app › **Home** › gear icon (**Settings**) › **Use offline mode**

**Offline mode** lets you carry out work orders on your phone **without an Internet connection**, for example in a basement, a plant room or on a remote site. You download the work orders before you leave, you work on them as usual, and the app sends your changes to Atlas when the connection comes back.

Three terms are used on this page:

| Term | Meaning |
|---|---|
| **Offline copy** | A work order downloaded to your phone, with its tasks, comments, files and asset. Without a copy, a work order cannot be opened offline. |
| **Prepare** | Download the offline copy of a work order. This requires a connection. |
| **Synchronize** | Send the changes saved on your phone to Atlas, and refresh your offline copies. This requires a connection. |

In short:

1. **Once:** turn on **Use offline mode**.
2. **Before you leave, with a connection:** prepare your work orders.
3. **On site, without a connection:** do the work. Everything is saved on your phone.
4. **Back online:** open the app and check that everything was sent.

## Before you start

| You need | Details |
|---|---|
| The mobile app | Offline mode does not exist in the web version of Atlas. To install the app and discover its **Home** screen, see [Home Screen](home-screen.md). |
| A **Professional** or **Business** plan | The **Business** free trial also gives access, until the trial ends. If you host Atlas on your own server, you need a Professional or Business license. |
| A screen lock on your phone | A code, a fingerprint or face recognition. It protects the work orders saved on the phone. |
| An Internet connection | Only to turn the mode on, to prepare work orders and to synchronize. |

## Turn on offline mode

Offline mode is **off** by default. Each user turns it on, on each phone they use.

1. Check that your phone is connected to the Internet.
2. In the mobile app, open **Home** and tap the **gear icon** at the top right.

   ![The Home screen of the mobile app, with the gear icon and the Only assigned to me switch](img/image312.png){width="300"}

3. Turn on **Use offline mode**. The message *Offline work order creation data is ready.* confirms that the app has downloaded what it needs to [create work orders offline](#create-a-work-order-offline).

![The Use offline mode setting in the mobile app](img/image301.png){width="300"}

As soon as your phone holds an offline copy, the app shows **Unlock offline work** and asks for your fingerprint, face or phone code. It asks again each time the app restarts. If you cancel or if it fails, your offline work stays saved: tap **Retry** to try again.

![The phone asks for Face ID to unlock offline work](img/image306.png){width="300"}

## Prepare work orders

Do this **while you still have a connection**.

To see which work orders are yours, turn on **Only assigned to me** at the top of **Home**. The numbers next to each status (**Open**, **On Hold**, **In Progress**…), and the lists that open when you tap them, then contain only the work orders assigned to you.

1. Open **Work Orders** and tap **Manage offline copies**.

   ![The Manage offline copies button in the Work Orders list](img/image314.png){width="300"}

2. Find your work orders with the search bar or the filters: **All**, **Status** (**Completed**, **Not completed**) and **Offline** (**Available offline**, **No local copy**).
3. Tap each work order you need, or tap **Select all**.
4. Tap **Prepare on this device**. The number of selected work orders is shown in brackets.
5. Keep the app open until each work order shows **Prepared**.

![The Manage offline copies window, with one work order selected](img/image302.png){width="300"}

When the download is finished, the work order shows **Prepared** in the list, and the number next to **Available offline** goes up:

![The Work Orders list: a work order with the Prepared label, and the Available offline counter](img/image305.png){width="300"}

The app also prepares some work orders **by itself**, when you are connected and the work order is not complete:

- a work order **assigned to you**, when you open it;
- a work order for which you receive a **notification** on your phone.

!!!warning Check before you leave
Do not rely only on automatic preparation. In **Work Orders**, tap **Available offline** and check that every work order you need is in the list. If a work order shows **Files not downloaded**, some of its photos or documents are missing: open it while connected and wait for the download to finish.
!!!

![The Work Orders list with the Available offline filter on](img/image315.png){width="300"}

### Limits

| Limit | Value |
|---|---|
| Offline copies on one phone | 25 work orders |
| Size of one file | 35 MB |
| All the offline files on one phone | 1 GB, and at least 100 MB must remain free on the phone |
| Tasks, comments and history of one work order | 500 of each |

The counter at the top of **Manage offline copies** shows how many places you use, for example *12 of 25 offline copies*. When the 25 places are taken, the app removes the oldest **completed** copies to make room. If there are none to remove, it shows *Offline preparation limit reached*: remove a copy yourself (see [Remove an offline copy](#remove-an-offline-copy)).

## Work without a connection

When the connection is lost, **Offline** appears at the top of the screen, and **Home** shows only what you can use:

- **My available work orders**: your offline copies;
- **Work to sync**: the changes not sent yet;
- **Scan a prepared asset**: finds an asset by its barcode, QR code or NFC tag.

![The Home screen without a connection, with the Offline indicator and the three available buttons](img/image303.png){width="300"}

### What you can do offline

Your usual permissions still apply.

| Action | Offline | Details |
|---|---|---|
| Read a prepared work order | Yes | Details, tasks, comments, history and downloaded files. |
| Fill in tasks | Yes | All [task types](../workflows-management/work-order/managing-manual-work-orders/editing-work-orders/fill-out-checklists.md), with notes and photos. |
| Add a comment | Yes | With photos or files. |
| Record your time | Yes | Start and stop the timer, or add time by hand. |
| Change the status | Yes | Stop the timer before you choose a status other than **In Progress**. |
| Complete a work order | Yes | See [Complete a work order offline](#complete-a-work-order-offline). |
| Create a work order | Yes | See [Create a work order offline](#create-a-work-order-offline). |
| Scan an asset | Yes | Only assets linked to a prepared work order, if your plan includes scanning. |
| Edit the other fields of an existing work order | No | For example the title, the due date or the people assigned. |
| Correct or delete time already recorded | No | |
| Add parts or additional costs | No | |
| Archive or delete a work order, or generate its report | No | |
| Create a request, an asset, a part or a location | No | |

When an action is not possible offline, the app shows *Connection required for this action*.

After each change, the app shows *Saved on this device — waiting to send*. Your work stays on the phone even if you close the app.

To see what is waiting in a work order, open it and scroll to the bottom: the **Local work** block lists your changes with the label **Waiting to send**.

![The Local work block of a work order, with a comment waiting to send](img/image307.png){width="300"}

### Complete a work order offline

1. Open the work order. If the timer is running, tap **Stop and save**.
2. Tap the status and choose **Complete**.
3. Enter the feedback and the signature, if your company requires them. After signing, press **Save Signature**.
4. Tap **Submit closure request**. The button stays grey until the required fields are filled in.
5. Choose what happens to the offline copy after synchronization: **Keep on this device** or **Confirm removal**.

If something required is missing, for example a task without an answer, the app lists it and you cannot submit.

![Completing a work order offline, with the Submit closure request button](img/image308.png){width="300"}

!!!info The work order is not complete yet
Until the phone synchronizes, your team still sees the previous status in Atlas. The work order becomes **Complete** when Atlas accepts your request.
!!!

### Create a work order offline

The phone must first have downloaded the list of assets and locations. This happens automatically when you are connected: **Manage offline copies** then shows *Offline work order creation data is ready.*

1. Tap the **+** button in the bottom bar, then **Work Order**. Without a connection, it is the only item in the menu.

   ![The Create menu without a connection](img/image317.png){width="300"}

2. Fill in the form. Offline, you can enter the title, description, priority, dates, estimated duration, asset, location, required signature, tasks and [custom fields](../initial-setup-and-configuration/setting/features/work-orders.md#custom-fields).
3. Tap **Save**.

![The work order form without a connection](img/image309.png){width="300"}

The app shows *Saved on this device — waiting to send*, and the new work order is added to **My available work orders**:

![The message shown after saving a work order without a connection](img/image318.png){width="300"}

It is sent at the next synchronization. Things to know:

- **Assets and locations:** only the 250 most recent assets and the 250 most recent locations that you can see are available offline.
- **Meter Reading tasks** cannot be added to a work order created offline.
- **People, team, category, image and files** cannot be filled in offline. If your company makes one of them required, the button becomes **Save to complete online**: the work order stays a draft on your phone. When you are connected, open **Work Orders** › **Work to sync**, tap the draft, fill in the missing fields and save it.

## Synchronize your changes

Synchronization is **automatic** when the connection comes back, but only **while the app is open** on the screen. It also starts each time you open the app.

To start it or check it yourself:

1. With a connection, open the prepared work order you worked on and scroll to the bottom.
2. Tap **Synchronize**.
3. Wait for *Synchronization complete*, then check that the block shows *No changes to synchronize on this device*.

![The Synchronize button and the message No changes to synchronize on this device](img/image310.png){width="300"}

To see the changes waiting for **all** your work orders, open **Work to sync**. It is on **Home** while you are offline, and in **Work Orders** when you are connected and a work order created offline has not been sent yet.

![The Work to sync page, with a new work order and a comment waiting to send](img/image304.png){width="300"}

| Message | Meaning | What to do |
|---|---|---|
| **Prepared** | The copy is ready and nothing is waiting. | Nothing. |
| **Waiting to send** | The change is saved on the phone only. | Connect and keep the app open. |
| **Draft saved on this device** | You started something without submitting it, for example the completion of a work order. A draft is **not sent**. | Open the work order, finish and submit. |
| **Needs review** | An earlier change is blocked, so this one cannot be sent. | Open the work order and solve the earlier problem first. |
| **Conflict** | Someone changed the same information in Atlas while you were offline. | See [Resolve a conflict](#resolve-a-conflict). |
| **Submission refused** | Atlas did not accept the change, for example because your permissions changed. | Open the work order and read the reason. |

### Resolve a conflict

A **conflict** happens when a colleague changed the same information while you were offline. The app does not overwrite their work or yours: it asks you to choose. You need a connection.

1. Open the work order marked **Conflict** and scroll to the **Local work** block at the bottom.
2. Follow the button shown for the change:

| Change | Button | Your choice |
|---|---|---|
| Answer or note of a task, edited comment | **Compare** | **Use the server value** keeps your colleague's version. **Save response** sends yours. |
| Status | **Review request** | Compares the current status with yours. If you confirm, your request becomes a draft that you submit again. |
| Time | **Review period** | **Keep my input on this version** keeps your period. |
| Photos and files | **Review selection** | **Keep my selection** restores your files as a draft that you save again. |

**Discard this local work** permanently deletes your version from the phone.

## Remove an offline copy

Removing a copy frees one of the 25 places. The work order itself **stays in Atlas**.

1. In **Work Orders**, tap **Manage offline copies**.
2. Under the work order, tap **Remove preparation**, then confirm.

!!!warning Unsent changes
**Remove preparation** also exists at the bottom of an open work order. That button removes the copy **with its unsent changes**, which are lost. Synchronize first.
!!!

## Turn off offline mode

In **Settings**, turn off **Use offline mode**. The app refuses while the phone still holds drafts, a running timer or unsent changes: synchronize first, then try again.

## Security and access

- **Protection:** offline copies open only after you unlock them with your fingerprint, face or phone code.
- **30 days without a connection:** offline access lasts up to 30 days after the last check with Atlas. After that, your work is kept but hidden until you reconnect. During a trial, access ends with the trial.
- **Signing out:** unsent work stays on the phone. It is sent only when you sign in again with the **same account**, never from another one.

!!!danger Do not uninstall the app before synchronizing
Unsent changes exist only on your phone. If you uninstall the app, or lose the phone, they cannot be recovered.
!!!

## Common problems

| Problem | Solution |
|---|---|
| *The server has not enabled offline access for this account* | Your plan does not include offline mode, or your trial has ended. Ask your administrator. |
| *Set a screen lock in your phone settings, then retry* | Add a code, fingerprint or face recognition in the settings of your phone. |
| *This intervention has not been prepared on this device* | The work order has no offline copy. Prepare it when you are connected. |
| *Offline access has expired* | Connect to the Internet and open the app. If needed, tap **Check access with server**. Your work is kept. |
| *This asset is not available offline* | The scanned asset is not linked to a prepared work order. Prepare one of its work orders. |
| *There is not enough storage space* | Remove offline copies you no longer need, or free space on the phone. |
| *Server unavailable* | The phone has a network, but Atlas does not answer. Keep working and tap **Retry** later. |

If the problem continues, see [Error handling](../tips-annexes/annex-3-error-handling.md).
