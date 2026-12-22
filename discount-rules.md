# Discount Rules

**Audience:** shop owners setting up discounts on configured products, and developers extending or debugging the Discount Rules module.
**Applies to:** plugin v1.5.0
**Last updated:** 2026-11-13

The Discount Rules module (`discount-rules`, shown as **Discount Rules** on wp3dconf → Modules) is the 3D configurator's own discount feature. Rules take money off configured products in the WooCommerce cart by customer role, location and SKU. They are separate from any other discount plugin on the site, including one with a similar name; both can run together.

> **Pro only.** Listed in `build-scripts/build-lite.php`'s strip list and required from `pro/class-wp3dconf.php`.

> Discounts apply on the configurator page, in the cart, checkout and orders, in Get a Quote and Contact Form 7 requests, and in the customer's PDF summary.

---

## Using it (shop owner)

1. Enable **Discount Rules** on **wp3dconf → Modules**. It needs the **WooCommerce** module for the cart.
2. Open **3D Configurators → Discount Rules** and click **Add rule**.

| Field | What it does |
|-------|--------------|
| **Name** | Shown to customers next to the discount, e.g. "Trade 10%". |
| **Status** | Off rules are kept but not used. |
| **Applies to** | *The whole configuration*; *Options with these SKUs* (the SKU set on each option under **Price Settings** in the editor); or *The base price of products with these WooCommerce SKUs* (the SKU on the product's Inventory tab in WooCommerce, not an option's; the label names whichever store is active). |
| **SKUs** | Comma-separated. End with `*` to match the start, e.g. `OAK-*`. Matching ignores upper and lower case. |
| **Discount** | *Percentage off*, *Fixed amount off*, or *Fixed price*, per item. A fixed price never raises a price. An option on sale is discounted from its sale price. |
| **On sale** | *Skip options that are already on sale*: those options keep their sale price. On the whole configuration, the rule takes its discount off the rest, e.g. 10% off a 140 configuration with a 20 option on sale is 128. Off by default. Not shown for base-price rules. |
| **Customers** | *Everyone*, *Guests (not logged in)*, or *Customers with one of these roles*. Roles from wholesale and B2B plugins appear here too. |
| **Where** | *Anywhere*, *Only in these places* or *Everywhere except these places*: countries, and states written as `US:CA`. The customer's place is the address WooCommerce charges tax on (**WooCommerce → Settings → Tax → Calculate tax based on**), so discounts and tax always agree. |
| **Configurators** | Leave all unticked for every configurator. |
| **Minimum quantity** | Of the same configuration in one cart line. |
| **Dates** | Optional start and end, both days included, in the site's time zone. |
| **Priority** | Lower numbers go first. See below. |

### When several rules match

For each thing a rule can apply to (each option, the base price, the whole configuration):

1. Rules are taken in priority order, lowest first.
2. A **Stop** rule applies and ends the list: rules after it are ignored.
3. Of the **Best of** rules, only the one with the biggest discount applies.
4. Then every **Add on** rule applies, in order, to what is left.

Option and base-price rules go first; whole-configuration rules then apply to the reduced price. No price goes below 0.

### On the configurator page

- The total shows the discounted price with the regular price struck through, and a line under it such as *You save $46.10 (Trade 10%)*. Inspiration cards show the discounted price too.
- Each visitor sees their own price, even on a cached page: the page asks for that visitor's rules after it loads. Until the answer arrives, and if it never does, the regular price shows; the cart always charges the right price.
- The page prices one item, so a rule with a minimum quantity shows only once the cart has enough.

### In quotes, Contact Form 7 and the PDF summary

- The total is the discounted price for the person submitting, shown with a *Subtotal* row and one row per rule above it, in the quote emails, the Contact Form 7 email's `[summary]`, and the customer's downloaded PDF. `[total_price]` in Contact Form 7 is the discounted total.
- A quote keeps what applied when it was sent, so its screen shows the same figures if the rules change later.
- For Get a Quote, location rules use the country typed in the form (a country name or two-letter code), falling back to the visitor's address when it isn't recognised.
- The quote's invoice starts from that discounted total; its own *Discount (%)* field still applies on top.

### In the cart and orders

- Discounts are worked out again every time the cart is calculated, so a guest who logs in as a trade customer, or changes their address at checkout, gets the right price at once.
- Each rule that applied shows under the product in the cart, checkout and mini-cart, e.g. *Trade 10%: −$24.60* for the whole line.
- The order keeps a line per rule, and a record of what applied, so it stays correct if the rules change later.
- Other discount plugins that change product prices apply on top of the configured price.

### On the Stock dashboard

With Stock Management on, its **3D Configurators → Stock** page gets two more columns:

- **Price after discount** is the everyday price: for anyone, anywhere, buying one, today. Only rules on *Everyone* and *Anywhere*, with no minimum quantity above 1 and running today, count.
- **Discount applied** names the rules behind that price, e.g. *Everyone 10% −$ 0.80*. Below, *In some cases* lists the other rules on the option's SKU and when they apply, e.g. *Wholesale 20%: 20% off · Wholesale customer*, *from 5 units*, *from 2026-12-01*.
- Rules on the whole configuration or the base price are listed on the configurator's own row at the top, since they are not about one option.

---

