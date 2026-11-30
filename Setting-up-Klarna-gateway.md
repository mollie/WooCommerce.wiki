This page covers the unified **Klarna** payment method (shown as "Pay with Klarna" at checkout), which Mollie enabled by default for merchants from plugin version 7.5.0 onward. It replaces the older, individual Klarna Pay later / Klarna Slice it / Klarna Pay now gateways for new setups — if you already have one of those legacy gateways enabled, it keeps working and is documented separately on the [Klarna Pay later](https://github.com/mollie/WooCommerce/wiki/Setting-up-Klarna-Pay-later-gateway) and [Klarna Slice it](https://github.com/mollie/WooCommerce/wiki/Setting-up-Klarna-Slice-it-gateway) pages.

After you have completed the onboarding process, follow these steps to navigate to the Klarna payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > Payment Methods**.
* Click the **Manage Payment Method** button next to **Klarna** under **Currently Active Payment Methods**.

<img alt="image" src="https://github.com/user-attachments/assets/7b99f64d-ac71-4608-9f19-69d54f7172f3" />


To accept payments via Klarna, all default WooCommerce checkout fields should be enabled and required:

* First name
* Last name
* Country / Region
* Street address
* Town / City
* Postcode / ZIP
* Phone
* Email address

You can configure the following settings for the Klarna ("Pay with Klarna") gateway:

![](images/Klarna_Pay_later_Settings.PNG)

* **Enable/Disable** - Once enabled, the Klarna option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Pay with Klarna.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” * button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
