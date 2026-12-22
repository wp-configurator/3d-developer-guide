# Analytics

**Audience:** developers who report sales, quotes or form entries into the analytics, or who add a module's own analytics.
**Not for:** shop owners. The Analytics screen is documented separately once it ships.
**Applies to:** plugin v1.5.0
**Last updated:** 2026-12-08

The analytics stores every configurator event in the plugin's own tables. It does not depend on WooCommerce or any other plugin. A shop, a form or any other plugin reports through one function or one action. A module describes its own price lines through an `Analytics_Extension`.

---

## Tables

Both tables are created on the first `init` after install or update, and upgraded with `dbDelta()` when `Analytics::DB_VERSION` changes. The installed version is kept in the `wp3dconf_analytics_db_version` option.

### `{prefix}wp3dconf_analytics`: one row per event

| Column | Holds |
|---|---|
| `event_type` | `view`, `interact`, `ar_open`, `add_to_cart`, `quote`, `form_submit` or `order`. More through `wp3dconf/analytics/event_types`. |
| `source` | Who reported it, such as `woocommerce`, `get-a-quote` or `contact-form-7`. Free text. |
| `source_ref`, `source_item` | The order, quote or entry ID in the source, and the line within it. |
| `config_id`, `product_id` | Configurator post ID, and the source's product ID if it has one. |
| `session_id` | Random per-tab visitor session ID. No cookie, no personal data. |
| `status` | `completed`, `pending`, `cancelled`, `refunded` or `failed`. |
| `quantity`, `currency` | Units and currency code. |
| `base_price`, `list_total`, `discount_total`, `subtotal` | Money from the configurator. Totals include `quantity`. |
| `source_total` | What the source recorded, after its own coupons, fees or tax. |
| `combo_hash` | MD5 of the sorted chosen layer uids. Equal for identical configurations. |
| `details` | JSON snapshot: `active_layers`, and `summary_data` without each line's `custom_data` and `custom_data_string`. What the shopper typed or uploaded stays on the order or quote only. |
| `created_at`, `updated_at` | UTC. |

### `{prefix}wp3dconf_analytics_items`: one row per amount

The rows of an event add up to its `subtotal` (`amount × quantity`).

| Column | Holds |
|---|---|
| `kind` | `base`, `option`, `custom` (a layer with custom data) or `adjustment`. |
| `module` | `core`, or the slug of the extension that claimed the row. |
| `layer_type`, `item_uid`, `item_name` | The layer, or the adjustment. |
| `group_uid`, `group_name` | The parent group, and its path joined with ` / `. |
| `list_price`, `sale_price`, `amount`, `discount` | Per unit. `amount` is what was charged; `discount` is `list_price - amount`. |
| `quantity`, `meta` | Units, and a small JSON object the claiming extension adds. |
| `event_id`, `config_id`, `created_at` | Copied from the event, so reports do not need a join to filter by configurator or date. |

---

## Reporting an event

```php
\WP3DCONF\Analytics::record(
	array(
		'event'         => 'order',
		'source'        => 'my-shop',
		'source_ref'    => $order_id,
		'source_item'   => $line_id,
		'config_id'     => $config_id,
		'active_layers' => $active_layers, // As the frontend posts it.
		'custom_data'   => $custom_data,
		'quantity'      => 2,
		'status'        => 'pending',
	)
);
```

A plugin that should not depend on the class fires the action instead, with the same array:

```php
do_action( 'wp3dconf/analytics/record', $args );
```

- Pass `summary_data` and `base_price` when the source kept what it charged. Otherwise both are built from the configurator as it is now.
- With a `source_ref`, recording the same source, reference, item and event type again replaces the earlier row. A hook that fires twice never doubles a sale.
- `created_at` (UTC `Y-m-d H:i:s`) backfills a past event.
- Unknown event types are ignored and `record()` returns `0`.

When an order is paid, cancelled or refunded:

```php
\WP3DCONF\Analytics::update_status( 'my-shop', $order_id, 'refunded' );
// or
do_action( 'wp3dconf/analytics/update_status', 'my-shop', $order_id, 'refunded' );
```

A fourth argument limits the change to one `source_item`.

---

## Visitor events

The core frontend bundle reports what visitors do, for the funnel and the view, conversion and AR figures. Each event goes out at most once per configurator and browser-tab session, with `navigator.sendBeacon()`:

| Event | When |
|---|---|
| `view` | The configurator store starts. |
| `interact` | The first option click, group toggle or custom data change. |
| `add_to_cart` | `addToCart()` runs. |
| `ar_open` | A visitor launches AR View on a phone or tablet. Showing the desktop QR code does not count. |

The session is a random 32-character ID in sessionStorage. There is no cookie and no personal data.

Any script can report through the JS action, such as another shop plugin's add-to-cart button:

