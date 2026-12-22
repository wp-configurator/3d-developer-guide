# Camera Views - User Guide

**Audience:** shop owners setting up how customers first see the 3D model.
**Not for:** developers (see [camera-views-developer-guide.md](camera-views-developer-guide.md)).
**Applies to:** plugin v1.5.1
**Last updated:** 2026-12-21

Camera Views control where the camera looks from, without changing the model itself. To move parts of the model, such as opening a lid, see [model-animation.md](model-animation.md).

- **Auto-rotate** is in every version, under **Camera Settings**.
- **Saved views**, which the camera moves to when a customer opens a group, come with the **Camera Views** module. Turn it on under **3D Configurator → Modules**.

> **Pro only.** The Camera Views module is not in the Lite version.

---

## Auto-rotate

Auto-rotate turns the model slowly when the page opens, so customers see it from every side without touching it. It stops for good the first time a customer turns or zooms the model.

1. In the configurator editor, open **Camera Settings**.
2. Switch on **Auto-rotate**.
3. Set the **Rotation Speed**, from 0.5 (very slow) to 10 (fast). At 2, the model makes one full turn in 30 seconds.
4. Save the configurator.

Good to know:

- The model doesn't turn in the editor, only on the product page.
- Customers who have asked their device to reduce motion don't see it turn.
- On phones and tablets the model turns even before the customer taps the 360° button, and the page still scrolls normally.
- The thumbnail saved with an order or quote always shows the default view, whatever angle the model had turned to.

---

## Saving views

A view is a camera position you save, such as *Front*, *Top* or *Close-up: Handle*.

1. Turn on **Camera Views** under **3D Configurator → Modules**.
2. Open a configurator and click the **Camera Views** (eye) icon in the editor toolbar. A window opens that you can drag aside.
3. Turn and zoom the model in the editor until it looks the way you want.
4. Click **Save current view**. The view is added to the list as *View 1*; type a name for it.
5. Set the **Duration**, from 0.2 to 5 seconds: how long the camera takes to get there.
6. Click **Save**, or save the configurator as usual.

For each view in the list:

| Button | What it does |
|---|---|
| **Go to** | Moves the editor camera to the view, so you can check it. |
| **Update** | Replaces the view with where the editor camera is now. |
| **Delete** | Removes the view. Groups that used it stop moving the camera when you save. |

---

## Moving to a view when a group opens

1. Select a **group** or **sub group**.
2. Open its **Camera View** settings and choose the view under **Move to**.
3. Save the configurator.

**Edit views** under the setting opens the Camera Views window.

What customers see:

- Opening the group moves the camera smoothly to its view, taking the view's **Duration**.
- Closing it moves the camera back to the view of another group that is still open, or to where the page started.
- Turning or zooming the model stops the move where it is.
- Auto-rotate stops once the camera has moved to a view.
- Customers who have asked their device to reduce motion jump to the view instead.
- Groups opened by conditional logic, or open when the page loads, don't move the camera; only a customer's own click does.

Good to know:

- A view keeps its angle if you replace the model or change its scale, because it is saved relative to the model's size.
- The editor uses the same **Field of View** (under **Camera Settings**) as the product page, so a view is as close in both. Change the Field of View and every view zooms with it.
- The editor window and the product page are usually different shapes, so a close-up can show a little more or less at the edges on the page. Leave some space around the detail you zoom in on.

---

## View buttons over the model

Customers can also switch views themselves, from a row of buttons at the bottom of the 3D view.

1. Open the **Camera Views** window.
2. Switch on **Show view buttons over the model**.
3. Save the configurator.

- There is a button for each view, in the order of the list, named as you named the view, and a **Reset view** button that goes back to where the page started.
- The button of the view the camera is at is highlighted, including when a group moved it there. Turning the model clears it.
- The buttons sit in the middle of the bottom edge, clear of the 360° button on phones and the AR View button. With many views they scroll sideways.
- Views work from the buttons even if no group uses them.
