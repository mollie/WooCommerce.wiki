In WooCommerce itself you can process refunds in two ways:

* **Automatic**: Refunds change the WooCommerce order status and also reverse the charge so your customer gets their money.
* **Manual**: Refunds change the WooCommerce order status, but you need to return the money manually to your customer.

### Automatic Refunds

These are called Automatic refunds as when you process refunds that are connected to your payment gateway. Once you’ve processed this type of refund in your WooCommerce Admin, no further actions are necessary.

1. **Check**: Review the documentation or support of your payment gateway on whether automatic refunds are available. Most automatic payments fully 1. support this.

2. **Scope**: Refunds normally extend to products, taxes, and shipping fees. However, transaction fees charged by the payment gateway will likely be lost and not refunded.

3. **Setup**: Make sure that your API settings are set and test your payment gateway and refunds while in sandbox or test mode:

4. **WooCommerce**: Refunds can be processed through the Orders.
   * Go to: **WooCommerce > Orders**.
   * Select the order to refund.
   * Go to the order summary, and select “Refund” to start.
   * Specify the **quantity of the product(s)** to be refunded in the text box(es) that appear for each line item. The refund amount will automatically adjust based on the products refunded. If inventory levels are not managed, you can also enter the Refund amount, without adjusting the product quantity.
   * If the quantities of items are not set when issuing a refund then the order is not marked as refunded and the email that is sent will say “partial refund.”
   * **Add refund notes**, if desired.
   * **Select** “Refund $XX.XX via [your gateway]”.

### How Do I Know It Worked?

Order Notes in the right sidebar will log refunds. Keep an eye on the order notes to learn if it’s been logged or if there’s an error message. A successful “Refunded” message in order notes concludes the refund.

### Manual Refunds

1. **Check**: Consult the documentation or support of your payment gateway on whether manual refunds are available. You will either need to: Log in to your payment method account and process the refund there. Transfer the money from your bank account manually.

2. **Scope**: Refunds normally extend to products, taxes, and shipping fees. However, transaction fees charged by the payment gateway will likely be lost and not refunded.

3. **WooCommerce**: Refunds can be processed through your Orders page. To manually refund an order:
   * Go to: **WooCommerce > Orders**
   * Select the order to refund.
   * Go to the order summary, and select “Refund” to start.
   * Specify the **quantity of the product(s)** to be refunded in the text box(es) that appear for each line item. The refund amount will automatically adjust based on the products refunded. If inventory levels are not managed, you can also enter the Refund amount, without adjusting the product quantity.
   * If the quantities of items are not set when issuing a refund then the order is not marked as refunded and the email that is sent will say “partial refund.”
   * **Add refund notes**, if desired.
   * **Select** “Refund $XX.XX manually”.

Items selected for a refund will be noted as refunded.

### Restocking Products Based on Refunds

When processing a refund, you have the option to restock products by ticking the “Restock refunded items” box.

### Current Limitations on Automatic Refunds

* Mollie doesn't allow refunding only part of the amount or quantity of a single order line. If a refund request would leave an order line partially refunded, the plugin rejects it and falls back to processing it as an amount-based refund instead of a line-item refund.
* Only order lines in specific states can be touched by an automatic refund: lines still `created` or `authorized` can be cancelled, while only lines that are `paid`, `shipping`, or `completed` can be refunded. Lines in other states can't be refunded or cancelled automatically.