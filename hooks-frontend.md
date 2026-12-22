# Frontend Hooks & Filters

**Audience:** developers hooking into the customer-facing configurator, in JavaScript and PHP.
**Not for:** shop owners or 3D artists.
**Applies to:** plugin v1.3.5
**Last updated:** 2026-10-29

Actions and filters available on the customer-facing configurator page - both JavaScript (Alpine.js) and PHP.

Modules document their own hooks in their own guides: Custom Fields (`wp3dconf/custom_fields/*`, `wp3dconf/frontend/customFields/*`) in [custom-fields.md](custom-fields.md#extension-points), Custom Text (`wp3dconf/custom_text/*`) in [custom-text-developer-guide.md](custom-text-developer-guide.md). The visitor analytics action `wp3dconf/frontend/analytics/track` is in [analytics.md](analytics.md#visitor-events).

---

## JavaScript - Lifecycle Event

Before registering hooks, wait for the frontend to be ready.

| Event | Description |
|-------|-------------|
| `wp3dconf/frontend:ready` | Fires when the Alpine.js frontend is fully initialised. Register all frontend actions and filters here. |

```js
window.addEventListener('wp3dconf/frontend:ready', function(event) {
  const { addAction, addFilter } = window.WP3dConf;

  addAction('wp3dconf/frontend/storeInitialized', function() {
    console.log('Frontend store ready');
  }, 10);
});
```

---

## JavaScript - Global API

All JavaScript hooks are accessed via `window.WP3dConf`.

```js
const { addAction, addFilter, hasAction, removeAction } = window.WP3dConf;
```

A utilities object is also available via `window.WP3dConfUtils`.

```js
const { log } = window.WP3dConfUtils;
```

`WP3dConfUtils.formatPriceRaw( price )` formats money as plain text, for control items where `wp_kses()` allows `x-text` but not `x-html`. `store.getUnavailableLayers()` returns the uids hidden or disabled right now. *(1.3.5)*

### `addAction( hook, callback, priority )`

| Parameter  | Type     | Default | Description |
|------------|----------|---------|-------------|
| `hook`     | String   | -       | The hook name |
| `callback` | Function | -       | The function to call |
| `priority` | Number   | `10`    | Lower numbers run first |

### `addFilter( hook, callback, priority )`

Same signature as `addAction`. The `callback` must return the first argument (the filtered value).

---

## JavaScript Actions

#### `wp3dconf/frontend/storeInitialized`

Fires when the Alpine.js store has been initialised. No parameters are passed.

```js
window.addEventListener('wp3dconf/frontend:ready', function() {
  const { addAction } = window.WP3dConf;
  const { log } = window.WP3dConfUtils;

  addAction('wp3dconf/frontend/storeInitialized', function() {
    log('Store initialized');
  }, 10);
});
```

---

#### `wp3dconf/frontend/data/initialized`

Fires after the configurator data has been loaded into the store.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The Alpine.js store instance |

---

#### `wp3dconf/frontend/layer/activated`

Fires when a layer option is activated by the customer.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `uid`     | String | UID of the activated layer |
| `layer`   | Object | The layer object |
| `store`   | Object | The Alpine.js store instance |

---

#### `wp3dconf/frontend/layer/deactivated`

Fires when a layer option is deactivated.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `uid`     | String | UID of the deactivated layer |
| `layer`   | Object | The layer object |
| `store`   | Object | The Alpine.js store instance |

---

#### `wp3dconf/frontend/data/priceUpdated`

Fires whenever the calculated price is updated.

| Parameter      | Type   | Description |
|----------------|--------|-------------|
| `store`        | Object | The Alpine.js store instance |
| `regularPrice` | Number | The total before sale prices |
| `total`        | Number | The total the customer pays |

```js
addAction('wp3dconf/frontend/data/priceUpdated', function({ store }) {
  console.log('Updated price:', store.price);
}, 10);
```

---

#### `wp3dconf/frontend/data/ready`

Fires once, after defaults are filled in and the first total is worked out. Use it instead of `data/initialized` for anything that reads values or prices. *(1.3.5)*

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The Alpine.js store instance |

---

#### `wp3dconf/frontend/layer/customDataUpdated`

Fires when a selected layer's data changes — a Range moved, a text field edited, `store.updateCustomData()` called — after the price is recalculated. A layer's first value fires `layer/activated` instead. *(1.3.5)*

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `uid`     | String | UID of the layer |
| `layer`   | Object | The layer object |
| `store`   | Object | The Alpine.js store instance |

---

#### `wp3dconf/frontend/layer/enabled` / `wp3dconf/frontend/layer/disabled`

Fire when a layer's enabled state changes (independent of selection/visibility — a disabled layer can't be clicked, e.g. via a Conditional Logic `set_state` action).

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `uid`     | String | UID of the layer |
| `layer`   | Object | The layer object |
| `store`   | Object | The Alpine.js store instance |

