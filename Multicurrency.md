The very short official WooCommerce doc:
https://docs.woocommerce.com/document/shop-currency/

Multicurrency support for WooCommerce has shipped as a native, first-party feature of the Mollie plugin (see the "Multicurrency support for WooCommerce added" entry in the plugin changelog). The plugin builds on the Mollie API, which fully supports multicurrency payments, subscriptions, and refunds.

Multicurrency in WooCommerce can be achieved in 3 ways:
1. Shop's show prices in multiple currencies, but checkout happens in EUR. Supported by WooCommerce (with separate plugins) and Mollie.
2. Shop's use a default currency other than EUR in WooCommerce. Supported by WooCommerce & Mollie out of the box. This is NOT multicurrency, just 'other than EUR currency'.
3. Shop's show prices in various currencies (other than EUR) and shop-customers can also checkout in those currencies. This is the real deal, full multicurrency. WooCommerce does not support this by default, but the Mollie API does. Shop-owners need to use third party plugins to add this support in WooCommerce, working together with the Mollie plugin.

| Plugin | Installs | WooSubs | Status | Costs | 
| --- | --- | ---  | ---  | --- |
|[WooCommerce Multilingual](https://wordpress.org/plugins/woocommerce-multilingual/)| 80k | Needs test | tested & seems compatible | 
|[WooCommerce Currency Switcher](https://wordpress.org/plugins/woocommerce-currency-switcher/)| 30k | Needs test | tested & seems compatible | 
|[WooCommerce Price Based on Country](https://wordpress.org/plugins/woocommerce-product-price-based-on-countries/)| 9k | Needs test | tested & seems compatible |
|[WooCommerce Multi Currency](https://wordpress.org/plugins/woo-multi-currency/)| 4k | Needs test | tested & seems compatible |
|[Currency Switcher for WooCommerce](https://wordpress.org/plugins/currency-switcher-woocommerce/)| 3k | Needs test | tested & seems compatible |

Most of these plugins implement currency switching in a way that's compatible with the Mollie plugin without extra modifications. The area that needs extra testing and attention is these multicurrency plugins in combination with WooCommerce Subscriptions, when currency switching happens in the checkout.
