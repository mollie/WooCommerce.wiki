WIP WIP WIP

With the new Orders API in plugin 5.x a closer integration between WooCommerce and Mollie is possible. This means that changing an order status in WooCommerce wil also change the status of the order at Mollie.

* Canceling an order in WooCommerce, will automatically cancel or refund the order in Mollie
* Completing an order in WooCommerce, will automatically ship and capture the funds of an order in Mollie
* Refunding an order in WooCommerce, will automatically refund or cancel the order at Mollie (plugin 5.1+)

If you would like to disable this functionality, you can add special options to the WordPress options table to disable it. Add these options with a value 1. 

* mollie-payments-for-woocommerce_disableShipOrderAtMollie
* mollie-payments-for-woocommerce_disableCancelOrderAtMollie
* mollie-payments-for-woocommerce_disableRefundOrderAtMollie