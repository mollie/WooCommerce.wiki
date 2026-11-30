After you have completed the onboarding process, follow these steps to navigate to the iDEAL payment method settings:

* Go to **WooCommerce > Settings > Mollie Settings**.
* Open the **Payment methods** tab.
* Click **Manage Payment Method** next to iDEAL.

![](images/iDEAL_Gateway.PNG)

You can configure the following settings for iDEAL gateway:

![](images/iDEAL_Settings.PNG)

* **Enable/Disable** - Once enabled, the iDEAL option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default iDEAL.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Description** - Payment method description that the customer will see on your checkout. Default Select your bank.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.

Note: since Mollie's iDEAL 2.0 upgrade (June 2024), there is no longer a bank selector dropdown on the WooCommerce checkout page. Buyers now select their bank directly on Mollie's iDEAL payment page, so there is no "Show iDEAL banks dropdown" or "Issuers empty option" setting for this gateway anymore.
