# Stock Management

**Audience:** shop owners tracking stock for configurator options, and developers extending or debugging the Stock Management module.
**Applies to:** plugin v1.5.0
**Last updated:** 2026-11-13

The Stock Management module (`stock-management`, shown as **Stock Management** on wp3dconf → Modules) gives each option a stock quantity, a stock status and a backorder setting. Options that are out of stock are disabled on the page with an **Out of Stock** label, the WooCommerce cart and checkout refuse them, and orders take stock out and put it back.

> **Pro only.** The module is listed in `build-scripts/build-lite.php`'s strip list and required from `pro/class-wp3dconf.php`, so it is not in the Lite package.

---

## Using it (shop owner)

1. Enable **Stock Management** on **wp3dconf → Modules**. The cart checks also need the **WooCommerce** module.
2. Open a configurator in the editor and select an option. The **Stock Management** panel has:

   | Control | What it does |
   |---------|--------------|
   | **Manage Stock** | Enable stock management at layer. |
   | **Stock Quantity** | Shown when Manage Stock is on. Enter the quantity amount in the integer value. |
   | **Stock Status** | Shown when Manage Stock is off: In Stock, Out of Stock or Backorder, set by hand. |
   | **Allow Backorders** | Shown when Manage Stock is on. *Use the configurator setting* (default), *Do not allow*, *Allow, and tell the customer*, or *Allow*. |
   | **Low Stock Threshold** | Shown when Manage Stock is on. Blank uses the default in **Settings → General → Stock Management**. |

   The option's **SKU** is under **Price Settings**, not in this panel: it belongs to the configurator itself, so Discount Rules can use it without this module. It shows in the cart, order, emails, quotes and PDF, and on the Stock dashboard.

3. Under **Global Settings → Stock Management**, **Enable Backorder** decides what options set to *Use the configurator setting* do: on, they can be ordered when out of stock and show **Available Backorder**; off, they cannot.
4. Shop-wide settings are in the **Stock Management** group on **Settings → General**, as Get a Quote's are: show "Only n left" (off by default), the default low-stock threshold, low-stock and out-of-stock emails, and whether marking an order **Refunded** puts its stock back (on by default).

### What shoppers see

- An option out of stock is greyed out with **Out of Stock** and cannot be picked. It is never hidden.
- An option on backorder shows **Available Backorder**.
- If an option selected by default is out of stock, the first available option in the same group is selected instead.
- An inspiration that includes a sold-out option is applied with that option swapped, and the page says *Some of the items you picked are out of stock.*
- Quantities are never shown unless "Only n left" is turned on, and then only at or below the low-stock threshold.

The page may be cached, so what it shows is a hint. The cart and checkout check stock again.

### Cart, orders and refunds

- Stock is counted **per option**: two options with the same SKU keep separate counts.
- The cart counts the same option across every line, so two configurations cannot together take more than is in stock. Adding, changing a quantity and checking out (classic and block checkout) are all checked.
- When an order is placed (processing, on hold, completed, or payment complete), stock goes down. Cancelled, pending and failed orders put it back.
- A refund with **Restock refunded items** ticked puts the refunded units back. Marking the order **Refunded** puts back whatever is left, unless that setting is off.
- Stock is never taken or returned twice for the same order line, however often its status changes.
- Only orders placed while the module is on take stock: an older order whose status changes later is left alone.
- A refund puts stock back only once WooCommerce has completed it; if the payment refund fails, nothing changes.
- Adding the same configuration twice adds to one cart line, as before.
- Each change is noted on the order, e.g. *3D option Oak / SKU OAK-01 stock 5 → 4*.
- When backorders are allowed, the cart, order and emails show **Backordered: n** under the option.
- Quotes and Contact Form 7 do not touch stock. Their summaries mark options that are out of stock or on backorder.
- The product's own WooCommerce stock still applies on top.

### Editing quantities

