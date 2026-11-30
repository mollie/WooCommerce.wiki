Mollie Payments for WooCommerce integrates with the WooCommerce Cart and Checkout blocks. For merchants, setup is simple: as soon as blocks are added to your pages, Mollie payment methods are available there too, without extra configuration. See the [WooCommerce Blocks page](https://developer.woocommerce.com/2020/05/27/available-for-testing-a-block-based-woocommerce-cart-and-checkout/) for background on setting up a block-based WooCommerce cart and checkout. WooCommerce Blocks have been part of WooCommerce core (no longer a separate beta plugin) for several years now.

Under the hood this is a dedicated, first-party integration rather than something that "just happens to work": the plugin dynamically re-evaluates which Mollie payment methods are available whenever the currency, billing country, or cart total changes in the checkout block (via an AJAX can-make-payment check), and applies the same gateway-eligibility rules as the classic checkout — including category-based gating for methods like vouchers.

![](images/Cart_block.PNG)
![](images/Checkout_block.png)
