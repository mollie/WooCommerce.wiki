After you have completed the onboarding process, follow these steps to navigate to the Voucher payment method settings:

* Go to **WooCommerce > Settings > Payments** and click on **Voucher** in the payment gateways list. (Alternatively, go to **WooCommerce > Settings > Mollie Settings > Payment methods** and click **Manage Payment Method** next to Voucher.)

![](images/Voucher_Gateway.PNG)

You can configure the following settings for Voucher gateway:

![](images/Voucher_Settings.PNG)

* **Enable/Disable** - Once enabled, the Voucher option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Voucher.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countrie**s - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set. 
* **Select the default products categories** - A multi-select field. You can choose any combination of "Meal", "Eco", "Gift" and "Sport & Culture" (leaving it empty applies no category). In order to process it, all products in the order must have a category. This selector will assign the default categories for the shop products. If the Orders API is active, only the first selected category will be used.

Once you enable Voucher gateway, navigate to any Simple or Variable product and choose one of the category options for the Product voucher category under Mollie Settings:

![](images/Product_Mollie_Settings.PNG)

Once you enable Voucher gateway, navigate to product categories and choose one of the category options for the Mollie voucher category to apply to all products with the chosen category:

![](images/Product_categories.PNG)

Once you enable Voucher gateway, when you do the bulk edit on the products overview you will have an option to choose one of the category options for the Mollie voucher category  for the selected products:

![](images/Products%20bulk.PNG)

