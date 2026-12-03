# AR View - User Guide

**Audience:** shop owners turning on AR for a configurator.
**Applies to:** plugin v1.4.1
**Last updated:** 2026-12-03

AR View lets your customers see the product in their own room. A **View in your room** button appears over the 3D model. On a phone or tablet, the customer taps it, points the camera at the floor, and the product appears there at its real size, with every option they chose.

On a computer, the same button shows a QR code instead. The customer scans it with their phone and carries on from there.

> **Pro only.** AR View is not in the Lite version.

📷 GIF: a customer taps View in your room and places a chair on the floor.

---

## Before you start

- Your site address starts with **https://**. Android phones only offer AR on secure sites.
- Your model is the right size. AR shows the product at its real size, so a model made too big or too small looks wrong in the room. See [Real-world size](#real-world-size).

---

## Setting it up

1. Enable **AR View** on **wp3dconf → Modules** and save.

   📷 Modules page with AR View enabled.

2. Open the configurator in the editor, and open **Global Settings** in the left sidebar.
3. Open the **AR View** section and turn on **Enable AR View**.
4. If needed, fill in **Real-world size (cm)** (see below).
5. Save the configurator.

   📷 Global Settings with the AR View section open.

AR is off for every configurator until you turn it on there, so you can choose which products offer it.

### Real-world size

By default the plugin uses the size stored in the model file. When your 3D artist built the model at the right scale, leave **Real-world size (cm)** empty.

If the product looks far too big or too small in AR, enter the length of its **longest side, in centimetres**. For a sofa 2 metres wide, enter `200`. The whole product is scaled to match, so its proportions stay the same.

---

## What your customers see

The button shows once the 3D model has finished loading. What it does depends on the device.

| Device | What happens |
|---|---|
| Android phone or tablet, in Chrome | The camera opens inside the page and the customer places the product |
| iPhone or iPad | The product opens in Apple's AR viewer |
| Computer | A QR code opens the product on a phone |
| Phone or tablet without AR | No button |

📷 The View in your room button over the 3D model.

### On Android

1. A message asks the customer to move the phone slowly to find the floor.
2. A white ring appears on the floor or a table, where the product will go.
3. They tap, and the product appears there at its real size, facing them. Tapping somewhere else moves it.
4. **Exit AR** at the top, or the phone's back gesture, takes them back to the page as it was.

The product shows every option the customer chose, and the pose of a [Model Animation](model-animation.md), such as an open lid.

📷 Android: the ring on the floor, then the placed product.

### On iPhone and iPad

The product opens in Apple's AR viewer with the customer's choices: colours, materials, uploaded images and text, and swapped or hidden parts. They point the camera at the floor, the product appears at its real size, and they can walk around it.

📷 iPhone: the product in Apple's AR viewer.

### On a computer

A QR code appears above the button. The customer scans it with their phone camera, and the product opens on the phone **with the options they chose on the computer**. From there they tap **View in your room**. The code closes with its **×** button, the Esc key, or the button again.

📷 Desktop: the QR code above the button.

---

## Limitations

- **On iPhone and iPad, animations do not show.** The product appears in its resting pose, even if a Model Animation had opened it.
- **On iPhone and iPad, a few special materials do not show.** A part using one is left out. Models made in the usual way are not affected; if a part goes missing, ask your 3D artist.
- **On iPhone and iPad, images on the product are shown at lower detail**, to keep AR quick on phones.
- **The QR code may open the default options** when the page is cached and the options cannot be added to the link. The customer can still choose them again on the phone.

---

## Check before publishing

- [ ] AR View is enabled on **wp3dconf → Modules**
- [ ] **Enable AR View** is turned on for this configurator, and it is saved
- [ ] The site address starts with https://
- [ ] Tested on an Android phone and an iPhone if you can: the product is the right size and looks as configured
- [ ] Tested the QR code from a computer

---

## Troubleshooting

| Problem | What to check |
|---|---|
| The button does not show | AR View is enabled on the Modules page **and** in the configurator's Global Settings, and you saved. The site starts with https://. The model has finished loading. |
| No button on one phone | That phone does not support AR. On Android, use Chrome, and check that **Google Play Services for AR** is installed from the Play Store. |
| "AR could not be started on this device." on Android | The customer refused camera access, or **Google Play Services for AR** is missing or out of date. Updating it from the Play Store usually fixes it. |
| "AR could not be started on this device." on iPhone | Usually the model's images are served from another address, such as a CDN, that does not allow your site to copy them. The 3D view still works. Ask your host or CDN to allow image sharing with your site (they will know it as CORS). |
| "The QR code could not be created." | Reload the page. If it keeps happening, contact support. |
| The white ring never appears | The camera needs some light and a floor with a little pattern or texture. A plain white floor or a dark room makes it hard. |
| The product is the wrong size | Set **Real-world size (cm)** (see [Real-world size](#real-world-size)). |
| A part is missing on iPhone | It uses a special material that Apple's viewer does not show. Ask your 3D artist to use a standard material. |

When you contact support, tell us the phone model and browser.
