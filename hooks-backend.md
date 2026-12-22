# Backend Hooks & Filters

**Audience:** developers hooking into the admin and configurator editor.
**Not for:** shop owners or 3D artists.
**Applies to:** plugin v1.3.5
**Last updated:** 2026-10-29

Actions and filters available in the WordPress admin - covering the configurator editor and general admin/settings areas.

Modules document their own hooks in their own guides. For the editor side of Custom Fields (`wp3dconf/custom_fields/settings_controls`, `editor_payload`, `type_definition`) see [custom-fields.md](custom-fields.md#extension-points). For the `wp3dconf/analytics/*` hooks see [analytics.md](analytics.md#hooks).

---

## JavaScript - Lifecycle Events

Before registering editor hooks, wait for the appropriate event.

| Event | Description |
|-------|-------------|
| `wp3dconf/editor:before-mount` | Fires before the Vue editor app is mounted. `event.detail.editor` exposes the editor instance. Use this to register custom Vue components. |
| `wp3dconf/editor:ready` | Fires when the editor is fully initialised. Register all editor actions and filters here. |

```js
// Register custom Vue components before the editor mounts
window.addEventListener('wp3dconf/editor:before-mount', function(event) {
  const editor = event.detail.editor;

  editor.component('MyComponent', MyComponent);
});

// Register hooks once the editor is ready
window.addEventListener('wp3dconf/editor:ready', function(event) {
  const { addAction, addFilter } = window.WP3dConf;

  addAction('wp3dconf/editor/layer-added', function({ layer }) {
    console.log('New layer added:', layer);
  }, 10);
});
```

---

## JavaScript - Global API

```js
const { addAction, addFilter, hasAction, removeAction } = window.WP3dConf;
```

### `addAction( hook, callback, priority )`

| Parameter  | Type     | Default | Description |
|------------|----------|---------|-------------|
| `hook`     | String   | -       | The hook name |
| `callback` | Function | -       | The function to call |
| `priority` | Number   | `10`    | Lower numbers run first |

### `addFilter( hook, callback, priority )`

Same signature as `addAction`. The `callback` must return the first argument (the filtered value).

---

## JavaScript Editor Actions

#### `wp3dconf/editor/model-loaded`

Fires after the 3D model has been loaded in the editor canvas.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The editor Pinia store |
| `store3D` | Object | The Three.js/TresJS store |

---

#### `wp3dconf/editor/configurator-saved`

Fires after the configurator has been successfully saved with **Save** (or autosave). Not fired by **Save draft**: see `configurator-draft-saved`.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The editor Pinia store |
| `data`    | Object | The server's response data. Modules can add to it with the PHP filter `wp3dconf/editor/save_configurator_response` *(1.5.0)* |

```js
window.addEventListener('wp3dconf/editor:ready', function() {
  const { addAction } = window.WP3dConf;

  addAction('wp3dconf/editor/configurator-saved', function({ store }) {
    console.log('Saved. Layers:', store.layers);
  }, 10);
});
```

---

#### `wp3dconf/editor/configurator-draft-saved`

*Since 1.5.0.* Fires after a successful **Save draft**. Module data posted through `wp3dconf/editor/configurator-data` is only stored on a draft by modules that hook the PHP action `wp3dconf/editor/save_draft`, which is why this is separate from `configurator-saved`.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The editor Pinia store |
| `data`    | Object | The server's response data, `{ post_id, ... }` plus anything modules added |

---

#### `wp3dconf/editor/layer-inserted`

Fires when a new layer is inserted into the layer tree (e.g. via drag-and-drop).

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The editor Pinia store |
| `layer`   | Object | The inserted layer |
| `parent`  | Object | The parent layer or group |

---

#### `wp3dconf/editor/layer-added`

Fires when a new layer is added via the Add button.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The editor Pinia store |
| `layer`   | Object | The newly added layer |

```js
window.addEventListener('wp3dconf/editor:ready', function() {
  const { addAction } = window.WP3dConf;

  addAction('wp3dconf/editor/layer-added', function({ layer }) {
    console.log('New layer added:', layer);
  }, 10);
});
```

---

#### `wp3dconf/editor/layer-deleted`

Fires when a layer is deleted from the layer tree.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The editor Pinia store |
| `layer`   | Object | The deleted layer |
| `parent`  | Object | The parent layer or group |

---

#### `wp3dconf/editor/layer-duplicated`

Fires when a layer is duplicated.

| Parameter  | Type   | Description |
|------------|--------|-------------|
| `store`    | Object | The editor Pinia store |
| `layer`    | Object | The original layer |
| `parent`   | Object | The parent layer or group |
| `newLayer` | Object | The newly created duplicate |

---

#### `wp3dconf/editor/layer-reordered`

Fires after layers have been reordered in the layer tree.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The editor Pinia store |

```js
addAction('wp3dconf/editor/layer-reordered', function({ store }) {
  console.log('Reordered layers:', store.layers);
}, 10);
```

---

#### `wp3dconf/editor/configurator-save-failed`

Fires when a save request fails (network error or a rejected response from the server).

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The editor Pinia store |
| `error`   | Mixed  | The error payload returned by the failed request |

```js
addAction('wp3dconf/editor/configurator-save-failed', function({ store, error }) {
  console.error('Save failed:', error);
}, 10);
```

---

#### `wp3dconf/editor/trigger-save`

The host listens for this action to trigger a save programmatically — it's the mechanism `createHostSaveSync().triggerSave()` from `wp3dconf-module-kit` rides on (see [`extend-modules.md`](extend-modules.md)). You won't normally add a listener to this one yourself; call `doAction` to ask the host to save on your module's behalf.

```js
window.WP3dConf.doAction('wp3dconf/editor/trigger-save');
```

---

## JavaScript Editor Filters

#### `wp3dconf/editor/configurator-data`

Filters the `FormData` object before it is submitted to the server on save. Use this to append additional fields. Since 1.5.0 it is applied to **Save draft** too, with `isDraft: true`; the server stores your field on a draft only if you hook `wp3dconf/editor/save_draft`.

| Parameter  | Type     | Description |
|------------|----------|-------------|
| `formData` | FormData | The form data object being submitted |
| `store`    | Object   | The editor Pinia store |
| `isDraft`  | Boolean  | `true` on **Save draft**, absent otherwise *(1.5.0)* |

```js
addFilter('wp3dconf/editor/configurator-data', function(formData, { store }) {
  formData.append('my_custom_field', 'my_value');
  return formData;
}, 10);
```

---

#### `wp3dconf/editor/layer-classes`

Filters the CSS classes applied to a layer row in the editor layer panel.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `classes` | Array  | Array of CSS class strings |
| `store`   | Object | The editor Pinia store |

```js
window.addEventListener('wp3dconf/editor:ready', function() {
  const { addFilter } = window.WP3dConf;

  addFilter('wp3dconf/editor/layer-classes', function(classes, { store }) {
    classes.push('custom-class');
    return classes;
  }, 10);
});
```

---

## PHP Editor Actions

#### `wp3dconf/editor/after_enqueue`

Fires after all editor scripts and styles have been enqueued. Use this to enqueue additional assets that depend on the editor.

```php
add_action( 'wp3dconf/editor/after_enqueue', function() {
  wp_enqueue_script( 'my-editor-addon', plugin_dir_url( __FILE__ ) . 'editor-addon.js' );
} );
```

---

#### `wp3dconf/editor/save_draft`

*Since 1.5.0.* Fires after **Save draft** has stored a configurator's core meta: the draft counterpart of `wp3dconf/editor/save_configurator`, with the same checks already done (nonce, post ID and `edit_post`). It is separate so modules already hooked on `save_configurator` do not start running on drafts. A module whose data must save with a draft hooks both; `Module_Base` hooks only `save_configurator`.

| Parameter  | Type | Description |
|------------|------|-------------|
| `$post_id` | Int  | Configurator post ID |

```php
add_action( 'wp3dconf/editor/save_draft', array( $my_module, 'save_from_configurator' ) );
```

---

## PHP Admin Actions

#### `wp3dconf/admin/register_post_types`

Fires when the plugin registers its post types. Use this to register additional post types alongside `wp3dconf`.

```php
add_action( 'wp3dconf/admin/register_post_types', function() {
  register_post_type( 'my_addon_type', array( /* ... */ ) );
} );
```

---

#### `wp3dconf/admin/register_submenus`

Fires while the plugin registers its wp-admin submenu pages (under `edit.php?post_type=wp3dconf`). Use this to add your own submenu page.

```php
add_action( 'wp3dconf/admin/register_submenus', function() {
  add_submenu_page(
    'edit.php?post_type=wp3dconf',
    __( 'My Addon', 'my-addon' ),
    __( 'My Addon', 'my-addon' ),
    'manage_options',
    'my-addon-page',
    'my_addon_render_page'
  );
} );
```

---

#### `wp3dconf/admin/duplicated_configurator`

*Since 1.5.0.* Fires after a configurator is duplicated (the **Duplicate** row action) and all its post meta copied to the new draft. The copy keeps every layer uid of its source, so a module that keeps per-layer data outside post meta, in its own table for example, copies it here by uid. Runs before the response is sent: do not print anything.

| Parameter      | Type | Description |
|----------------|------|-------------|
| `$new_post_id` | Int  | The new configurator (always a draft) |
| `$post_id`     | Int  | The configurator it was copied from |

```php
add_action( 'wp3dconf/admin/duplicated_configurator', function( $new_post_id, $post_id ) {
  my_addon_copy_rows( $post_id, $new_post_id );
}, 10, 2 );
```

---

#### `wp3dconf/import/created`

*Since 1.5.0. Pro.* Fires after an imported configurator is created and its post meta written. The place to write the section your module added to the export file with `wp3dconf/export/data`. The new configurator keeps the exported layer uids. Imports run in a background batch that may have **no current user**: the upload was already checked (nonce and `manage_options`), so do not check capabilities here.

| Parameter      | Type  | Description |
|----------------|-------|-------------|
| `$post_id`     | Int   | The new configurator (a draft) |
| `$import_data` | Array | The whole decoded file: `version`, `data` and module sections |

---

## PHP Admin Filters

> If you're building a module rather than a standalone addon, prefer overriding
> `layer_settings_controls()`, `layer_types()`, `global_settings_controls()`,
> or `toolbar_icon()` on your `Module_Base` subclass instead of hooking these
> filters directly — see [`extend-modules.md`](extend-modules.md). They exist
> as plain WordPress filters too because `Module_Base` itself is built on top
> of them.

#### `wp3dconf/editor/save_configurator_response`

*Since 1.5.0.* Filters the data the editor receives after a successful **Save** or **Save draft**. A module reports back to its editor UI here, for example values it could not write because they changed since the editor loaded them. Add keys under your module's name; the core keys (`message`, or `post_id` on a draft) are always kept. The editor passes the data to `wp3dconf/editor/configurator-saved` / `configurator-draft-saved`, and `createHostSaveSync()` to `onSaved` / `onDraftSaved`.

| Parameter   | Type  | Description |
|-------------|-------|-------------|
| `$response` | Array | Response data |
| `$post_id`  | Int   | Configurator post ID |
| `$is_draft` | Bool  | `true` for **Save draft** |

```php
add_filter( 'wp3dconf/editor/save_configurator_response', function( $response, $post_id ) {
  $response['my_module'] = array( 'conflicts' => my_module_conflicts( $post_id ) );
  return $response;
}, 10, 2 );
```

---

#### `wp3dconf/export/data`

*Since 1.5.0. Pro.* Filters a configurator's export file before it is encoded. Add your module's data as a **sibling key of `data`**, never inside it: everything under `data` is written back as post meta on import, with no allowlist. `$context` is `'admin'` for the Export page (`manage_options`) or `'editor'` for the editor's Export button (`edit_posts` only), so leave out anything an editor should not be able to read.

| Parameter  | Type   | Description |
|------------|--------|-------------|
| `$export`  | Array  | `version`, `data` and any module sections |
| `$post_id` | Int    | Configurator being exported |
| `$context` | String | `'admin'` or `'editor'` |

```php
add_filter( 'wp3dconf/export/data', function( $export, $post_id, $context ) {
  if ( 'admin' === $context ) {
    $export['my-addon'] = my_addon_rows( $post_id );
  }
  return $export;
}, 10, 3 );
```

---

#### `wp3dconf/import/validate`

*Since 1.5.0. Pro.* Filters whether a decoded import file may be imported, before anything is created. Check the shape of your own section here and return a `WP_Error` to refuse the whole file, so a malformed import creates nothing. Pass an incoming error through unchanged. Same background context as `wp3dconf/import/created`: no capability checks.

| Parameter      | Type            | Description |
|----------------|-----------------|-------------|
| `$valid`       | true\|WP_Error | `true` to import |
| `$import_data` | Array           | The whole decoded file |

```php
add_filter( 'wp3dconf/import/validate', function( $valid, $import_data ) {
  if ( is_wp_error( $valid ) || ! isset( $import_data['my-addon'] ) ) {
    return $valid;
  }
  return is_array( $import_data['my-addon'] )
    ? $valid
    : new WP_Error( 'my_addon_import', __( 'Invalid My Addon data.', 'my-addon' ) );
}, 10, 2 );
```

---

#### `wp3dconf/import/remap_attachments`

*Since 1.4.0.* Filters a configurator's meta during an import, or when one is created from a template, after its images have been sideloaded. Core remaps the attachment IDs it knows about (the 3D model, layer icons and textures); a module that keeps attachment IDs in its own meta swaps them here. List those images in `_wp3dconf_attachment_urls` when saving so they are exported and sideloaded. Runs with an empty map when nothing was sideloaded. An ID missing from the map belonged to the other site, so clear it rather than keep it. See `Inspiration_Gallery::remap_imported_thumbnails()`.

| Parameter    | Type  | Description |
|--------------|-------|-------------|
| `$meta_data` | Array | Imported meta, keyed by meta key |
| `$id_map`    | Array | Old attachment ID (string) => new attachment ID |
| `$post_id`   | Int   | The new configurator post ID |

```php
add_filter( 'wp3dconf/import/remap_attachments', function( $meta_data, $id_map ) {
  if ( isset( $meta_data['_my_addon_image'] ) ) {
    $old = (string) $meta_data['_my_addon_image'];
    $meta_data['_my_addon_image'] = isset( $id_map[ $old ] ) ? $id_map[ $old ] : 0;
  }
  return $meta_data;
}, 10, 2 );
```

---

#### `wp3dconf/store/providers`

*Since 1.4.1.* The store plugins the configurator can ask about products, in priority order; `WP3DCONF\Store` uses the first whose `is_active()` is true. The WooCommerce module adds `WC_Store`. Add a `WP3DCONF\Store_Provider` subclass for another store plugin; it answers `get_name()` and `get_product_sku( $product_id )`, which Discount Rules uses for "The base price of products with these SKUs". Providers are collected on first use; call `Store::reset()` after adding one later.

| Parameter    | Type  | Description |
|--------------|-------|-------------|
| `$providers` | Array | `Store_Provider` instances |

---

#### `wp3dconf/stock/stores`

*Since 1.4.1. Pro, Stock Management module.* The store plugins that take and return option stock. Defaults to `WC_Stock`. Add a `WP3DCONF\StockManagement\Stock_Store` subclass for another store plugin: `register()` adds its cart, checkout and order hooks, and runs once, after all plugins load, for every store whose `is_available()` is true. `get_capability()` decides who may manage stock.

| Parameter | Type  | Description |
|-----------|-------|-------------|
| `$stores` | Array | `Stock_Store` instances |

---

#### `wp3dconf/layer_sku/enabled`

*Since 1.4.1.* Whether options carry a SKU (`WP3DCONF\Layer_Sku`, the `sm_sku` layer setting). While true, the editor shows a **SKU** field in an option's Price Settings, and summaries (cart, order, emails, quotes, PDF) show "SKU: …" after the option. Stock Management and Discount Rules return true; a module that reads option SKUs should do the same. A saved SKU is kept and cleaned either way.

| Parameter  | Type | Description |
|------------|------|-------------|
| `$enabled` | Bool | Default `false` |

```php
add_filter( 'wp3dconf/layer_sku/enabled', '__return_true' );
```

---

#### `wp3dconf/stock/dashboard_columns`

*Since 1.5.0. Pro, Stock Management module.* Filters the columns other modules add to the **3D Configurators → Stock** dashboard and its CSV, after *Price before discount*. Headings are plain text.

| Parameter    | Type  | Description |
|--------------|-------|-------------|
| `$columns`   | Array | Column key => heading |
| `$config_id` | Int   | Configurator shown, or `0` for the all-configurators download |

---

#### `wp3dconf/stock/dashboard_rows`

*Since 1.5.0. Pro, Stock Management module.* Filters one configurator's dashboard rows. Each row has `uid`, `name`, `path` (names of the layers above), `sku`, `managed`, `quantity`, `status` (`instock`, `low`, `onbackorder`, `outofstock`), `regular`, `sale`, `price` and `cells`. Put your columns' values in `cells`, under the keys you added: a float is shown and exported as a price, anything else as plain text (newlines become line breaks on screen).

| Parameter    | Type  | Description |
|--------------|-------|-------------|
| `$rows`      | Array | Rows, in editor order |
| `$config_id` | Int   | Configurator ID |

```php
add_filter( 'wp3dconf/stock/dashboard_columns', function( $columns ) {
  $columns['my_supplier'] = __( 'Supplier', 'my-addon' );
  return $columns;
} );
add_filter( 'wp3dconf/stock/dashboard_rows', function( $rows, $config_id ) {
  foreach ( $rows as $i => $row ) {
    $rows[ $i ]['cells']['my_supplier'] = my_addon_supplier( $config_id, $row['uid'] );
  }
  return $rows;
}, 10, 2 );
```

---

#### `wp3dconf/stock/dashboard_configurator_notes`

*Since 1.5.0. Pro, Stock Management module.* Filters the plain-text lines on a configurator's header row in the dashboard and its CSV, e.g. rules on the whole configuration.

| Parameter    | Type     | Description |
|--------------|----------|-------------|
| `$notes`     | String[] | Lines |
| `$config_id` | Int      | Configurator ID |

---

#### `wp3dconf/admin/settings_fields`

Filters the tab/field definitions on the **wp3dconf → Settings** page. Unlike a typical settings-page hook, this isn't an action that echoes HTML — it's a filter over the same array-based field schema the core settings themselves are defined with, keyed by tab label.

| Parameter | Type  | Description |
|-----------|-------|-------------|
| `$fields` | Array | Tab label => list of field definitions |

```php
add_filter( 'wp3dconf/admin/settings_fields', function( $fields ) {
  $fields[ __( 'My Addon', 'my-addon' ) ] = array(
    array(
      'id'      => 'my_addon_option',
      'label'   => __( 'My Option', 'my-addon' ),
      'type'    => 'text',
      'default' => '',
    ),
  );
  return $fields;
} );
```

---

#### `wp3dconf/editor/tabs`

Filters the tab list in the configurator editor sidebar (default tabs: `model_structure`, `global_settings`).

| Parameter | Type  | Description |
|-----------|-------|-------------|
| `$tabs`   | Array | Registered tabs keyed by tab ID, each `['name' => ..., 'icon' => ...]` |

```php
add_filter( 'wp3dconf/editor/tabs', function( $tabs ) {
  $tabs['my-tab'] = array(
    'name' => __( 'My Tab', 'my-addon' ),
    'icon' => 'settings',
  );
  return $tabs;
} );
```

---

#### `wp3dconf/editor/layer_types`

Filters the available layer types shown in the "Model Structure" tab's draggable layer list (default types: `group`, `subgroup`, `option`). This is what `Module_Base::layer_type()` / `layer_types()` writes into on a module's behalf.

| Parameter | Type  | Description |
|-----------|-------|-------------|
| `$types`  | Array | Registered layer types keyed by type slug, each `['name' => ..., 'icon' => ...]` |

```php
add_filter( 'wp3dconf/editor/layer_types', function( $types ) {
  $types['my-type'] = array(
    'name' => __( 'My Layer Type', 'my-addon' ),
    'icon' => 'edit',
  );
  return $types;
} );
```

---

#### `wp3dconf/editor/global_settings_controls`

Filters the editor's global-settings schema (the "Global Settings" tab). This is what `Module_Base::global_settings_controls()` writes into on a module's behalf — see `modules/woocommerce/class-woocommerce.php` for a worked example of adding an option to an existing control vs. a whole new section.

| Parameter  | Type  | Description |
|------------|-------|-------------|
| `$settings`| Array | Settings schema, keyed by section |

---

#### `wp3dconf/editor/layer_settings_controls`

Filters the schema for the per-layer "Settings" panel shown when a layer is selected in the editor (price, sale price, description, CSS class, etc. live here by default). This is what `Module_Base::layer_settings_controls()` writes into on a module's behalf — see `modules/custom-fields/class-custom-fields.php`'s `layer_settings_controls()` for an example that adds a whole new "Field Settings" section, gated to only show for its own layer types.

| Parameter  | Type  | Description |
|------------|-------|-------------|
| `$settings`| Array | Settings schema, keyed by section |

```php
add_filter( 'wp3dconf/editor/layer_settings_controls', function( $settings ) {
  $settings['my_section'] = array(
    'name'     => __( 'My Settings', 'my-addon' ),
    'settings' => array(
      'my_option' => array(
        'name' => __( 'My Option', 'my-addon' ),
        'type' => 'text',
      ),
    ),
  );
  return $settings;
} );
```

**Schema keys added in 1.3.5:**

| Key | On | Effect |
|-----|----|--------|
| `sections` | a settings group | Titled subgroups: `'<key>' => array( 'name' => …, 'desc' => …, 'layout' => 'inline'\|'columns', 'conditions' => … )`. Presentational only; an empty `name` draws no title. |
| `section` | a setting | The section it belongs to |
| `decimals` | a setting with `'input_type' => 'number'` | Decimal places its box accepts; whole numbers only without it |

```php
'my_width' => array(
	'name'       => __( 'Width', 'my-addon' ),
	'type'       => 'text',
	'input_type' => 'number',
	'decimals'   => 2,
	'section'    => 'size',
),
```

The control types `formula`, `range_preview` and `range_tiers` belong to the Formula and Range layers and aren't meant for other settings.

---

#### `wp3dconf/data/sanitize_layer_setting`

Filters one layer setting as an editor save stores it, after the generic sanitizer — for a setting the text sanitizer would damage. Formula uses it to keep `<`, `>` and `%` in an expression. Settings written any other way (import, duplicate, `update_post_meta()`) go through WordPress's `sanitize_post_meta__wp3dconf_layer_settings`. *(1.3.5)*

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `$clean`  | mixed  | Value after the generic sanitizer |
| `$value`  | mixed  | Raw value, unslashed but not sanitized |
| `$key`    | string | Setting key |
| `$uid`    | string | Layer uid |
