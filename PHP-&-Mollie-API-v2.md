### Current PHP requirement

Mollie Payments for WooCommerce currently requires **PHP 8.0 or higher** (see the `Requires PHP` header in the plugin and in `readme.txt`). If your host is on an older PHP version, that's the version to upgrade to — the PHP 5.6 requirement described further down this page is historical and no longer applies.

[WooCommerce's own server requirements](https://docs.woocommerce.com/document/server-requirements/) are generally a good baseline to check as well.

### A note on the Mollie API PHP client version

Internally, the plugin still bundles the `mollie/mollie-api-php` **v2** client line (the same client major version referenced throughout the historical sections below) to talk to the Mollie API. This is an implementation detail of the plugin's own dependency management, invisible to merchants and to most developers working with the plugin. It does not require any migration action today, and it has no bearing on the PHP 8.0 requirement above — that requirement comes from the plugin codebase itself, not from the bundled API client.

---

### Historical background (2018)

*The sections below describe the original 2018 rollout of Mollie API v2 support in plugin version 4.0, when the PHP requirement was first raised from PHP 5.x to PHP 5.6. They're kept for historical reference only and no longer reflect the plugin's current requirements or recommended actions — see "Current PHP requirement" above.*

#### Why should I care about API v2?
The biggest benefit to merchants is that API v2 fully supports multicurrency. You can create payments, subscriptions, and refunds in non-EUR currencies. Your account will still be settled in EUR, so new fields have been added in the API to reflect the settlement amount for various resources.

#### Why was the required PHP version changed (in 2018)?
Non-technical explanation: Mollie wanted to be able to use new technologies which required PHP 5.6 or higher, to provide merchants with a more secure and stable payment service.

A bit more technical explanation: version 4.0 of the plugin worked with the Mollie API v2. The plugin uses the Mollie API PHP client to communicate with the Mollie API, and at the time the API PHP client required PHP 5.6 or higher.

#### What plugin owners did at the time if they couldn't upgrade PHP
Shops that couldn't upgrade past PHP 5.5 in 2018 stayed on plugin version 3.0.x, which did not receive bug fixes, new features, or the benefits of Mollie API v2. This is no longer a relevant option today: the plugin now requires PHP 8.0+ outright, and version 3.0.x is long unsupported and incompatible with current WooCommerce/WordPress versions. If you're on an unsupported PHP version today, upgrading PHP (not downgrading the plugin) is the only viable path.
