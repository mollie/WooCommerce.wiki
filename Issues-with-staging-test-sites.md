There have been multiple people with issues when they copy their site to a staging or test location.
* WooCommerce Subscriptions: all payments are on Manual Renewal, see [FAQ 1](https://github.com/mollie/WooCommerce/wiki/Subscriptions)
* Statuses after payment not updates because production site is set to https, staging site is not and https>http redirect "blocks" the Mollie Webhook communication
* Mollie payments don't work on a localhost installation because the Webhook URL is not accepted by the Mollie API