Quantities are saved with the configurator, including autosave and **Save draft**, but only the ones you changed. If an order changed the stock while you were editing, your change is not saved: the field shows the current stock and asks you to enter your change again. Only users who can manage WooCommerce (or the site) can change quantities; editors see them read-only.

Duplicating a configurator copies each option's SKU but not its units: the copy starts at 0, so the same stock is not sold twice. Importing a configurator exported from **wp3dconf → Export** brings its stock with it; the editor's own Export button leaves stock out. A configurator from the 2D plugin cannot be imported, so its stock is entered again.

### The Stock dashboard

**3D Configurators → Stock** lists every option of a configurator with its stock and price. Shop managers and administrators can open it (the same people who can change quantities in the editor).

| Column | What it shows |
|--------|---------------|
| **Option** | The option, with the layers above it, e.g. *Seat › Premium › Leather*. |
| **SKU** | The option's SKU, or a dash. |
| **Stock quantity** | A box you can change, for options managing stock; *Not managed* otherwise. |
| **Status** | In stock, Low stock (at or below the low-stock threshold), On backorder, or Out of stock. |
| **Price before discount** | What the option costs, with the regular price struck through when it is on sale. |
| **Discount applied**, **Price after discount** | With the Discount Rules module on. See [`discount-rules.md`](discount-rules.md). |

- The screen is a WordPress list table laid out like **Posts**, and keeps WordPress's own look rather than the plugin's admin styling.
- Pick the configurator in the dropdown above the table and press **Filter**. The links above it (**All options**, **Managing stock**, **Out of stock**, **Low stock**, **No SKU**) filter the list and show counts; the search box finds an option, a layer name or a SKU.
- Click a column heading to sort by option, SKU, quantity (options not managing stock last), status or price. **Screen Options** sets rows per page (50 by default) and hides columns.
- The line under the heading is the configurator itself: its base price and any discount rules on the whole configuration.
- **Download CSV** and **Download all configurators** sit next to the heading.
- **Save quantities** is under the table; pressing Enter in a quantity box saves too. A quantity that changed since the page loaded is not overwritten: the notice names it and its new quantity.
- Change quantities and press **Save quantities**. As in the editor, if an order changed an option's stock while the page was open, that change is not saved: the page names the option and its current stock, and you enter it again.
- **Download CSV** saves what the table shows (with its filter and search, every page); **Download all configurators** saves every configurator, each under its own header row. The file opens in Excel, prices are plain numbers with a Currency column, and a cell that starts with `=`, `+`, `-` or `@` is saved with a leading `'` so it cannot run as a formula.
- Only options are listed: text fields, selects, formulas and other layers that do not carry stock are not.

---

## How it works (developers)

| Piece | Where |
|-------|-------|
| Module class: controls, payloads, summaries, import/export | `modules/stock-management/class-stock-management.php` |
| Availability rules (pure) | `modules/stock-management/class-availability.php` |
| Options and their state per configurator | `modules/stock-management/class-stock-catalog.php` |
| Stock table | `modules/stock-management/class-stock-repository.php` |
| Store contract: what a store plugin must do for stock | `modules/stock-management/class-stock-store.php` (`Stock_Store`) |
| WooCommerce as a stock store | `modules/stock-management/class-wc-stock.php` (`WC_Stock`), which registers the two below |
| WooCommerce cart and checkout checks, backorder record | `modules/stock-management/class-stock-enforcer.php` |
| WooCommerce order reduce / restore / refund, notes, emails | `modules/stock-management/class-order-stock.php` |
| Stock dashboard, its CSV and quantity saves | `modules/stock-management/class-stock-dashboard.php` |
| Editor quantity control (Vue) | `common/_dev/modules/stock-management/` → `modules/stock-management/assets/editor/` |
| Frontend runtime | `modules/stock-management/assets/frontend/js/` (hand-written ES modules, not bundled) |

### Stores