**Disabling a layer from a module** *(1.5.0)*. Call `store.setLayerEnabled(uid, enabled, source)` with your module slug as `source`. Each source holds its own lock, and the layer stays disabled while any source holds one, so Conditional Logic re-enabling a layer cannot undo your reason for disabling it, and the other way round. These hooks fire only when the layer's state really changes, not for each lock. `store.getLockSources(uid)` lists who holds one. Without a `source`, callers share the `'core'` lock, as before. Conditional Logic uses `'conditional-logic'`, and its "select" action skips a layer another source has locked. `store.enabled` keeps its `{ uid: 'disabled' }` shape.

```js
store.setLayerEnabled('oak', false, 'my-module'); // disabled
store.setLayerEnabled('oak', true, 'my-module');  // enabled again, unless another source still holds a lock
```

---

#### `wp3dconf/frontend/layer/shown` / `wp3dconf/frontend/layer/hidden`

Fire when a layer's visibility changes.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `uid`     | String | UID of the layer |
| `layer`   | Object | The layer object |
| `store`   | Object | The Alpine.js store instance |

---

#### `wp3dconf/frontend/group/opened` / `wp3dconf/frontend/group/closed`

Fire when a group/subgroup layer is expanded or collapsed in the controls UI.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `uid`     | String | UID of the group layer |
| `layer`   | Object | The layer object |
| `store`   | Object | The Alpine.js store instance |

---

#### `wp3dconf/frontend/user/group_toggled` / `wp3dconf/frontend/user/option_clicked`

Fire only for a shopper's own clicks — not for initial state, Conditional Logic actions or field edits. Used by [Model Animation](model-animation-developer-guide.md). *(1.3.5)*

| Hook | Payload |
|------|---------|
| `user/group_toggled` | `{ uid, opened, store }` |
| `user/option_clicked` | `{ uid, store }` |

---

#### `wp3dconf/frontend/modelLoaded` / `wp3dconf/frontend/afterModelLoaded`

Fire once the 3D model has finished loading in the canvas. `modelLoaded` fires first and is used internally to apply the initial active-layer selection to the canvas; `afterModelLoaded` fires once that's done, so it's the safer hook for addon code that needs the canvas fully settled.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `store`   | Object | The Alpine.js store instance |

```js
addAction('wp3dconf/frontend/afterModelLoaded', function({ store }) {
  console.log('Model ready, active layers applied');
}, 10);
```

---

#### `wp3dconf/frontend/canvas/apply`

Fires when a layer change is applied to the 3D canvas. Use this to hook into the rendering pipeline for custom material or mesh logic.

| Parameter      | Type   | Description |
|----------------|--------|-------------|
| `uid`          | String | UID of the layer being applied |
| `layer`        | Object | The layer object |
| `targetMeshes` | Array  | Three.js mesh objects targeted by this layer |
| `customData`   | Object | Any custom data attached to the layer |
| `store`        | Object | The Alpine.js store instance |

