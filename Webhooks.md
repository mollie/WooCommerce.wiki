### What are webhooks?

Webhooks are used to connect different systems over the internet.

So whenever there is an update for an order, Mollie will fire a webhook and notify WooCommerce about any updates, such as a payment status. This means that WooCommerce will need to provide a webhook endpoint for these notifications. And that is done by the Mollie plugin.

### Configuration

In most cases it's not necessary to configure anything to receive notifications.

The webhook endpoint is a WordPress REST API route, not a `wc-api` endpoint:

"http(s)://{{your domain}}/wp-json/mollie/v1/webhook"

If you are in a testing or staging environment, please make sure this URL is publicly available.

### How are webhook requests authenticated?

Mollie posts the transaction id to the endpoint above. The plugin accepts the request as genuine when either of the following is true:

* it carries a valid `mollie_webhook_secret` parameter, matching a secret generated for the site. This is the mechanism used by webhook URLs created since the secret was introduced, and is the normal case for current installs.
* it carries a transaction id (prefixed `tr_` for payments or `ord_` for orders) that resolves to an order the shop already knows about. This fallback exists so webhook URLs created before the secret existed keep working for in-flight payments after an upgrade.

A request with neither is rejected with a 401 response. If you're debugging a webhook that isn't arriving, the **Webhook Test** button under **WooCommerce > Settings > Mollie Settings > Advanced settings** will tell you whether Mollie can reach this endpoint at all.

### What IPs will the webhook requests be originating from?

If you want to create a whitelist for the IP range of Mollie, please refer to this page:

[https://help.mollie.com/hc/en-us/articles/213470829](https://help.mollie.com/hc/en-us/articles/213470829)