The module reaches a store plugin only through a `Stock_Store`: refusing out-of-stock options in its cart and checkout, and taking and returning stock as its orders change. WooCommerce is `WC_Stock`. Another store plugin adds its own through `wp3dconf/stock/stores`; every available store is registered once all plugins have loaded, so a site selling through two stores counts stock in both. The Stock dashboard's capability is the first available store's (`manage_woocommerce` for WooCommerce, else `manage_options`). Product data, such as a product's SKU, comes from core's `WP3DCONF\Store`.

### Data

- **Layer settings** (`_wp3dconf_layer_settings`): `sm_manage_stock`, `sm_stock_status` (`instock`/`outofstock`/`onbackorder`), `sm_backorders` (`inherit`/`no`/`notify`/`yes`), `sm_low_stock`. Unknown values fall back to the defaults. `sm_sku` is read by other modules: do not rename it. These keys are printed on the page with the rest of the layer settings, except `sm_low_stock`.
- **Configurator switch**: post meta `_wp3dconf_sm_enable_backorder`. On means `notify` for options on `inherit`, off means `no`.
- **Quantities**: table `{prefix}wp3dconf_stock`, one row per `(config_id, layer_uid)`, never in the layer settings (an editor save would overwrite sales). Decrements and increments are single SQL statements; editor writes compare against the quantity the editor loaded. A managed option with no row counts as 0. Created by `dbDelta` on the first admin request after enabling, versioned by `wp3dconf_sm_db_version`; kept on uninstall.
- **Order line meta**: `_wp3dconf_sm_tracked` (set at checkout; only marked lines take stock), `_wp3dconf_sm_reduced` (`{ "config_id:uid": units }` actually taken) and `_wp3dconf_sm_backordered` (`{ uid: units short }`). The backorder record is written after a line is added (`woocommerce_add_to_cart`) and kept out of the cart line's key (`woocommerce_cart_id`), so identical configurations still merge. Refund restocks run on `woocommerce_order_partially_refunded` / `woocommerce_order_fully_refunded`, after the refund succeeded. The summary carries `sm_sku`, `sm_status` and `sm_backordered` per option, so a PDF made later shows what applied at the sale.

### Availability

`Availability::evaluate()` is the one definition:

- Managed: available when the quantity covers the demand or backorders are allowed; a backorder when it does not. The stored status is ignored.
- Unmanaged: the status alone decides.
- Label: *Out of Stock* when unavailable; *Available Backorder* on backorder, unless the option's policy is `yes` (allowed without telling the shopper).

### Frontend

The page gets `WP3dConf.stockManagement = { source: 'stock', states: { uid: { available, backorder, label, qty? } }, i18n }`. The runtime disables unavailable options with `store.setLayerEnabled( uid, false, 'stock' )`, so Conditional Logic re-enabling an option cannot make it buyable, and a rule's "select" skips it. A rule such as "when Oak is disabled, select Walnut" does fire when Oak sells out. The **Out of Stock** label is shown while the `stock` lock is held. The default selection is repaired by editing `activeLayers` before the model loads, and whole configurations through `wp3dconf/frontend/configuration/resolved`.

### Hooks used

`wp3dconf/data/summary_data`, `wp3dconf/data/custom_data_html`, `wp3dconf/editor/save_draft`, `wp3dconf/editor/save_configurator_response`, `wp3dconf/admin/duplicated_configurator`, `wp3dconf/export/data`, `wp3dconf/import/validate`, `wp3dconf/import/created`, `registerControl()`, and on the page `wp3dconf/frontend/configuration/resolved`. See [`hooks-backend.md`](hooks-backend.md) and [`hooks-frontend.md`](hooks-frontend.md).

### Hooks it adds

`wp3dconf/stock/dashboard_columns`, `wp3dconf/stock/dashboard_rows` and `wp3dconf/stock/dashboard_configurator_notes` add columns and header-row lines to the Stock dashboard and its CSV; Discount Rules uses them. See [`hooks-backend.md`](hooks-backend.md).
