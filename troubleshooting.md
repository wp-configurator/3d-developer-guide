# Troubleshooting

**Audience:** developers debugging the plugin with its JavaScript and PHP loggers.
**Not for:** shop owners looking for settings help.
**Applies to:** plugin v1.4.1
**Last updated:** 2026-12-03

WP 3D Configurator provides logging tools on both the JavaScript and PHP sides to help you debug issues during development.

---

## JavaScript Logger

`WP3dConfUtils` exposes a lightweight logger that is **silent by default**. It does not output anything to the browser console unless explicitly enabled. The enabled state is stored in `localStorage` and persists across page reloads — so there is zero noise for end users who happen to open DevTools.

### Enabling & Disabling

Run these directly in your browser's developer console:

```js
// Turn logging on
WP3dConfUtils.enableLogger();

// Turn logging off
WP3dConfUtils.disableLogger();
```

### Methods

```js
const { log, warn, error, info, debug } = window.WP3dConfUtils;
```

| Method | Maps to | Description |
|--------|---------|-------------|
| `log(...args)` | `console.log` | General output |
| `warn(...args)` | `console.warn` | Non-critical warnings |
| `error(...args)` | `console.error` | Errors |
| `info(...args)` | `console.info` | Informational messages |
| `debug(...args)` | `console.debug` | Verbose debug output |

All methods accept any number of arguments, identical to their native `console` counterparts.

### Usage

```js
window.addEventListener('wp3dconf/frontend:ready', function() {
  const { addAction } = window.WP3dConf;
  const { log, warn } = window.WP3dConfUtils;

  addAction('wp3dconf/frontend/layer/activated', function({ uid, layer }) {
    log('Layer activated:', uid, layer);
  }, 10);

  addAction('wp3dconf/frontend/data/priceUpdated', function({ store }) {
    log('Price updated:', store.price);
  }, 10);
});

window.addEventListener('wp3dconf/editor:ready', function() {
  const { addAction } = window.WP3dConf;
  const { log, warn } = window.WP3dConfUtils;

  addAction('wp3dconf/editor/configurator-saved', function({ store }) {
    log('Configurator saved. Layer count:', Object.keys(store.layers).length);
  }, 10);

  addAction('wp3dconf/editor/layer-deleted', function({ layer }) {
    warn('Layer deleted — this cannot be undone:', layer);
  }, 10);
});
```

---

## PHP Logger

The plugin includes a `Logger` class for recording debug information during PHP execution. Logs are stored in `wp_options` and are viewable from the plugin's admin debug panel.

### Accessing the Logger

```php
$logger = wp3dconf()->logger;
```

### Methods

| Method | Level | Description |
|--------|-------|-------------|
| `info( $message, $context )` | `INFO` | General informational messages |
| `warning( $message, $context )` | `WARNING` | Non-critical issues worth monitoring |
| `error( $message, $context )` | `ERROR` | Failures that need attention |
| `debug( $message, $context )` | `DEBUG` | Verbose development output |

```php
$logger = wp3dconf()->logger;

$logger->info( 'Order submitted', [ 'order_id' => 123 ] );
$logger->warning( 'API rate limit approaching', [ 'requests' => 950, 'limit' => 1000 ] );
$logger->error( 'Payment failed', [ 'order_id' => 456, 'reason' => 'Card declined' ] );
$logger->debug( 'Processing step', [ 'step' => 'validation', 'order_id' => 789 ] );
```

### What Each Entry Captures

Every log entry automatically records:

| Field | Description |
|-------|-------------|
| `timestamp` | MySQL datetime at time of logging |
| `level` | `INFO`, `WARNING`, `ERROR`, or `DEBUG` |
| `message` | The message string |
| `context` | The `$context` array |
| `file` | Basename of the calling file |
| `line` | Line number of the calling code |
| `user_id` | ID of the currently logged-in WordPress user |
| `ip` | Remote IP address |

### Retrieving & Exporting Logs

```php
$logger = wp3dconf()->logger;

// Get all stored log entries
$logs = $logger->get_logs();

// Export as plain text — useful for support tickets or bug reports
$text = $logger->export_as_text();

// Clear all stored logs
$logger->clear_logs();
```

Logs are stored in `wp_options` under the key `wp3dconf_debug_logs`, newest first, capped at the last **50 entries**.

### Usage in an Addon

```php
add_action( 'wp3dconf/frontend/before_skin_display', function( $skin_instance, $post_id ) {
  wp3dconf()->logger->debug( 'Rendering skin', [
    'skin_id' => $skin_instance->get_skin_id(),
    'post_id' => $post_id,
  ] );
}, 10, 2 );
```

---

## Raising a Support Ticket

Pro only, since 1.4.1. **3D Configurator > Support** sends a ticket to our helpdesk without leaving the dashboard. It needs an active license, and only users who can `manage_options` see it.

Each license can raise **7 tickets per calendar month**. The page shows how many are left. Paste the output of `$logger->export_as_text()` into the description when the issue is a PHP error.

How it works, for anyone debugging a failed ticket:

- The form posts to `admin-post.php` with the action `wp3dconf_support_ticket`, handled by `Support::handle_submit()` in `pro/class-support.php`.
- The handler sends the license key, the EDD item ID (`Support::ITEM_ID`), `home_url()`, the email, subject, description and priority (1-4) to `https://my.wpconfigurator.com/wp-json/wpc-support/v1/tickets`. That relay checks the license, applies the monthly limit and creates the Freshdesk ticket, so no helpdesk key is stored on the site.
- The relay returns the tickets left, which is kept in the `wp3dconf_support_tickets` option (not autoloaded) until the month changes.
- Any error the relay returns, such as an inactive license, is shown as a notice on the Support page.