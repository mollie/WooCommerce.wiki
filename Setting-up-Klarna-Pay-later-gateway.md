**Note:** Since plugin version 7.5.0, new merchants are set up with the unified [Klarna](https://github.com/mollie/WooCommerce/wiki/Setting-up-Klarna-gateway) gateway instead of this individual Klarna Pay later gateway. This page still applies if you already have Klarna Pay later enabled.

After you have completed the onboarding process, follow these steps to navigate to the Klarna Pay later payment method settings:

* Go to **WooCommerce > Settings > Payments** and click on **Klarna Pay later** in the payment gateways list. (Alternatively, go to **WooCommerce > Settings > Mollie Settings > Payment methods** and click **Manage Payment Method** next to Klarna Pay later.)

![](images/Klarna_Pay_later_Gateway.PNG)

To accept payments via Klarna, all default WooCommerce checkout fields should be enabled and required:

* First name
* Last name
* Country / Region
* Street address
* Town / City
* Postcode / ZIP
* Phone
* Email address

You can configure the following settings for Klarna Pay later gateway:

![](images/Klarna_Pay_later_Settings.PNG)

* **Enable/Disable** - Once enabled, the Klarna Pay later option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Klarna Pay later.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” * button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
