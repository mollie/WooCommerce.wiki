Mollie Payments for WooCommerce supports WooCommerce Subscriptions. 

Uses the Mollie [Recurring API](https://www.mollie.com/be/docs/recurring), not the Subscriptions API. That means that:
- a customer gets a mandate after a first successful payment. 
- for as long as that mandate is valid, payments can be created and completed automatically without the need for the customer to manually confirm. 
- these payments are processed via credit card or SEPA Direct Debit (whichever payment method has a valid mandate).
- amount, times, interval are all flexible ([on-demand](https://www.mollie.com/be/docs/recurring#on-demand))
- subscription management is done by WooCommerce Subscriptions, which then sends the actual renewal payment to Mollie

## Supported Payment Methods
The following payment methods provide support for automatic renewal payments via WooCommerce Subscriptions:
* Apple Pay
* Bancontact
* Belfius Direct Net
* Credit card
* EPS
* Giropay
* iDEAL
* KBC/CBC
* SOFORT Banking

## Advanced features support
The following [Advanced Features](https://docs.woocommerce.com/document/subscriptions/payment-gateways/#section-3) are supported:
- multiple subscriptions
- modify recurring total
- modify payment date
- payment method change by customer

## Switching subscriptions
The M4W plugin supports [Subscription Switching](https://docs.woocommerce.com/document/subscriptions/switching-guide/). Check your settings in WooCommerce > Settings > Subscriptions.

## Changing Payment Method
Yes, changing payment methods is supported, but only by customers when the renewal payment failed. See [issue #118](https://github.com/mollie/WooCommerce/issues/118). 

## Free trials
Mollie doesn’t have an option to only register the payment method (IBAN details or creditcard details), so to automatically process the payment after the trial you will need a payment upfront. What you could do is set the first payment to €1 (sign-up fee), that would verify the payment method, and set the free trial to whatever you want with the renewal payment being the full amount to be charged after that.

## Frequently asked questions

### FAQ 1: All subscriptions are set to "Manual Renewal"
If a new subscription is automatically set to "Manual Renewal" even when the payment was paid, it might be possible that your site is in staging mode. Please see 
[WooCommerce Subscriptions Staging Mode](https://docs.woocommerce.com/document/subscriptions-handles-staging-sites/), which explains how to see if a site is in staging mode and how to change it to live mode. This doesn't just happen when you use a staging site, these examples can also cause a site to go to staging mode:
* move from domain.com to test.domain.com
* move from olddomain.com to newdomain.com
* move from domain.com/site to domain.com

If your site is not in staging mode, and existing subscriptions are set to Manual Renewal for/after renewal payments, please see the [Mollie Subscription Status tool](https://github.com/mollie/WooCommerce/wiki/Mollie-Subscriptions-Status) tool.

***

For reference:
- [Subscription Payment Gateway Integration Guide](https://docs.woocommerce.com/document/subscriptions/develop/payment-gateway-integration/)