```js
addAction('wp3dconf/frontend/canvas/apply', function({ uid, layer, targetMeshes, store }) {
  targetMeshes.forEach(mesh => {
    // Custom mesh manipulation
  });
}, 10);
```

---

#### `wp3dconf/frontend/configuration/applied`

*Since 1.4.0.* Fires once after `store.applyConfiguration()` has replaced the whole selection, for example when a visitor applies an [inspiration](inspiration-gallery-developer-guide.md) or undoes one. Each layer that left or arrived has already fired `layer/deactivated` or `layer/activated`.

| Parameter       | Type   | Description |
|-----------------|--------|-------------|
| `store`         | Object | The Alpine.js store instance |
| `configuration` | Object | The selection now applied, `{ parentUid: [childUid] }`, after defaults were filled in and missing options dropped |
| `previous`      | Object | The configuration it replaced, `{ activeLayers, customData }`; pass it back to `applyConfiguration()` to undo |

```js
addAction('wp3dconf/frontend/configuration/applied', function({ configuration, store }) {
  // Refresh anything that summarises the whole selection.
}, 10);
```

---

## JavaScript Filters

#### `wp3dconf/frontend/price/total`

*Since 1.5.0.* Filters a configuration's total after every layer is counted, in `computeTotals()`, which both the live total and `priceConfiguration()` (an inspiration card's price) use, so both show the same figure. Gets and returns the `{ total, regularPrice }` pair, so a discount can keep the regular price struck through. Anything that is not a pair of numbers is ignored. Change a single layer with `wp3dconf/frontend/price/layer_amounts` instead.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `pair`    | Object | `{ total, regularPrice }` |
| `context` | Object | `{ uids, amounts, context, store }` — `context` is `'page'` for the live total or `'preview'` for `priceConfiguration()` |

```js
addFilter('wp3dconf/frontend/price/total', function(pair) {
  return { ...pair, total: pair.total * 0.9 }; // 10% off, regular price kept
}, 10);
```

The server's matching filter is `wp3dconf/data/total_price`; the cart's is `wp3dconf/woocommerce/cart_item_price`.

---

#### `wp3dconf/frontend/configuration/resolved`

*Since 1.5.0.* Filters the selection `store.resolveConfiguration()` works out for a configuration, before `applyConfiguration()` applies it or `priceConfiguration()` prices it, so an inspiration's shown price always matches what applying it gives. Use it to swap out an option that cannot be chosen right now. Return the same shape; anything else is ignored.

| Parameter   | Type   | Description |
|-------------|--------|-------------|
| `resolved`  | Object | `{ parentUid: [childUid] }`, defaults filled in and missing options dropped |
| `context`   | Object | `{ store, requested }` — `requested` is the map the caller asked for |

```js
addFilter('wp3dconf/frontend/configuration/resolved', function(resolved, { store }) {
  // Drop any option that is disabled right now.
  for (const parent of Object.keys(resolved)) {
    resolved[parent] = resolved[parent].filter((uid) => store.isEnabled(uid));
  }
  return resolved;
}, 10);
```

---

#### `wp3dconf/frontend/price/layer_amounts`

Filters a single active layer's own `{ price, salePrice }` pair before it's added into the running total. Runs once per active layer, before `wp3dconf/frontend/price/layer` (which instead filters the accumulated running total after each layer is folded in). Use this one when you need to change what a specific layer itself is worth; use `price/layer` when you need to adjust the total as a whole.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `amounts` | Object | `{ price, salePrice }` for this layer, read from its settings |
| `context` | Object | `{ uid, layer, store }` |

```js
addFilter('wp3dconf/frontend/price/layer_amounts', function(amounts, { uid, layer, store }) {
  if (uid === 'my-layer-uid') {
    amounts.price += 5;
  }
  return amounts;
}, 10);
```

