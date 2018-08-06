# All issues with Guzzle should be fixed in Mollie Payments for WooCommerce 4.0.1 which will be available as an update in the WordPress dashboard starting August 6th.

=== BELOW INFORMATION IS OUTDATED ===

Mollie Payments for WooCommerce uses the library Guzzle for handling communication with the Mollie API. Some other WordPress plugins also use Guzzle, but a different version. This can result into conflicts when the Mollie plugin requires another version. Please update all plugins to the latest versions to make sure that they all use the latest version of the required libraries.  

At the moment the Mollie plugin uses Guzzle 6.3.3.

Plugins that can cause conflicts:
- Leadpages
- Klarna, uses Guzzle 5.3.1. Part of Klarna's SDK, they will not be updating it as that plugin is retired and will be replaced by [Klarna Checkout for WooCommerce](wordpress.org/plugins/klarna-checkout-for-woocommerce.). [Users are asked to migrate to the new plugin which does not use Guzzle.](https://docs.woocommerce.com/document/moving-v2-v3-klarna/)
- ConstantContact
- Simple Locator 

Fixed:
- Cardinity (updated within 24 hours)