```js
WP3dConf.doAction( 'wp3dconf/frontend/analytics/track', 'add_to_cart' );
// Another configurator on the page:
WP3dConf.doAction( 'wp3dconf/frontend/analytics/track', 'add_to_cart', 1280 );
```

The browser posts to the `wp3dconf_track` ajax action. It is open to visitors who are not logged in, and it:

- accepts POST only, and checks the `wp3dconf_nonce` nonce. A page served from a full-page cache older than the nonce lifetime (12 to 24 hours) is not counted.
- accepts only the event types in `wp3dconf/analytics/visitor_events`, for a published configurator.
- allows 300 events an hour per IP address.
- records with `source` `visitor` and the session as `source_ref`, so a repeat replaces the row.

Turn tracking off with `wp3dconf/analytics/track_visitors`. A daily WP-Cron event, `wp3dconf_analytics_cleanup`, deletes visitor events older than `wp3dconf/analytics/visitor_retention_days` (400). Orders, quotes and entries are kept.

---

## The Analytics page

3D Configurator > Analytics, in Lite and Pro, for users with `wp3dconf/analytics/capability` (default `manage_options`).

- **Overview**, **Fast & slow movers** and **Combinations** load their widgets from the `wp3dconf_analytics_report` ajax action (nonce `wp3dconf_analytics`, arguments `tab`: `overview`, `movers` or `combinations`, `config_id`, and `days`: 7, 30, 90 or 365). `core/analytics/assets/js/analytics-page.js` draws them with plain DOM and Chart.js 4.6.3, vendored in `core/analytics/assets/vendor/` and loaded on this page only. There is no build step: edit the file and reload.
- **Records** lists every event on the shared `List_Table`, with search, sorting and CSV export. It has no bulk actions: deleting an event would leave its items behind, and the backfill would bring it back.

Money figures count completed orders only, in the currency most of them used in the period. Orders in other currencies are left out and listed in `excluded`, never added up as if they were the same currency. Days and months follow the site's time zone.

- *Configured revenue* is `source_total`: what the shop charged, after its own coupons.
- *Revenue by source* splits the configured price (`subtotal`) by item rows: base price, plain options, and each enabled module. Rows of a disabled module show as Other.
- *Avg upsell per order* is the configured price above the base price.
- *Sale discounts given* is `discount_total`.
- *Fast & slow movers* counts `option` and `custom` item rows of completed orders, per configurator and `item_uid`. Change is against the previous period, and empty for an option with no sales then. Class A options make the first 80% of option revenue, B the next 15%, C the rest; Dead means no sale in 60 days. With one configurator selected, its non-group layers that never sold are listed as Dead.
- *Combinations* groups completed orders by `combo_hash`, named from one order's options. *What sells together* crosses the two groups of one configurator that sold the most units.

### Demo data

To see every tab filled on a dev site, run `php build-scripts/seed-analytics.php <wordpress-root>`. It writes about a year of orders, quotes and visitor sessions for up to three published configurators, with module lines, sale prices, coupons, refunds, a second currency, option trends and two discount rules. For the Stock tab it turns Manage stock on for each configurator's option layers that do not track stock yet, adds them to the orders, and sets quantities that give each status at 30 days. Every row has a `source_ref` starting with `demo-`; `--remove` deletes exactly those, and turns Manage stock off again for the options the seed turned it on for. Options that already tracked stock are never changed. The Stock and Discounts tabs show only with Stock Management and Discount Rules enabled. `--days=N` (30 to 400) shortens the history. Dev only: `build-scripts/` is not shipped.

To hand the same data to testers, export it with its configurators as an installable plugin:

```
php build-scripts/seed-analytics.php <wordpress-root> --export=builds/wp3dconf-analytics-demo.zip
```

The zip holds the configurators in the plugin's own export format, their model and image files and stock quantities, and every demo event, dated relative to the export. A tester with only wp-admin access uploads it under Plugins > Add New > Upload Plugin, activates it, and uses **Tools > Analytics demo**: *Import demo data*, then *Remove demo data* and delete the plugin when done. The page needs `manage_options`; both buttons post with a nonce. With shell access, the same zip loads from the command line:

```
php build-scripts/import-analytics-demo.php <wordpress-root> builds/wp3dconf-analytics-demo.zip
php build-scripts/import-analytics-demo.php <wordpress-root> --remove
```

Both use `build-scripts/analytics-demo/importer.php`. It creates the configurators the way Configurators > Import does, but takes the files from the zip instead of downloading them from the exporting site. It moves the rows onto the new configurator IDs and dates them relative to the import, so the last 30 days stay full. Events are read 5,000 at a time, so it runs within a 128 MB memory limit. Running it again reuses the configurators and replaces the rows. Remove deletes the demo rows, the imported configurators and their files.

### Widgets