`store.getLayerAmounts( uid )` reads a layer's `{ price, salePrice }`, mid-pass included. Custom Fields, Range and Formula price their layers here at priority 10, so register higher to adjust them. *(1.3.5)*

> **Mirror every change in PHP** with `wp3dconf/data/manipulate_layer_price`. The live total is only shown; the cart, quote and PDF are priced on the server.

---

#### `wp3dconf/frontend/price/layer`

Filters the price contribution of an individual layer. Return a modified `total` to override the default price calculation.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `total`   | Number | The running total, including this layer |
| `context` | Object | `{ uid, layer, store }` |

```js
window.addEventListener('wp3dconf/frontend:ready', function() {
  const { addFilter } = window.WP3dConf;

  addFilter('wp3dconf/frontend/price/layer', function(total, { uid, layer, store }) {
    if (uid === 'my-layer-uid') {
      return total * 2;
    }
    return total;
  }, 10);
});
```

---

#### `wp3dconf/frontend/summary/layerCustomData`

Filters the custom data shown for a layer in the summary popup. Return `null` to omit the entry entirely (used by Custom Fields to hide a switch's raw `true` value, since the layer name already says everything).

| Parameter | Type          | Description |
|-----------|---------------|-------------|
| `data`    | Object\|null  | The layer's custom data (`store.customData[uid]`), or `null` |
| `context` | Object        | `{ uid, store }` |

```js
addFilter('wp3dconf/frontend/summary/layerCustomData', function(data, { uid, store }) {
  if (!data) return data;
  return { ...data, extra: 'note' };
}, 10);
```

---

#### `wp3dconf/frontend/summary/layerThumbnail`

Filters the image shown beside a layer in the summary popup. Return an image URL; the popup draws it as a CSS `background-image`, never as markup. Used by Custom Image Upload for the shopper's image, and by Custom Fields for the first image uploaded to a File Upload field.

| Parameter   | Type          | Description |
|-------------|---------------|-------------|
| `thumbnail` | String\|null  | Image URL, or `null` |
| `context`   | Object        | `{ uid, store }` |

---

#### `wp3dconf/frontend/summary/layerThumbnailText` *(since 1.4.0)*

Filters short text shown in the same grey thumbnail box when the layer has no image, such as a file type. Printed with `x-text`, never as markup. Used by Custom Fields to show `PDF`, `DOCX` and so on for a File Upload field with no image.

| Parameter | Type          | Description |
|-----------|---------------|-------------|
| `text`    | String\|null  | Text, or `null` |
| `context` | Object        | `{ uid, store }` |

```js
addFilter('wp3dconf/frontend/summary/layerThumbnailText', function(text, { uid, store }) {
  return store.layers[uid]?.type === 'my-type' ? 'NEW' : text;
}, 10);
```

---

#### `wp3dconf/frontend/submit/blocked`

Filters whether the add-to-cart / Get a Quote submission should be blocked. Return `true` to block. Used by Custom Fields to block submission while a required field is empty.

| Parameter | Type    | Description |
|-----------|---------|-------------|
| `blocked` | Boolean | Whether submission is currently blocked |
| `context` | Object  | `{ store, form, context }` — `form` is the form element, `context` is `'cart'` or `'quote'` |

```js
addFilter('wp3dconf/frontend/submit/blocked', function(blocked, { store, context }) {
  if (blocked) return blocked; // Don't override an existing block.
  return myValidationFails(store) ? true : blocked;
}, 10);
```

---

#### `wp3dconf/frontend/storeValuesToRetrieveParams`

Filters the request parameters sent when generating a shareable link (the `?key=` flow). Use this to append additional fields to the payload the server stores.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `params`  | Object | Request params (`action`, `nonce`, `active_layers`, `custom_data`) |
| `store`   | Object | The Alpine.js store instance |

```js
addFilter('wp3dconf/frontend/storeValuesToRetrieveParams', function(params, store) {
  params.my_field = store.myValue;
  return params;
}, 10);
```

---

## PHP Actions

#### `wp3dconf/frontend/toolbar/icons`

*Since 1.4.0.* Fires inside the toolbar (`templates/toolbar.php`), after the share icon, for a module's own toolbar icon. Print a `<span>` so it takes the toolbar's round icon style. A theme that overrides `toolbar.php` needs to keep this hook for such icons to appear.

| Parameter    | Type      | Description |
|--------------|-----------|-------------|
| `$skin`      | Skin_Base | The skin being rendered |
| `$config_id` | Int       | Configurator post ID |

```php
add_action( 'wp3dconf/frontend/toolbar/icons', function( $skin, $config_id ) {
  echo '<span class="my-icon" role="button" tabindex="0" aria-label="' . esc_attr__( 'My tool', 'my-addon' ) . '">…</span>';
}, 10, 2 );
```

---

#### `wp3dconf/frontend/after_enqueue`

Fires after all frontend scripts and styles have been enqueued.

```php
add_action( 'wp3dconf/frontend/after_enqueue', function() {
  wp_enqueue_script( 'my-frontend-addon', plugin_dir_url( __FILE__ ) . 'frontend-addon.js' );
} );
```

---

#### `wp3dconf/frontend/before_skin_display`

Fires before the configurator skin is rendered.

| Parameter        | Type   | Description |
|------------------|--------|-------------|
| `$skin_instance` | Object | The skin class instance |
| `$post_id`       | int    | The configurator post ID |

---

#### `wp3dconf/frontend/after_skin_display`

Fires after the configurator skin has been rendered.

| Parameter        | Type   | Description |
|------------------|--------|-------------|
| `$skin_instance` | Object | The skin class instance |
| `$post_id`       | int    | The configurator post ID |

---

#### `wp3dconf/frontend/form/hidden_fields`

Fires inside the configurator form after the default hidden fields. Use this to output additional hidden inputs.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `$skin`   | Object | The current skin instance |

The `$skin` object exposes a `$skin->store` property - an Alpine.js store reference string (e.g. `$store.wp3dconf_123`). Use this to bind hidden fields to live store values via `x-bind:value`.

```php
add_action( 'wp3dconf/frontend/form/hidden_fields', function( $skin ) {
  // Static value
  echo '<input type="hidden" name="my_field" value="my_value">';

  // Bind to Alpine.js store - value updates reactively as the customer configures
  echo '<input type="hidden" name="active_layers"
    x-bind:value=\'JSON.stringify(' . esc_attr( $skin->store ) . '.activeLayers)\'>';

  // Bind attachment ID
  echo '<input type="hidden" name="attachment_id"
    x-bind:value=\'' . esc_attr( $skin->store ) . '.attachmentID\'>';

  // Bind all custom layer data (text, range, etc.)
  echo '<input type="hidden" name="custom_data"
    x-bind:value=\'JSON.stringify(' . esc_attr( $skin->store ) . '.customData)\'>';
}, 10, 1 );
```

---

#### `wp3dconf/frontend/total_price/after` *(since 1.5.0)*

Fires inside the total price wrapper, after the price, in `templates/total-price.php`. Discount Rules prints its "You save" line here. A theme that overrides the template without this hook only loses what modules print here.

| Parameter | Type   | Description |
|-----------|--------|-------------|
| `$skin`   | Object | Skin_Base instance |

---

### Controls Rendering Actions

These actions fire around the rendering of each control element in the frontend HTML output.

| Hook | Parameters | Description |
|------|-----------|-------------|
| `wp3dconf/frontend/controls/before_html` | `$skin` | Before the entire controls wrapper |
| `wp3dconf/frontend/controls/after_html` | `$skin` | After the entire controls wrapper |
| `wp3dconf/frontend/controls/before_inner_html` | `$skin` | Before the inner controls container |
| `wp3dconf/frontend/controls/after_inner_html` | `$skin` | After the inner controls container |
| `wp3dconf/frontend/controls/before_group_html` | `$skin` | Before a group block is rendered |
| `wp3dconf/frontend/controls/after_group_html` | `$skin` | After a group block is rendered |
| `wp3dconf/frontend/controls/before_control_item` | `$layer, $skin` | Before a control item wrapper |
| `wp3dconf/frontend/controls/before_control_item_inner` | `$layer, $skin` | Before a control item inner container |
| `wp3dconf/frontend/controls/before_layer_html` | `$layer, $skin` | Immediately before the layer-type-specific markup (i.e. before `layer_{type}_html` fires) |
| `wp3dconf/frontend/controls/layer_{type}_html` | `$layer, $skin` | Inside a control item for a specific layer type. Replace `{type}` with the layer type slug (e.g. `layer_color_html`) |
| `wp3dconf/frontend/controls/after_layer_html` | `$layer, $skin` | Immediately after the layer-type-specific markup |
| `wp3dconf/frontend/controls/after_control_item_inner` | `$layer, $skin` | After a control item inner container |
| `wp3dconf/frontend/controls/before_control_icon` | `$uid, $skin` | Before the control icon element |
| `wp3dconf/frontend/controls/after_control_icon` | `$uid, $skin` | After the control icon element |

```php
// Add content after a control icon
add_action( 'wp3dconf/frontend/controls/after_control_icon', function( $uid, $skin ) {
  echo '<span class="my-badge">New</span>';
}, 10, 2 );

// Custom HTML for a specific layer type
add_action( 'wp3dconf/frontend/controls/layer_color_html', function( $layer, $skin ) {
  echo '<span class="color-swatch" style="background:' . esc_attr( $layer['value'] ) . '"></span>';
}, 10, 2 );
```

### Controls Rendering Filters

These filter the classes and attributes rendered on each control item wrapper.

| Hook | Parameters | Description |
|------|-----------|-------------|
| `wp3dconf/frontend/controls/wrapper_classes` | `$classes` | Filters the classes on the outermost controls wrapper element |
| `wp3dconf/frontend/controls/item_classes` | `$classes` | Filters the classes array (`selector`, `class`, `control_type`, `layer_type`) applied to a single control item |
| `wp3dconf/frontend/controls/item_attributes` | `$attr, $uid, $skin` | Filters the full HTML-attribute-string array (`class`, `uid`, Alpine bindings) rendered on a control item |

```php
add_filter( 'wp3dconf/frontend/controls/item_classes', function( $classes ) {
  $classes['my-addon'] = 'my-addon-class';
  return $classes;
} );
```

---

## PHP Filters – Summary & Pricing

Every server-side figure — cart, checkout, orders, Get a Quote, Contact Form 7, the PDF — comes from `Configurator_Utils::get_summary_data()`, which recomputes prices from the posted selection. These filters fire for **every** layer: return the incoming value untouched for layers that aren't yours.

| Filter | Arguments | Use it to |
|--------|-----------|-----------|
| `wp3dconf/data/summary_uids` *(1.3.5)* | `$uids`, `$data`, `$custom_data` | Add a uid that must always be counted, such as a layer that prices itself from other layers |
| `wp3dconf/data/active_layers` *(1.3.5)* | `$active_layers`, `$data` | Change the parent → children map stored with a cart item or quote, which its printed rows come from |
| `wp3dconf/data/custom_data_layer_price` | `$price`, `$layer`, `$field_data` (this layer's custom data), `$data` | Price a layer that stores a value. Core returns 0 for any layer with custom data. |
| `wp3dconf/data/manipulate_layer_price` | `$price`, `$layer`, `$data`, `$custom_data`, `$summary_uids` *(1.3.5)* | Have the last word on a layer's `price` / `sale_price` pair |
| `wp3dconf/data/custom_data_string` | `$string`, `$uid`, `$custom_data`, `$data`, `$summary_uids` *(1.3.5)* | Change the text in brackets after a layer's name, e.g. `Width (1200 mm)`. Escaped when printed. |
| `wp3dconf/data/custom_data_html` | `$html`, `$uid`, `$item`, `$summary_data` | Append HTML after a layer's row. **Escape it yourself** — it reaches emails and the PDF. |
| `wp3dconf/summary/total_rows` *(1.5.0)* | `$rows`, `$args` (`config_id`, `summary_data`, `base_price`, `total_price`, `where`: `email`/`pdf`/`quote`, `quote_id`) | Add rows above the total in the quote and Contact Form 7 emails, the PDF summary and the admin quote screen, each `array( 'label' => text, 'value' => price HTML )`. The templates escape both. |
| `wp3dconf/data/total_price` *(1.5.0)* | `$total`, `$base_price`, `$summary_data`, `$args` (`context`, `data`) | Change a configuration's total. `context` is `cart` (the undiscounted price stored at add-to-cart; change cart prices with `wp3dconf/woocommerce/cart_item_price`), `quote`, `cf7`, `pdf`, or empty from an older caller. A non-numeric result is ignored. |
| `wp3dconf/data/summary_data` *(1.5.0)* | `$summary_data`, `$data`, `$custom_data`, `$flatten_uids` | Freeze a per-layer fact into the record, such as an option's SKU. Add keys under existing uids only; change prices with `manipulate_layer_price`. Escape when printing. |
| `wp3dconf/data/sanitize_custom_data_value` | `$clean`, `$value`, `$key`, `$uid` | Coerce a posted custom-data value after the generic sanitizer |

`$data` is the configurator's `Data_Repository`; `$custom_data` is every layer's custom data, keyed by uid. The total counts a sale price only when `0 < sale < regular` (`Utils::has_sale_price()`, `Utils::effective_price()`).

```php
add_filter( 'wp3dconf/data/manipulate_layer_price', function ( $price, $layer ) {
	if ( 'my-type' !== ( $layer['type'] ?? '' ) ) {
		return $price;
	}

	$price['price'] = round( (float) $price['price'] * 1.1, \WP3DCONF\Utils::get_price_decimals() );

	return $price;
}, 20, 2 );
```

Make the same change in JS with `wp3dconf/frontend/price/layer_amounts`.

---

## PHP Filters – WooCommerce

#### `wp3dconf/woocommerce/cart_item_price` *(since 1.5.0)*

Filters a configured cart line's unit price on every cart recalculation, and when the line is restored from the session (so the mini-cart shows it too), starting from the configuration's undiscounted price stored when it was added. Use it for anything that depends on the shopper's current details, such as their account or address, so it is worked out again rather than frozen at add-to-cart. Only lines added from a configurator reach it. A negative or non-numeric result is ignored.

The configured price is set at priority `1` on `woocommerce_before_calculate_totals` (`Woocommerce::CART_PRICE_PRIORITY`), so discount plugins that change prices on that hook at the usual priority apply on top of it.

| Parameter        | Type   | Description |
|------------------|--------|-------------|
| `$total_price`   | float  | Unit price of the configuration |
| `$cart_item`     | array  | Cart line, with `config_id`, `summary_data` and `_base_price` |
| `$cart_item_key` | string | Cart line key |

```php
add_filter( 'wp3dconf/woocommerce/cart_item_price', function ( $price, $cart_item ) {
	return current_user_can( 'wholesale_customer' ) ? $price * 0.9 : $price;
}, 10, 2 );
```

---

#### `wp3dconf/woocommerce/requires_configuration` *(since 1.5.0)*

Filters whether a product can only be added to the cart from its configurator. By default a product linked to a configurator (its **3D Configurator** setting) is refused when added without a configuration — from a shop-page button, an `?add-to-cart=` link, "Order again" or the block Store API — and its shop-page button says **Customize** and opens the product page. Return `false` to sell such a product without a configuration too.

| Parameter     | Type | Description |
|---------------|------|-------------|
| `$required`   | bool | `true` for a product linked to a configurator |
| `$product_id` | int  | Product ID (the parent for a variation) |

```php
add_filter( 'wp3dconf/woocommerce/requires_configuration', function ( $required, $product_id ) {
	return 123 === $product_id ? false : $required;
}, 10, 2 );
```

---

#### `wp3dconf/woocommerce/valid_config_id` *(since 1.5.0)*

Filters whether a posted configurator may be added to the cart with a product. By default it may only when it is the product's own **3D Configurator** setting (`_wp3dconf_configurator_id`). Otherwise the add is refused with a notice, so a changed request cannot price a product from another configurator. Runs on `woocommerce_add_to_cart_validation` at priority 5, only when the request posts `wp3dconf-config-id`.

| Parameter     | Type | Description |
|---------------|------|-------------|
| `$valid`      | bool | Whether the configurator belongs to the product |
| `$config_id`  | int  | Posted configurator ID |
| `$product_id` | int  | Product being added (the parent for a variation) |

```php
add_filter( 'wp3dconf/woocommerce/valid_config_id', function ( $valid, $config_id, $product_id ) {
	// Also accept the configurators listed in a product's own meta.
	$extra = (array) get_post_meta( $product_id, '_my_extra_configurators', true );

	return $valid || in_array( $config_id, array_map( 'absint', $extra ), true );
}, 10, 3 );
```

---

---

## Skins

#### `wp3dconf/skin/settings_schema`

*Since 1.4.0.* Filters the settings every skin accepts. Each one becomes a shortcode attribute and a block and page builder control. A module adds its own here; the Inspiration Gallery adds `show_inspiration`. Read the value in a hook that receives the skin with `$skin->get_setting( 'my_setting' )`.

| Parameter | Type  | Description |
|-----------|-------|-------------|
| `$schema` | Array | Setting name => `type` (toggle, select, number, text), `label`, `default`, and `options` for a select |

```php
add_filter( 'wp3dconf/skin/settings_schema', function( $schema ) {
  $schema['show_my_feature'] = array(
    'type'    => 'toggle',
    'label'   => __( 'Show my feature', 'my-addon' ),
    'default' => true,
  );
  return $schema;
} );
```

---

#### `wp3dconf/register_skins`

Fires on `plugins_loaded` (priority 20). Use this hook to register a custom skin class via `Skin_Registry::register()`.

| Parameter    | Type           | Description |
|--------------|----------------|-------------|
| `$skin_name` | String         | Unique skin identifier |
| `$skin`      | String\|Object | Fully-qualified class name string or an object instance |

```php
use WP3DCONF\Skin_Registry;

add_action( 'wp3dconf/register_skins', function() {
  Skin_Registry::register( 'my-skin', My_Custom_Skin::class );
} );
```

You can also pass an object instance. The skin system will `clone` it and call `set_post_id()` automatically.

```php
use WP3DCONF\Skin_Registry;

add_action( 'wp3dconf/register_skins', function() {
  Skin_Registry::register( 'my-skin', new My_Custom_Skin() );
} );
```

Your skin class must extend `WP3DCONF\Skin_Base` and implement the `display()` method.

```php
namespace My_Addon;

use WP3DCONF\Skin_Base;
use WP3DCONF\Skin_Registry;

class My_Custom_Skin extends Skin_Base {

  protected $skin_id = 'my-skin';

  public function display( $output = true ) {
    // Render your skin HTML
  }
}
```

---

#### `wp3dconf/registered_skins`

Filters the full array of registered skins after `wp3dconf/register_skins` has fired. Use this to modify or remove existing skin registrations.

| Parameter | Type  | Description |
|-----------|-------|-------------|
| `$skins`  | Array | All registered skins keyed by skin identifier |

```php
add_filter( 'wp3dconf/registered_skins', function( $skins ) {
  unset( $skins['accordion'] );
  return $skins;
} );
```