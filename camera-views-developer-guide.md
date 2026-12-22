# Camera Views - Developer Guide

**Audience:** developers integrating or extending Camera Views and Auto-rotate: themes and add-on plugins.
**Not for:** shop owners (see [camera-views.md](camera-views.md)).
**Applies to:** plugin v1.5.1
**Last updated:** 2026-12-21

Camera Views moves the **camera**, never the model. A configurator keeps named views (a camera position and the point it looks at); the camera moves to one when a visitor opens a group, or from optional buttons over the canvas. To move parts of the model, see [model-animation-developer-guide.md](model-animation-developer-guide.md).

Two pieces ship separately:

- **Auto-rotate** is core, in every edition: two keys in the existing Camera Settings.
- **Camera Views** is a module (`camera-views`) built on the `Module_Base` contract in [extend-modules.md](extend-modules.md).

> **Pro only.** The Camera Views module is listed in `build-scripts/build-lite.php`'s strip list and required from `pro/class-wp3dconf.php`, so it is not in the Lite package. Auto-rotate is in both.

---

## Overview

| Piece | Where |
|-------|-------|
| Auto-rotate setting | `_wp3dconf_camera_presets` defaults in `Data_Repository::get_camera_presets()`; editor control `src/components/Controls/TheCamera.vue` |
| Auto-rotate runtime | `ModelViewer::createControls()` in `common/_dev/frontend/core/viewer.js` |
| Module bootstrap, sanitization, payloads, picker markup | `modules/camera-views/class-camera-views.php` |
| Editor window and group control (Vue) | `common/_dev/modules/camera-views/` → built to `modules/camera-views/assets/editor/` |
| Editor camera access | `use3DStore().orbitControls` and `.cameraDistance`, set by `src/components/ModelCanvas.vue` |
| Frontend runtime | `modules/camera-views/assets/frontend/js/`: hand-written ES modules, not bundled |
| Picker styling | `modules/camera-views/assets/frontend/camera-views.css` |

---

## Units: the framing distance