The report is plain data, so a module adds a widget with PHP only, through `wp3dconf/analytics/overview_widgets`. Every widget has `id`, `type` and `width` (out of 12):

| Type | Fields |
|---|---|
| `kpis` | `items`: `label`, `value`, `change` (% against the previous period, or null), `format`, `spark` (values or null). |
| `line` | `title`, `format`, `labels`, `series`: `label`, `data`, `previous` (true for the comparison line, hidden with Compare off), `reference` (true for a grey line always shown, such as a reorder point). |
| `bar` | `title`, `format`, `horizontal`, `labels`, `series`: `label`, `data`, `colors` (optional, one per bar: `critical`, `warning`, `good`, `over` or `none`). |
| `funnel` | `title`, `steps`: `label`, `value`. |
| `table` | `title`, `columns`: `key`, `label`, `format`; `rows`: objects keyed by column. |
| `scatter` | `title`, `xLabel`, `yLabel`, `series`: `label`, `points` (`x`, `y`, `label`). The y axis runs from -100 to 150. |
| `heatmap` | `title`, `columns` (labels), `rows`: `label`, `detail` (tooltip), `values` (one number per column). |

Any widget may also have a `note`, shown under it. `format` is `money`, `number`, `percent` or `change` (signed percent).

```php
add_filter(
	'wp3dconf/analytics/overview_widgets',
	function ( $widgets, $report ) {
		$widgets[] = array(
			'id'    => 'my_kpis',
			'type'  => 'kpis',
			'width' => 12,
			'items' => array(
				array(
					'label'  => __( 'Gift wraps', 'my-plugin' ),
					'value'  => $report->count_events( 'gift_wrap' ),
					'change' => null,
					'format' => 'number',
					'spark'  => null,
				),
			),
		);
		return $widgets;
	},
	10,
	2
);
```

`$report->where( $current, $alias, $money )` returns the SQL and values that limit a query to the period, the configurator and, for money, the report currency.

---

## Backfill

On the first install, `Analytics::start_backfill()` copies what the sources already hold. It runs on WP-Cron (`wp3dconf_analytics_backfill`), one batch of 50 per extension every few seconds, and keeps its progress in the `wp3dconf_analytics_backfill` option. When every extension is done it deletes that option and stores the finish time in `wp3dconf_analytics_backfilled_at`. Call `start_backfill()` again at any time: recording a reference twice replaces it.

A source supplies its records by overriding `backfill()`:

```php
public function backfill( $cursor, $limit ) {
	$page    = absint( $cursor ) + 1;
	$entries = my_shop_get_orders( $page, $limit );

	foreach ( $entries as $entry ) {
		Analytics::record( array( /* … */ 'created_at' => $entry->date_gmt ) );
	}

	return count( $entries ) < $limit ? null : $page; // null when done.
}
```

Quotes saved before 1.5.0 do not store `_wp3dconf_module`. The backfill treats a quote with an email as Get a Quote and one without as Contact Form 7, because Get a Quote always asks for an email.

---

## Sources in this plugin

| Module | Class | Records |
|---|---|---|
| WooCommerce | `Woocommerce_Analytics` | One `order` event per configured order line, on every status change. Paid statuses, custom ones included, are `completed`; `pending` and `on-hold` are `pending`; checkout drafts are skipped. Uses the prices stored on the order line. |
| Get a Quote | `Get_A_Quote_Analytics` | One `quote` event per saved quote. |
| Contact Form 7 | `Contact_Form_7_Analytics` | One `quote` event per saved quote. |

Both quote classes extend `Quote_Analytics`, which listens to `wp3dconf/quote/created` and records only the quotes whose module slug matches its own.

## Modules that claim price lines

| Module | Class | Claims | `meta` |
|---|---|---|---|
| Custom Text | `CustomText\Custom_Text_Analytics` | `custom-text` layers | `characters`, `font`. Never the text. |
| Custom Image Upload | `CustomImageUpload\Custom_Image_Upload_Analytics` | `custom-image-upload` layers | `uploaded`, `edited`. |
| Custom Fields | `CustomFields\Custom_Fields_Analytics` | Every registered field type, add-on types included | `field`, `filled`, and `value` for `checkbox`, `radio`, `select`, `switch` and `range` only. |
| Formula | `Formula\Formula_Analytics` | `formula` layers | None. The amount is the computed price. |
| Discount Rules | `DiscountRules\Discount_Rules_Analytics` | No layers. Adds one `adjustment` row per rule applied, from the order line's or quote's `_wp3dconf_dr_discounts` meta: `item_uid` the rule ID, `item_name` its label, `amount` minus the discount per unit. | None. |

With a module disabled, its lines stay `core`.

---

## Adding a module's analytics

A module keeps its analytics in its own `class-<slug>-analytics.php`, holding a `<Module>_Analytics` class, and creates it from its `init()`. A disabled module never loads the file, so nothing of it shows.

