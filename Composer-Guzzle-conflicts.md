Mollie Payments for WooCommerce uses the lirbary Guzzle for handling communication with the Mollie API. Some other WordPress plugins also use Guzzle, but a different version. This can result into conflicts when the Mollie plugin requires another version. Please update all plugins to the latest versions to make sure that they all use the latest version of the required libraries.  

At the moment the Mollie plugin uses Guzzle 6.3.3.

Plugins that can cause conflicts:
- Leadpages
- Klarna, uses Guzzle 5.3.1
- ConstantContact

Fixed:
- Cardinity (updated within 24 hours)