## How it works (developers)

| Piece | Where |
|-------|-------|
| Module class | `modules/discount-rules/class-discount-rules.php` |
| Rule storage and validation | `modules/discount-rules/class-rule-store.php` |
| The engine (pure PHP) | `modules/discount-rules/class-discount-engine.php` |
| Shopper context: roles, country, date | `modules/discount-rules/class-customer-context.php` |
| WooCommerce cart and orders | `modules/discount-rules/class-cart-discounts.php` |
| Admin screen | `modules/discount-rules/class-rules-page.php` |
| Page price: endpoint and savings line | `modules/discount-rules/class-live-price.php` |
| Quotes, Contact Form 7, PDF summary | `modules/discount-rules/class-summary-discounts.php` |
| Discount columns on the Stock dashboard | `modules/discount-rules/class-dashboard-discounts.php` |
| Page price: engine copy and script | `modules/discount-rules/assets/frontend/js/` (hand-written ES modules) |
| Shared engine cases | `common/_dev/tests/fixtures/discount-rules/cases.json`, run by Vitest and by PHPUnit (`tests/test-discount-engine-parity.php`) |

- **Storage:** option `wp3dconf_dr_rules` (not autoloaded) and `wp3dconf_dr_rules_version`, written only from the admin screen. Every rule is rebuilt from the schema on save and again on read: unknown keys dropped, choices allowlisted, roles and countries checked, numbers clamped. A rule that does not validate is refused with a message and nothing is saved.
- **Trash:** a trashed rule keeps its place in the `wp3dconf_dr_rules` option with a `trashed` time (0 when not trashed; rules saved before the Trash have none and read as 0). `Rule_Store::get_rules()` and `get_rule()` leave trashed rules out unless passed `true`, so the cart, the page price, quotes, the PDF and the Stock dashboard never see them; only the rules list asks for them. Saving a rule never moves it into or out of the Trash: use `trash_rule()`, `restore_rule()`, `delete_rule()` (permanent) and `empty_trash()`. The Trash empties only by hand, and its rules count towards the 200-rule limit. A trashed rule cannot be edited; its edit link says to restore it.
- **On sale:** `target.skip_on_sale` (bool, default false; always false for base-price rules; rules saved before it read as false). The engine is told per option whether it is on sale (`on_sale`: a sale price above 0 and below the regular one), by `line_from_summary()` in the cart, quotes and PDF, by `main.js` on the page and by the Stock dashboard. An option rule with the switch skips options on sale. A whole-configuration rule with it takes its discount off the running price less the on-sale options' share; a rule without it, applied before, reduces that share in proportion. Shared cases "skip on sale: …" cover both engines.
- **Screen:** under `edit.php?post_type=wp3dconf`, capability `manage_woocommerce` (`manage_options` without WooCommerce). The list is built on the plugin's `WP3DCONF\List_Table` (`class-rules-list-table.php`), which supplies its rows from the saved rules: All / On / Off / Trash views, search by name, ID or SKU, sorting by name, priority or status, pagination with rows per page in Screen Options, and row and bulk actions to turn rules on or off or move them to the Trash. In the Trash view they are Restore and Delete permanently, plus an Empty Trash button. The notice after trashing has an Undo button, a POST of Restore with the same nonce. Saving the form is a POST to `admin-post.php`. Row and bulk actions POST back to the list page, where the page's `load-` hook checks the capability and the table's `bulk-discount_rules` nonce before any output. No change is ever made from a GET. The list leaves out the `wp3dconf-wrapper` body class, so it keeps WordPress's own list-table look like Posts; the edit form keeps the plugin's styling.
- **Cart:** hooks `wp3dconf/woocommerce/cart_item_price`. The engine gets the line's undiscounted unit price, its base price, the product SKU, and each selected option's effective price from the stored summary, with option SKUs (`sm_sku`) read from the configurator's current settings. The line's configurator must still be the product's own. The result is kept on the cart line and the order line as `_wp3dconf_dr_discounts`.
- **Page price:** rules are never printed into the page. The script asks `admin-ajax.php?action=wp3dconf_dr_context&config_id=…` (GET, read-only, no nonce, `Cache-Control: private, no-store`) for the rules that apply to the visitor and their context; drafts are refused unless the visitor can edit them. It is admin-ajax rather than REST because REST only recognises a logged-in visitor when a nonce is sent, and a cached page's nonce expires. The script applies them with the copy of the engine through `wp3dconf/frontend/price/total` and fills the `wp3dconf/frontend/total_price/after` placeholder with text only. The two engines must change together: the shared cases fail otherwise.
- **Quotes, CF7, PDF:** hooks `wp3dconf/data/total_price` for the contexts `quote`, `cf7` and `pdf` (never `cart`), and `wp3dconf/summary/total_rows` for the rows above the total in `templates/email/summary-content.php`, `templates/download/content.php` and `common/admin/views/html-quote-summary.php`. A quote saved in the same request stores `_wp3dconf_dr_discounts` (`subtotal`, `adjustments`), which the quote screen reads.
- **Option SKUs** are core's `sm_sku` layer setting (`WP3DCONF\Layer_Sku`). This module turns them on through `wp3dconf/layer_sku/enabled`, so option-SKU rules work with or without Stock Management.
