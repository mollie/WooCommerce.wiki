SEPA Direct Debit is used for recurring payments with WooCommerce Subscriptions, and will not be shown in the WooCommerce checkout for regular payments. You also need to enable iDEAL and/or other 'first' payment methods if you want to use SEPA Direct Debit.

After you have completed the onboarding process, follow these steps to navigate to the SEPA Direct Debit payment method settings:

* Go to **WooCommerce > Settings > Mollie Settings**.
* Open the **Payment methods** tab.
* Click **Manage Payment Method** next to SEPA Direct Debit.

![](images/SEPA_Direct_Debit_Gateway.PNG)

You can configure the following settings for SEPA Direct Debit gateway:

![](images/SEPA_Direct_Debit_Settings.PNG)

* **Enable/Disable** - Once enabled, the SEPA Direct Debit option will be used for Subscriptions renewal payments.
* **Title** - This controls the title that the user sees during checkout. Default SEPA Direct Debit.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.

Note: SEPA Direct Debit has no logo or Payment Surcharge settings of its own, since it is never shown as a selectable option at checkout.