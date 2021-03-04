After you have completed the onboarding process, follow these steps to navigate to the Bank Transfer payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Bank Transfer** edit button under Mollie Settings.

![](https://github.com/mollie/WooCommerce/blob/develop/wiki_images/Bank_Transfer_Gateway.PNG)

You can configure the following settings for Bank Transfer gateway:

![](https://github.com/mollie/WooCommerce/blob/develop/wiki_images/Bank_Transfer_Settings.PNG)

* **Enable/Disable** - Once enabled, the Bank Transfer option will show up in checkout. 
* **Title** - This controls the title that the user sees during checkout. Default Bank Transfer.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.
* **Activate expiry date setting** - Enable expiry date for payments checkbox. Enable this option if you want to be able to set the number of days after the payment will expire. This will turn all transactions into payments instead of orders.
* **Expiry date** - Number input field. Number of days after the payment will expire. Default 12 days.
* **Skip Mollie payment screen** - Skip Mollie payment screen when Bank Transfer is selected checkbox. Enable this option if you want to skip redirecting your user to the Mollie payment screen, instead this will redirect your user directly to the WooCommerce order received page displaying instructions how to complete the Bank Transfer payment. 

Before you enable Mollie - Bank Transfer gateway, be sure that you have disabled WooCommerce Direct bank transfer to avoid possible conflicts. 
