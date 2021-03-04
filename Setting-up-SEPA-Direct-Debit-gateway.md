After you have completed the onboarding process, follow these steps to navigate to the SEPA Direct Debit payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **SEPA Direct Debit** edit button under Mollie Settings.

![](https://github.com/mollie/WooCommerce/blob/develop/wiki_images/SEPA_Direct_Debit_Gateway.PNG)

You can configure the following settings for SEPA Direct Debit gateway:

![](https://github.com/mollie/WooCommerce/blob/develop/wiki_images/SEPA_Direct_Debit_Settings.PNG)

* **Enable/Disable** - Once enabled, the SEPA Direct Debit option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default SEPA Direct Debit.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.