## Setting up Bank Transfer payment gateway

After you have completed the onboarding process, follow these steps to navigate to the Bank Transfer payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Bank Transfer** edit button under Mollie Settings.

![](images/Bank_Transfer_Gateway.PNG)

You can configure the following settings for Bank Transfer gateway:

![](images/Bank_Transfer_Settings.PNG)

* **Enable/Disable** - Once enabled, the Bank Transfer option will show up in checkout. 
* **Title** - This controls the title that the user sees during checkout. Default Bank Transfer.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.
* **Activate expiry date setting** - Enable expiry date for payments checkbox. Enable this option if you want to be able to set the number of days after the payment will expire. This will turn all transactions into payments instead of orders.
* **Expiry date** - Number input field. Number of days after the payment will expire. Default 12 days.
* **Skip Mollie payment screen** - Skip Mollie payment screen when Bank Transfer is selected checkbox. Enable this option if you want to skip redirecting your user to the Mollie payment screen, instead this will redirect your user directly to the WooCommerce order received page displaying instructions how to complete the Bank Transfer payment. 

Before you enable Mollie - Bank Transfer gateway, be sure that you have disabled WooCommerce Direct bank transfer to avoid possible conflicts. 

## Setting up SEPA Direct Debit gateway

After you have completed the onboarding process, follow these steps to navigate to the SEPA Direct Debit payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **SEPA Direct Debit** edit button under Mollie Settings.

![](images/SEPA_Direct_Debit_Gateway.PNG)

You can configure the following settings for SEPA Direct Debit gateway:

![](images/SEPA_Direct_Debit_Settings.PNG)

* **Enable/Disable** - Once enabled, the SEPA Direct Debit option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default SEPA Direct Debit.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Activate expiry date setting** - Enable expiry date for payments checkbox. Enable this option if you want to be able to set the number of days after the payment will expire. This will turn all transactions into payments instead of orders.
* **Expiry date** - Number input field. Number of minutes after the payment will expire. Default 0 days.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.

## Setting up iDEAL gateway

After you have completed the onboarding process, follow these steps to navigate to the iDEAL payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **iDEAL** edit button under Mollie Settings.

![](images/iDEAL_Gateway.PNG)

You can configure the following settings for iDEAL gateway:

![](images/iDEAL_Settings.PNG)

* **Enable/Disable** - Once enabled, the iDEAL option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default iDEAL.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout. Default Select your bank.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Activate expiry date setting** - Enable expiry date for payments checkbox. Enable this option if you want to be able to set the number of days after the payment will expire. This will turn all transactions into payments instead of orders.
* **Expiry date** - Number input field. Number of minutes after the payment will expire. Default 0 days.
* **Show iDEAL banks dropdown** - If you disable this, a dropdown with various  iDEAL banks will not be shown in WooCommerce checkout, so users will select a iDEAL bank on the Mollie payment page after checkout. Default enabled.
* **Issuers empty option** - This text will be displayed as the first option in the iDEAL issuers drop down. If nothing is entered, "Select your bank" will be shown. Only if the above 'Show iDEAL banks dropdown' is enabled.

## Setting up Klarna Pay later gateway

After you have completed the onboarding process, follow these steps to navigate to the Klarna Pay later payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Klarna Pay later** edit button under Mollie Settings.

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
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” * button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Activate expiry date setting** - Enable expiry date for payments checkbox. Enable this option if you want to be able to set the number of days after the payment will expire. This will turn all transactions into payments instead of orders.
* **Expiry date** - Number input field. Number of minutes after the payment will expire. Default 0 days.

## Setting up PayPal gateway

After you have completed the onboarding process, follow these steps to navigate to the PayPal payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **PayPal** edit button under Mollie Settings.

![](images/PayPal_Gateway.PNG)

You can configure the following settings for PayPal gateway:

![](images/PayPal_Settings.PNG)

* **Enable/Disable** - Once enabled, the PayPal option will show up in your checkout.

**PayPal display settings**

* **Title** - This controls the title that the user sees during checkout. Default: PayPal.
* **Description** - Payment method description that the customer will see in your checkout.
* **Display logo** - Display logo in your checkout page. Default enabled.

**Sales countries**

* **Sell to specific countries** - Drop-down list of all available countries. To select the  desired countries, select one or several countries from the drop-down list. To select all countries click the “Select all” button, or if you wish to unselect all countries click the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.

**PayPal custom logo**

* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.

**PayPal surcharge**

* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.

**PayPay button display settings**

The PayPal button is optimized for digital goods. And will only appear if the product has no shipping.

The customer's address information can only be retrieved if the transaction has been done with the Orders API.

* **Display on cart page** - Enable the PayPal button to be used in the cart page. Default: Disabled.
* **Display on product page** - Enable the PayPal button to be used in the product page. Default: Disabled.
* **Button text language and color** - Select the text and the color of the button.
* **Minimum amount to display button** - If the product or the cart total amount is under this number, then the button will not show up.