Both canvases scale the model so its largest side is a set size (the scene's **Scale Multiplier** on the page, always 6 in the editor), centre it on the origin, and frame it from a distance of `1.25 ×` that size. That distance is `viewer.cameraDistance` on the page and `use3DStore().cameraDistance` in the editor.

A view's `position` and `target` are stored **divided by that distance**. So:

- `[1, 0.7, 1]` with target `[0, 0, 0]` is where the page opens (`DEFAULT_VIEW` in `camera.js`).
- A view still fits after the model is replaced or the Scale Multiplier changes, and the editor's fixed size doesn't matter.
- Both canvases use the saved **Field of View** (`_wp3dconf_camera_presets.fov`, default 50), so a view zooms the same in both. Only the canvas aspect ratio differs.

---

## Behaviour rules

### Groups

| Event | What happens |
|---|---|
| Visitor opens a group that has a view | The camera moves to it. |
| Visitor closes a group that has a view | The camera moves to the view of the most recently opened group that is still open and has one; else to `DEFAULT_VIEW`, taking the closed view's duration. |
| A group without a view opens or closes | Nothing. |
| A group is opened by conditional logic, on page load, or by another module | Nothing: only `wp3dconf/frontend/user/group_toggled`, which fires for a visitor's own click on a group header, moves the camera. |

### Moves

- Ease-in-out over the view's `duration`, on the viewer's frame loop (`viewer.addFrameCallback()`).
- A new move replaces the one running, starting from wherever the camera is.
- The visitor turning or zooming the model (OrbitControls' `start` event) stops the move where it is.
- A move turns Auto-rotate off for the rest of the page view.
- `prefers-reduced-motion: reduce` jumps straight to the view.
- Nothing moves before the model has loaded, or during an AR session (`renderer.xr.isPresenting`).

### Picker

- Printed only when the configurator has views **and** `picker` is on.
- One button per view, in saved order, plus **Reset view** (`data-view=""`), which moves to `DEFAULT_VIEW`.
- The button of the view the camera moved to, from the picker or from a group, has `aria-pressed="true"`. The visitor turning the model clears it.

### Auto-rotate

- Uses OrbitControls' own `autoRotate`. `auto_rotate_speed` is its `autoRotateSpeed`: 2 is one turn in 30 seconds.
- Stops for good on the first OrbitControls `start` event (the visitor turning or zooming).
- Off for `prefers-reduced-motion: reduce`, and paused while `generateImageData()` takes the cart and quote snapshot.
- Does not run in the editor canvas.

---

## Data Model

### Auto-rotate — `_wp3dconf_camera_presets` (post meta)

Two keys added next to `fov`, defaulted by `Data_Repository::get_camera_presets()`, so configurators saved before 1.5.1 load with Auto-rotate off:

```json
{ "fov": 50, "auto_rotate": false, "auto_rotate_speed": 2 }
```

On the page the object is `window.WP3dConf.cameraPresets`.

### Views — `_wp3dconf_camera_views` (post meta)

```json
{
  "picker": false,
  "items": [
    {
      "id": "v-k3x9qa",
      "label": "Close-up: Handle",
      "position": [0.12, 0.35, 0.48],
      "target": [0, 0.1, 0],
      "duration": 1
    }
  ]
}
```

`Camera_Views::normalize_views()` cleans it on save and on every read. It returns `null`, and the meta is deleted, when no view is usable.

| Field | Rule |
|---|---|
| `id` | `sanitize_key()`, at most 40 characters. Empty or repeated ids are dropped. The editor makes `v-` plus six characters. |
| `label` | `sanitize_text_field()`, at most 100 characters. Empty becomes "Untitled". |
| `position` | Three finite numbers, each clamped to ±`MAX_DISTANCE` (20). Anything else drops the view. |
| `target` | Three finite numbers, each clamped to ±`MAX_TARGET` (5). Defaults to `[0, 0, 0]`. |
| `duration` | Seconds, clamped to 0.2–5. Defaults to 1. |
| `picker` | Boolean. |

A view whose `position` is within 0.01 of its `target` is dropped, because the camera can't look from the point it looks at. At most `MAX_VIEWS` (50) are kept.

### Group assignment — layer setting `camera_view`

A group or sub group stores only a view id, under `camera_view` in `_wp3dconf_layer_settings`. It is saved, exported, imported and duplicated with the other layer settings.

After every save, `normalize_saved_settings()` removes a `camera_view` that names no saved view, so deleting a view clears it from the groups that used it.

---

## PHP Side

Class `WP3DCONF\CameraViews\Camera_Views`.

### Constants

| Constant | Value |
|---|---|
| `SETTING_KEY` | `camera_view` |
| `VIEWS_META` | `_wp3dconf_camera_views` |
| `MAX_VIEWS` | 50 |
| `MAX_DISTANCE` | 20.0 |
| `MAX_TARGET` | 5.0 |

### Public helpers

- `Camera_Views::normalize_views( $raw )`: static. Cleans a stored or submitted value; returns the array above or `null`.
- `normalize_saved_settings( $post_id )`: drops `camera_view` settings that point at no view.
- `render_picker( $skin, $config_id )`: prints the picker markup.

### Saving

Views arrive in the `camera_views` POST field (`Module_Base`'s default for the slug) during the normal configurator save, sent by the editor through `createHostSaveSync()`. The core save request has already checked the nonce, the post and the edit capability; `Module_Base::save_from_configurator()` decodes and sanitizes the payload, and `save()` keeps only what `normalize_views()` allows.

### Payloads

**`window.wp3dconfEditorData.cameraViews`** (editor):

```json
{
  "iconId": "camera-views",
  "views": { "picker": false, "items": [ … ] },
  "i18n": { … }
}
```

**`window.WP3dConf.cameraViews`** (frontend; absent when there are no views):

```json
{
  "groups": { "<group uid>": "<view id>" },
  "views": { "picker": false, "items": [ … ] }
}
```

`groups` is built from the **saved** `_wp3dconf_layer_settings`, not the layer payload, and keeps only ids that name a view.

### Hooks used

| Hook | Use |
|---|---|
| `wp3dconf/editor/save_configurator` (20) | `normalize_saved_settings()`, after the module's own save |
| `wp3dconf/frontend/canvas/after_canvas` | `render_picker()` |

The group control is declared in `layer_settings_controls()` with `type => camera_view` and shown for `group` and `subgroup` layers. Its component is registered by the module's editor bundle under the same type.

Picker markup contract: an Alpine component (`x-data="wp3dconfCameraViews"`) on `[data-wp3dconf-camera-views]`, `role="toolbar"`, printed `hidden` with `x-ignore` and started by the script once it runs. Each button carries its view id in `data-view`. Classes are `wp3dconf-camera-views`, `wp3dconf-camera-views-button` and `wp3dconf-camera-views-reset`; style them in your theme if needed.

---

## Editor

Files in `common/_dev/modules/camera-views/`:

- `main.ts`: loads the state, registers the `camera_view` control with `registerControl()` from `wp3dconf-module-kit`, and registers the window with `wp3dConf.registerComponent()`.
- `state.ts`: the views being edited, shared by the window and the group control, so an unsaved view shows in both. Also `captureView()` and `applyView()`, the conversions between the camera and the stored units.
- `CameraViewsEditor.vue`: the window, toggled by the toolbar icon's action (`camera-views`). It saves through the host save, like Model Animation.
- `CameraViewControl.vue`: the group's "Move to" select. It uses the host's `useControls()`, so the value is a normal layer setting with undo history and visibility rules.

### Reaching the editor camera

Since 1.5.1 the editor's 3D store exposes the canvas camera to modules:

```ts
const store3D = window.wp3dConf.use3DStore();

store3D.orbitControls;   // EditorOrbitControls | null: { object (the camera), target, update() }
store3D.cameraDistance;  // framing distance, 0 while no model is framed
```

`ModelCanvas.vue` sets both through `setCameraRig()` when cientos' `OrbitControls` mounts, and clears them when the canvas is rebuilt for another model or unmounted. Check for `null` before use. Anything you change on the camera, call `orbitControls.update()` afterwards.

---

## Frontend Runtime

Not bundled: native ES modules loaded with `wp_enqueue_script_module()` and listed with their imports in `Camera_Views::frontend_script_modules()`. They import each other as `@wp3dconf/camera-views/<name>`. Add an `import` and that list has to change with it; `tests/test-script-module-imports.php` fails if they differ.

`main.js` starts on `DOMContentLoaded`. With no group view and no picker it binds nothing. It subscribes to:

| Host event | Used for |
|---|---|
| `wp3dconf/frontend/user/group_toggled` | Group rules |
| `wp3dconf/frontend/modelLoaded` | Clear the picker's current button when the visitor turns the model |

Files (`modules/camera-views/assets/frontend/js/`):

- `camera.js`: `readViews()` validates the payload; `viewAfterClose()` picks the view to return to; `CameraMover` runs the moves on `window.WP3dConf.viewer`. No DOM and no three.js imports, so it is tested with plain objects.
- `picker.js`: the Alpine component and `mountPicker()`, which returns `setValue( id )`.
- `main.js`: reads `window.WP3dConf.cameraViews` and binds the hooks and the picker.

---

## Extending

- **Move the camera from your own code:** `CameraMover` takes any object shaped like the page's `ModelViewer`.

  ```js
  import { CameraMover, DEFAULT_VIEW } from '@wp3dconf/camera-views/camera';

  const mover = new CameraMover( window.WP3dConf.viewer );
  mover.moveTo( { position: [ 0, 0.2, 0.6 ], target: [ 0, 0, 0 ], duration: 1.5 } );
  mover.moveTo( DEFAULT_VIEW );
  ```

  Your script module must depend on `@wp3dconf/camera-views/camera` so it is in the import map, and runs only where the module is on.
- **Change limits:** `MAX_VIEWS`, `MAX_DISTANCE` and `MAX_TARGET` only bound the sanitizer.
- **Rebuilding:** the frontend needs no build; edit the files in `assets/frontend/js/` and reload. After editing `common/_dev/modules/camera-views/`, run the module build (`composer build-assets`, or `pnpm run build:modules` in `common/_dev`). Changes to `use3DStore` or `ModelCanvas.vue` also need the editor build.
- **Changing the saved shape:** there is no schema version on this data. Old configurators must keep loading, so add defensive defaults in `normalize_views()` rather than changing what a field means.

---

## Known limitations (tracked as `@TODO`s)

- One easing (ease-in-out) for every view; no per-view easing.
- Only opening a group moves the camera, not picking an option.
- View edits are not in the editor's undo history, and there's no unsaved-changes warning on leaving the editor.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| The window says "Waiting for the model to load..." after the model has loaded | The editor bundle is older than the module bundle, so `use3DStore()` has no `orbitControls`. Rebuild the editor assets and reload. |
| A group doesn't move the camera | It has no view, its view was deleted (the setting is cleared on save), or the group was opened by conditional logic rather than a click. |
| No buttons over the model | **Show view buttons over the model** is off, or there are no views. |
| Buttons show but do nothing | Alpine isn't on the page (`window.Alpine`); the console says "Alpine missing". |
| The camera jumps instead of moving | The visitor's device asks for reduced motion. |
| A close-up shows more or less at the edges than in the editor | The canvases are different shapes. Field of View and distance match; the aspect ratio does not. |