```php
namespace WP3DCONF;

class My_Module_Analytics extends Analytics_Extension {

	public function get_slug() {
		return 'my-module';
	}

	public function get_label() {
		return __( 'My Module', 'plugin-text-domain' );
	}

	// Claim the price lines this module produced.
	public function claims_item( $uid, $line, $data ) {
		return isset( $line['type'] ) && 'my-module' === $line['type'];
	}

	// Small detail for the row's `meta`. No personal data.
	public function item_meta( $uid, $line, $data ) {
		return array( 'size' => 'large' );
	}

	// Price changes that are not a layer, such as a discount rule.
	public function adjustments( $event, $summary_data, $data ) {
		return array(
			array(
				'item_uid'  => 'rule-12',
				'item_name' => '10% off',
				'amount'    => -15.00,
			),
		);
	}
}
```

The first extension that claims a line owns it. Unclaimed lines stay `core`.

### A tab of its own

A module with something to say about its own lines adds a tab to the Analytics page, named after `get_label()`, before Records. Return `true` from `has_report()` and the tab's widgets from `get_report()`, in the shapes listed under [Widgets](#widgets). The tab key is the module slug; a disabled module registers nothing, so its tab is gone.

Read through the report's helpers so the period, configurator and currency rules match the other tabs:

- `$report->module_items( $slug, $current = 1 )`: the module's item rows on completed orders, with `meta` decoded, the `event_id`, the order's `source`, `source_ref`, `source_total`, `currency` and `created_at`, `money` (whether the amount counts towards money figures) and `label` (the item name, with the configurator's title when all configurators are shown).
- `$report->module_kpis( $slug, $label, $items = null )`: the three figures every module tab starts with: orders using the module, their share of all orders, and the module's revenue, each against the previous period.
- `$report->units_by_configurator( $current = 1 )`: units sold per configurator on completed orders, for rates per day.
- `$report->kpi( $label, $value, $previous, $format )`, `count_orders( $current )`, `get_currency()`, `get_days()`, `get_config_id()` (0 for all configurators).

```php
public function has_report() {
	return true;
}

public function get_report( $report ) {
	$items = $report->module_items( $this->get_slug() );

	return array(
		array(
			'id'    => 'kpis',
			'type'  => 'kpis',
			'width' => 12,
			'items' => $report->module_kpis( $this->get_slug(), __( 'Orders with my module', 'plugin-text-domain' ), $items ),
		),
		// Bars and tables built from $items.
	);
}
```

Custom Text, Custom Image Upload, Custom Fields, Discount Rules and Stock Management have tabs: fonts and text length; images and how often they were edited; fields, fill rate and the most chosen values; and the discount given per rule, the revenue on the lines it applied to, and units per day against the previous period; and days of stock left for each option with Manage stock on, at this period's sales rate, with a forecast for the first to run out. Stock Management claims no lines: it reads the `core` option rows by `item_uid` against its stock table.

`Analytics_Extension` is a public API. Its method names and return shapes do not change.

---

## Hooks

#### `wp3dconf/analytics/record` (action)
Records an event. Same array as `Analytics::record()`.

#### `wp3dconf/analytics/update_status` (action)
`( $source, $source_ref, $status, $source_item = '' )`. Changes the status of recorded events.

#### `wp3dconf/analytics/recorded` (action)
`( $event_id, $event, $items )`. Fires after an event and its items are stored.

#### `wp3dconf/analytics/event_types` (filter)
`( $types )`. Event types `record()` accepts.

#### `wp3dconf/quote/created` (action)
`( $post_id, $data, $module )`. Fires after `Quote_Module_Trait::create_quote_post()` saves a quote. `$module` is the slug of the module that saved it.

#### `wp3dconf/analytics/visitor_events` (filter)
`( $types )`. Event types the browser may report. Default `view`, `interact`, `ar_open`, `add_to_cart`.

#### `wp3dconf/analytics/track_visitors` (filter)
`( $track, $post_id )`. Whether visitors of a configurator are tracked. Default true.

#### `wp3dconf/analytics/visitor_retention_days` (filter)
`( $days )`. Days visitor events are kept. Default 400; 0 keeps them for ever.

#### `wp3dconf/frontend/analytics/track` (JS action)
`( event, configId? )`. Reports a visitor event. `configId` defaults to the page's configurator.

#### `wp3dconf/analytics/capability` (filter)
`( $capability )`. Capability needed to see the Analytics page and its data. Default `manage_options`.

#### `wp3dconf/analytics/overview_widgets` (filter)
`( $widgets, $report )`. The Overview widgets. See [Widgets](#widgets).

#### `wp3dconf/analytics/event_details` (filter)
`( $details, $args )`. The snapshot stored in `details`. Custom data is already removed.