## Setting up SOFORT Banking gateway

After you have completed the on-boarding process, follow these steps to navigate to the SOFORT Banking payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **SOFORT Banking** edit button under Mollie Settings.

![](images/SOFORT_Banking_Gateway.PNG)

You can configure the following settings for SOFORT Banking gateway:

![](images/SOFORT_Banking_Settings.PNG)

* **Enable/Disable** - Once enabled, the SOFORT Banking option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default SOFORT Banking.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.

## Setting up MyBank gateway

After you have completed the onboarding process, follow these steps to navigate to the MyBank payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **MyBank** edit button under Mollie Settings.

![](images/MyBank_Gateway.PNG)

You can configure the following settings for MyBank gateway:

![](images/MyBank_Settings.PNG)

* **Enable/Disable** - Once enabled, the MyBank option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default MyBank.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.

## Setting up Belfius Direct Net gateway

After you have completed the onboarding process, follow these steps to navigate to the Belfius Direct Net payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Belfius Direct** Net edit button under Mollie Settings.

![](images/Belfus_Direct_Net_Gateway.PNG)

You can configure the following settings for Belfius Direct Net gateway:

![](images/Belfus_Direct_Net_Settings.PNG)

* **Enable/Disable** - Once enabled, the Belfius Direct Net option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Belfius Direct Net.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.

## Setting up EPS gateway

After you have completed the onboarding process, follow these steps to navigate to the EPS payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **EPS** edit button under Mollie Settings.

![](images/EPS_Gateway.PNG)

You can configure the following settings for EPS gateway:

![](images/EPS_Settings.PNG)

* **Enable/Disable** - Once enabled, the EPS option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default EPS.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.

## Setting up Klarna Slice it gateway

After you have completed the onboarding process, follow these steps to navigate to the Klarna Slice it payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Klarna Slice it** edit button under Mollie Settings.

![](images/Klarna_Slice_it_Gateway.PNG)

To accept payments via Klarna, all default WooCommerce checkout fields should be enabled and required:

* First name
* Last name
* Country / Region
* Street address
* Town / City
* Postcode / ZIP
* Phone
* Email address

You can configure the following settings for Klarna Slice it gateway:

![](images/Klarna_Slice_it_Settings.PNG)

* **Enable/Disable** - Once enabled, the Klarna Slice it option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Klarna Slice it.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.

## Setting up paysafecard gateway

After you have completed the onboarding process, follow these steps to navigate to the paysafecard payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **paysafecard** edit button under Mollie Settings.

![](images/paysafecard_Gateway.PNG)

You can configure the following settings for paysafecard gateway:

![](images/paysafecard_Settings.PNG)

* **Enable/Disable** - Once enabled, the paysafecard option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default paysafecard.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.

## Setting up Gift cards gateway

After you have completed the onboarding process, follow these steps to navigate to the Gift cards payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Gift cards** edit button under Mollie Settings.

![](images/Gift_cards_Gateway.PNG)

You can configure the following settings for Gift cards gateway:

![](images/Gift_cards_Settings.PNG)

* **Enable/Disable** - Once enabled, the Gift cards option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Gift cards.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Show gift cards dropdown** - If you disable this, a dropdown with various gift cards will not be shown in the WooCommerce checkout, so users will select a gift card on the Mollie payment page after checkout.  When enabled you must choose a gift card option before placing the order.
Issuers empty option - This text will be displayed as the first option in the gift card dropdown, but only if the above 'Show gift cards dropdown' is enabled.

## Setting up Voucher gateway

After you have completed the onboarding process, follow these steps to navigate to the Voucher payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Voucher** edit button under Mollie Settings.

![](images/Voucher_Gateway.PNG)

You can configure the following settings for Voucher gateway:

![](images/Voucher_Settings.PNG)

* **Enable/Disable** - Once enabled, the Voucher option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Voucher.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee. 
* **Select the default products category** - You can choose between four options, “Meal”, “Eco”, “Gift” and “No category”. In order to process it, all products in the order must have a category. This selector will assign the default category for the shop products. Default Meal.

Once you enable Voucher gateway, navigate to any Simple or Variable product and choose one of the four options for the Product voucher category under Mollie Settings:

![](images/Product_Mollie_Settings.PNG)

Once you enable Voucher gateway, navigate to product categories and choose one of the four options for the Mollie voucher category to apply to all products with the chosen category:

![](images/Product_categories.PNG)

Once you enable Voucher gateway, when you do the bulk edit on the products overview you will have an option to choose one of the four options for the Mollie voucher category  for the selected products:

![](images/Products%20bulk.PNG)

## Setting up Credit Card gateway

After you have completed the onboarding process, follow these steps to navigate to the Credit Card payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Credit Card** edit button under Mollie Settings.

