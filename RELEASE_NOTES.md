# PayzCore for WooCommerce v1.0.4

## Fixed
- **Checkout failed with "Unable to initiate payment":** WooCommerce returns the order total as text (`"50.00"`) and the plugin passed it on unchanged, while the PayzCore API expected a number. The plugin now sends a number with at most 6 decimals.
- An expired or cancelled event no longer cancels an order that is in a custom paid status (`WC_Order::is_paid()`).

## New
- When a customer pays twice for one order, the second payment is added as an order note.

## Compatibility
- Tested up to WordPress 7.1 and WooCommerce 11.2. Requires PHP 7.4+, WordPress 5.8+, WooCommerce 7.0+.

Download: https://wordpress.org/plugins/payzcore-for-woocommerce/ · Docs: https://docs.payzcore.com/integrations/woocommerce
