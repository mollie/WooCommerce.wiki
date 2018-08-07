=== Update: reverted to older version of Mollie API PHP client in Mollie Payments for WooCommerce 4.0.2, because the supposed fix created more issues than it solved. Use Mollie Payments For WooCommerce 3.0.6 if you also use plugins Klarna, Simple Locator, Cardinity, LeadPages, ConstantContact until we can provide a solution. If you experience issues, please contact us.
===

Mollie Payments for WooCommerce uses the library Guzzle for handling communication with the Mollie API. Some other WordPress plugins also use Guzzle, but a different version. This can result into conflicts when the Mollie plugin requires another version. Please update all plugins to the latest versions to make sure that they all use the latest version of the required libraries.  

At the moment the Mollie plugin uses Guzzle 6.3.3.

Plugins that can cause conflicts:
- Leadpages
- Klarna, uses Guzzle 5.3.1. Part of Klarna's SDK, they will not be updating it as that plugin is retired and will be replaced by [Klarna Checkout for WooCommerce](wordpress.org/plugins/klarna-checkout-for-woocommerce.). [Users are asked to migrate to the new plugin which does not use Guzzle.](https://docs.woocommerce.com/document/moving-v2-v3-klarna/)
- ConstantContact
- Simple Locator 

Fixed:
- Cardinity (updated within 24 hours)