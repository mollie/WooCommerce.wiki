It's possible that a Klarna payment is not possible, because of calculation and rounding issues (Dutch: verschillen in de afronding van bedragen).

The essence of the problem is that with Klarna payments the amounts are checked, and because during that check there are rounding differences, no payment can be made. You can see that in this error message:
> The amount of the order does not match the total amount from the order lines. Expected order amount to be €23.84 but got €23.85.

### The plugin now self-corrects most rounding mismatches

The plugin automatically reconciles small rounding differences before sending an order to Mollie: it computes the diff between the WooCommerce order total and the summed total of the individual order lines, and where there's a residual it adds a dedicated "Rounding difference" surcharge or discount line item to absorb it. This handles the common case of a few cents of drift between the order total and the sum of its lines, and means many rounding mismatches that used to surface as the error above no longer occur.

### If you still hit a rounding mismatch

If the error above still occurs despite this, it's most likely due to custom code or another plugin rounding amounts at the wrong moment, in a way the automatic correction doesn't cover. We've seen this before with:
- plugins that add costs to the payment methods
- plugins that influence shipping costs (table rate shipping)

Check your site for plugins like these, disable them temporarily and try to find out of they are indeed the cause of the issue. 

You can also get rounding issues when this option is enabled:
WooCommerce > Settings > Tax > Round tax at subtotal level, instead of rounding per line

## Plugins with known issues

### [WooCommerce Table Rate Shipping Module](https://wordpress.org/plugins/woocommerce-table-rate-shipping/)
This plugin hasn't had updates in 5 years and isn't updated for WooCommerce 3.x. Use another plugin, and if that plugin also has these rounding issues, please contact mollie@paytium.nl. We will not support issues with WooCommerce Table Rate Shipping Module.

### [Table Rate Shipping for WooCommerce](https://codecanyon.net/item/table-rate-shipping-for-woocommerce/3796656)
Update to at least 4.1.3 that contains fix "Fixed: Improper rounding in Subtotal condition for comma decimal separators".
