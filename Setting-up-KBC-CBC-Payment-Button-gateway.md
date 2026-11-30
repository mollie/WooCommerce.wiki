After you have completed the onboarding process, follow these steps to navigate to the KBC/CBC Payment Button payment method settings:

* Go to **WooCommerce > Settings > Payments** and click on **KBC/CBC Payment Button** in the payment gateways list. (Alternatively, go to **WooCommerce > Settings > Mollie Settings > Payment methods** and click **Manage Payment Method** next to KBC/CBC Payment Button.)

![](images/KBC_CBC_Payment_Button_Gateway.PNG)

You can configure the following settings for KBC/CBC Payment Button gateway:

![](images/KBC_CBC_Payment_Button_Settings.PNG)

* **Enable/Disable** - Once enabled, the KBC/CBC Payment Button option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default KBC/CBC Payment Button.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.
* **Show KBC/CBC Banks dropdown** - If you disable this, a dropdown with various KBC/CBC banks will not be shown in the WooCommerce checkout, so users will select a KBC/CBC bank on the Mollie payment page after checkout. 
* **Issuers empty option** - This option will be as the first option in the KBC/CBC issuers drop down, if nothing is entered, ‘Select your bank’ will be shown. Only if the above 'Show KBC/CBC banks dropdown' is enabled.