![](images/Credit_Card_Gateway.PNG)

You can configure the following settings for Credit Card gateway:

![](images/Credit_Card_Settings.PNG)

* **Enable/Disable** - Once enabled, the Credit Card option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Credit Card.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Enable Mollie Components** - Enable the Mollie Components for this gateway.

**Customize icons** 

* **Enable Icons Selector**
* **Show American Express Icon**
* **Show Carta Si icon**
* **Show Carte Bancaire Icon**
* **Show Maestro Icon**
* **Show Mastercard Icon**
* **Show Visa Icon**
* **Show VPay Icon**

## Setting up Giropay gateway

After you have completed the onboarding process, follow these steps to navigate to the Giropay payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Giropay** edit button under Mollie Settings.

![](images/Giropay_Gateway.PNG)

You can configure the following settings for Giropay gateway:

![](images/Giropay_Settings.PNG)

* **Enable/Disable** - Once enabled, the Giropay option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Giropay.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.

## Setting up KBC CBC Payment Button gateway

After you have completed the onboarding process, follow these steps to navigate to the KBC/CBC Payment Button payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General.**
* Click the **KBC/CBC Payment Button** edit button under Mollie Settings.

![](images/KBC_CBC_Payment_Button_Gateway.PNG)

You can configure the following settings for KBC/CBC Payment Button gateway:

![](images/KBC_CBC_Payment_Button_Settings.PNG)

* **Enable/Disable** - Once enabled, the KBC/CBC Payment Button option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default KBC/CBC Payment Button.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.
* **Show KBC/CBC Banks dropdown** - If you disable this, a dropdown with various KBC/CBC banks will not be shown in the WooCommerce checkout, so users will select a KBC/CBC bank on the Mollie payment page after checkout. 
* **Issuers empty option** - This option will be as the first option in the KBC/CBC issuers drop down, if nothing is entered, ‘Select your bank’ will be shown. Only if the above 'Show KBC/CBC banks dropdown' is enabled.

## Setting up Bancontact gateway

After you have completed the onboarding process, follow these steps to navigate to the Bancontact payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Bancontact** edit button under Mollie Settings.

![](images/Bancontact_Gateway.PNG)

You can configure the following settings for Bancontact gateway:

![](images/Bancontact_Settings.PNG)

* **Enable/Disable** - Once enabled, the Bancontact option will show up in checkout.
* **Title**- This controls the title that the user sees during checkout. Default Bancontact.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.
* **Initial order status** - Select box with options Pending payment and On hold (default). Some payment methods take longer than a few hours to complete. The initial order state is then set to 'On hold'. This ensures the order is not cancelled when the setting Hold Stock (minutes) is used.

## Setting up Przelewy24 gateway

After you have completed the onboarding process, follow these steps to navigate to the Przelewy24 payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Przelewy24** edit button under Mollie Settings.

![](images/Przelewy24_Gateway.PNG)

To accept payments via Przelewy24, a customer email is required for every payment.

You can configure the following settings for Przelewy24 gateway:

![](images/Przelewy24_Settings.PNG)

* **Enable/Disable** - Once enabled, the Przelewy24 option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Przelewy24.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.
* **Sell to specific countries** - Drop down list of all available countries. To select the  desired countries select one or several countries from the drop down list. To select all countries click on the “Select all” button, or if you wish to unselect all countries click on the “Select none” button. If the field is left empty, then the countries from the WooCommerce general settings will be set.
* **Payment Surcharge** - Choose between ‘no fee’, ‘fixed fee’, ‘percentage’ and ‘fixed fee and percentage’ payment surcharge for this gateway. Default: No fee.

## Setting up Apple Pay gateway

After you have completed the onboarding process, follow these steps to navigate to the Apple Pay payment method settings:

* Go to **WooCommerce  > Settings > Mollie Settings > General**.
* Click the **Apple Pay** edit button under Mollie Settings.

![](images/Apple_Pay_Gateway.PNG)

You can configure the following settings for Apple Pay gateway:

![](images/Apple_Pay_Settings.PNG)

The following options are required to use the Apple Pay gateway:

* **Enable/Disable** - Once enabled, the Apple Pay option will show up in checkout.
* **Title** - This controls the title that the user sees during checkout. Default Apple Pay.
* **Display logo** - Display logo on the checkout page. Default enabled.
* **Enable custom logo** - Enable the feature to add a custom logo for this gateway. This feature will have precedence over other logo options. Default: Disabled.
* **Description** - Payment method description that the customer will see on your checkout.

The following options are required to use the Apple Pay Direct button:

* **Enable Apple Pay Button on Cart page** - Enable the Apple Pay direct buy button on the Cart page.
* **Enable Apple Pay Button on Product page**  - Enable the Apple Pay direct buy button on the Product page.


