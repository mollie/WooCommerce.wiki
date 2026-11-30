Want to make small changes to the "Mollie Payments for WooCommerce" plugin? Use these snippets, provided by others users. Use at your own risk!

***

## Add custom information to Mollie payment object metadata
Possible since Mollie Payments for WooCommerce 5.1. Do not remove default meta data, only add your own! Provide any data you like, for example a string or a JSON object. We will save the data alongside the payment. Whenever you fetch the payment with our API, we’ll also include the metadata. You can use up to approximately 1kB.

Example snippet:
```php
function custom_mollie_metadata( $metadata ) {

	$metadata += array( "vendor_id" => 456 );
	
	return $metadata;
}
add_filter( 'mollie-payments-for-woocommerce_payment_object_metadata', 'custom_mollie_metadata' ); 
```

## Remove notice in emails with uncertain payment status

**Update:** as of recent plugin versions this snippet no longer works. The instructions notice is now registered on `woocommerce_email_after_order_table` as an anonymous function inside the plugin (not as `array($gateway, 'displayInstructions')`), so `remove_action()` can no longer target it by callback and will silently do nothing — there is currently no supported filter to suppress this notice via a simple snippet.

If you need to hide it, the notice is wrapped in `<section class="woocommerce-order-details woocommerce-info mollie-instructions">`, so you can hide it in HTML emails with CSS instead:

```css
.mollie-instructions {
    display: none;
}
```

Note this only hides it visually in HTML emails; it has no effect on plain-text emails, since those print the instructions as plain text without a wrapping element.

## Change 'Payment completed by' text on return page.

The below snippet will shorten the 'Payment completed by' text on the return page for iDEAL, Sofort, Direct Debit and bank transfer payments. The IBAN and BIC are omitted.

**Update:** the source string now uses numbered placeholders (`%1$s`, `%2$s`, `%3$s`) instead of plain `%s`. Match and replace using the current string, keeping the placeholder numbering so arguments still line up:

```php
function mollie_payments_change_payment_completed_text( $translated_text ) {
if ( $translated_text == 'Payment completed by <strong>%1$s</strong> (IBAN (last 4 digits): %2$s, BIC: %3$s)' ) {
$translated_text = 'Payment completed by <strong>%1$s</strong>.';
}
return $translated_text;
}
add_filter( 'gettext', 'mollie_payments_change_payment_completed_text', 20 );
```