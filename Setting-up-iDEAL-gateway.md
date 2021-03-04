After you have completed the onboarding process, follow these steps to navigate to the iDEAL payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **iDEAL** edit button under Mollie Settings.

![](https://github.com/mollie/WooCommerce/blob/develop/wiki_images/iDEAL_Gateway.PNG)

You can configure the following settings for iDEAL gateway:

![](https://github.com/mollie/WooCommerce/blob/develop/wiki_images/iDEAL_Settings.PNG)

* **Enable/Disable** - Once enabled, the iDEAL option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default iDEAL.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Description** - Payment method description that the customer will see on your checkout. Default Select your bank.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.
* **Show iDEAL banks dropdown** - If you disable this, a dropdown with various  iDEAL banks will not be shown in WooCommerce checkout, so users will select a iDEAL bank on the Mollie payment page after checkout. Default enabled.
* **Issuers empty option** - This text will be displayed as the first option in the iDEAL issuers drop down. If nothing is entered, "Select your bank" will be shown. Only if the above 'Show iDEAL banks dropdown' is enabled.