Mollie Payments for WooCommerce (M4W) supports WooCommerce Subscriptions. 

Uses the Mollie [Recurring API](https://www.mollie.com/be/docs/recurring), not the Subscriptions API. That means that:
- a customer get's a mandate after a first successful payment. 
- for as long as that mandate is valid, payments can be created and completed automatically without the need for the customer to manually confirm. 
- these payments are processed via credit card or SEPA Direct Debit (whichever payment method has a valid mandate).
- amount, times, interval are all flexible ([on-demand](https://www.mollie.com/be/docs/recurring#on-demand))
- subscription management is done by WooCommerce Subscriptions, which then sends the actual renewal payment to Mollie

## Switching subscriptions
The M4W plugin supports [Subscription Switching](https://docs.woocommerce.com/document/subscriptions/switching-guide/). Check your settings in WooCommerce > Settings > Subscriptions.

## Changing Payment Method
No. Will [research](https://github.com/mollie/WooCommerce/issues/118) why. 

## Free trials
Mollie doesn’t have an option to only register the payment method (IBAN details or creditcard details), so to automatically process the payment after the trial you will need a payment upfront. What you could do is set the first payment to €1 (sign-up fee), that would verify the payment method, and set the free trial to whatever you want with the renewal payment being the full amount to be charged after that.

***

For reference:
- [Subscription Payment Gateway Integration Guide](https://docs.woocommerce.com/document/subscriptions/develop/payment-gateway-integration/)