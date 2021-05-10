After you have completed the onboarding process, follow these steps to navigate to the Mollie Advanced Settings tab:

* Go to **WooCommerce  > Settings > Mollie Settings > Advanced**

![](images/Mollie_Advanced_Settings.PNG)

The following options are required to use the plugin and are used by all Mollie payment methods:

* **Order status after cancelled payment** - Status for orders when a payment (not a Mollie order via the Orders API) is cancelled. Default: pending. Orders with status Pending can be paid with another payment method, customers can try again. Cancelled orders are final. Set this to Cancelled if you only have one payment method or don't want customers to re-try paying with a different payment method. This doesn't apply to payments for orders via the new Orders API and Klarna payments.
* **Payment screen language** - Sending a language (or locale) is required. The option 'Automatically send WordPress language' will try to get the customer's language in WordPress (and respects multilanguage plugins) and convert it to a format Mollie understands. If this fails, or if the language is not supported, it will fall back to American English. You can also select one of the locales currently supported by Mollie, that will then be used for all customers.
* **Store customer details at Mollie** - Should Mollie store customers name and email address for Single Click Payments? Default enabled. Required if WooCommerce Subscriptions is being used! Read more about [Single Click Payments](https://help.mollie.com/hc/en-us/articles/115000671249-What-are-single-click-payments-and-how-does-it-work-) and how it improves your conversion.
* **Select API Method** - Click [here](https://docs.mollie.com/orders/why-use-orders) to read more about the differences between the Payments and Orders API. Default: Order.
* **API Payment Description** - Select among the available variables the description to be used for this transaction. (Note: this only works when the method is set to Payments API)
Available variables: {orderNumber}, {storeName}, {customer.firstname}, {customer.lastname}, {customer.company}. Default: {orderNumber}.

