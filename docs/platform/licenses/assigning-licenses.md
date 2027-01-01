# Assigning a license

A license you bought stays **available** in your account until you assign it to a device. Assigning binds the license to that one device.

> **Warning:** Assignment cannot be undone. A license bound to a device cannot be moved to another one.

## Before you start

You need at least one **available** license of the right kind. See **[Buying licenses](buying-licenses)**.

---

## Linux runtime license, from the OpenPLC Editor

This is the easiest way, because the editor identifies the device for you.

1. In the OpenPLC Editor, connect to the runtime you want to license. When the runtime has no commercial license, the editor opens a **No commercial license** dialog.
2. Click **Buy licences** in that dialog. If you dismissed it, click the **GPLv3** license status shown for the connected runtime and then **Buy licences**. The editor opens a page on Autonomy Edge in your browser, with the device already filled in. Sign in if you are asked to.
3. The page tells you how many unused licenses you already own. Click **Use one of my licenses**.

   ![Purchase page showing that you already own an unused license, with the Use one of my licenses button](images/use-owned-license.png)

4. The page confirms with **License assigned**.

Back in the OpenPLC Editor, the license status reads **Waiting for purchase…**. The editor keeps checking for up to ten minutes and installs the license on the runtime by itself; the status then reads **Commercial license**. If that time runs out, the editor installs the license the next time it connects to that runtime. Nothing has to be downloaded or copied by hand.

> **Tip:** If you have no available license, the same page lets you buy one for that device with **Buy license**.

---

## Linux runtime license, from the Licenses screen

Use this for a device that is already connected to Autonomy Edge, when you know its hardware ID.

1. Click **Licenses** in the side menu.
2. On the **OpenPLC Runtime · Linux** card, click **Assign to device**.
3. Paste the device's **Hardware ID**. It starts with `hw2:`.

   ![Assign dialog with the Hardware ID field filled in](images/assign-runtime-license-dialog.png)

4. Click **Assign license**.

If Autonomy Edge has not seen that device yet, it asks you to open the license link from the editor while connected to the runtime. Follow the editor steps above.

---

## Bare-metal runtime license or VPP license

1. Click **Licenses** in the side menu.
2. Click **Assign to device** on the **OpenPLC Runtime · Bare metal** card, or **Assign** on the row of the vendor package.
3. Paste the **Device ID** shown in the license popover of the OpenPLC Editor. It is 32 hexadecimal characters.

   ![Assign dialog with the Device ID field](images/assign-device-dialog.png)

4. Click **Assign license**.

The OpenPLC Editor picks the license up on the next upload to that device.

---

## Result

The license moves from **available** to **assigned** on its card, and the device appears in the **Assigned licenses** table with the date.

## Where to next

- **See what you own** → **[Licenses](overview)**.
- **Buy more** → **[Buying licenses](buying-licenses)**.
