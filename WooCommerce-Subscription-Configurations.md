Intro
------------
**WooCommerce** has no an integrated Logic to process Recurring Transactions. There is a [WooCommerce Subscription Extension](https://woocommerce.com/products/woocommerce-subscriptions/), which allows the subscriptions to be processed. Our plugins has now full support for Subscriptions, but the mentioned Extension above is required in order to process Recurring Payments. 

**Subscription Products** can only be ordered standalone, it is not allowed to add more than one recurring item to the cart together with a non-recurring product. It is possible to sign up for a Subscription and to specify a `QTY > 1`, depending on how a subscription product is configured.

Payment Method Configuration
------------
This settings are available for the **Checkout** and **Direct (Hosted)** Payment Methods as well.

* New Admin Configuration Settings
  * __Enable Recurring__
  * __Recurring Token__
  * __Init Recurring Transaction Types__ - define the available transactions for the recurring
     * __InitRecurringSale__
     * __InitRecurringSale (3D-Secure)__
 
Create Subscription Product
------------

Please follow these Steps in order to create a recurring profile

* Login to the WordPress Admin Panel
* Go to ```Products``` -> ```Products```
* Click ```Add Product``` or choose a product to edit
* Choose ```Simple subscription``` from the **Product Data** dropdown menu
* Check ```Virtual``` or ```Downloadable``` if needed
* In tab ```General``` you can define your subscription details
    * **Subscription price** - will be used for the **Recurring Sale** Transactions
    * **Subscription length**
    * **Sign-up fee** - will be used once for the **InitRecurring** Transaction
    * **Free trial** - define the period, which the consumer will not pay the subscription price in.
* In tab ```Inventory``` check ```Sold individually``` if you don't want the subscription's quantity to be definable in the shopping cart.

Manage Subscriptions / Orders
------------
* Navigate to ```WooCommerce``` -> ```Subscriptions``` and choose your Subscription
* You can ```Suspend``` or ```Cancel``` a **Subscription** by using the links next to the Subscription's status label or change manually the Status
* When you enter into a **Subscription**, you can preview also the **Related Orders** and modify the **Billing Schedule**
* If you wish to perform a manual re-billing, choose ```Process renewal``` from the ```Subscriptions Actions``` dropdown list on the Right and click the button next to the dropdown.

Perform InitRecurring Refunds
------------
* Navigate to ```WooCommerce``` -> ```Subscriptions``` and choose your Subscription
* Scroll down to the ```Related Orders``` and click on the ```Parent Order```
* Scroll down to the Order Items and click the **Refund** button.
* Define your amount for refund. Have in mind that the refundable amount may be lower than the total order amount, because the **Parent Order** might be related to **Init Recurring** & **Recurring Sale** Transactions. You are only allowed to **refund** the amount of the **Init Recurring** Transaction.
After a **Refund** is processed, the related **Subscription** should be marked as ```Canceled``` and a **Note** should be added to the **Subscription**

Processing Recurring Sale Transaction
------------

* Recurring payments are scheduled and executed by the **WooCommerce Subscription Plugin** and information email should be sent to the merchant and consumer.
* If you wish to perform a manual re-billing, choose ```Process renewal``` from the ```Subscriptions Actions``` dropdown list on the Right and click the button next to the dropdown.

Configuring WordPress Cron
------------
* If you are connected thru SSH, type the following command in the terminal and replace `www-data` with your WebServer User 
```sh
sudo crontab -u www-data -e
```

* Create a new Job - The following Job will call the WordPress Cron Job once per 10 Minutes

```sh
*/10 * * * * cd /path/to/wordpress/root && php -q wp-cron.php
```

This will ensure that the **Subscriptions** will be checked and automation **re-billing** will be processed on time.

---------

The Subscription Module and the functionality of our Plugins are installed on our [WooCommerce Demo Store]. 

Select [Subscriptions Category](https://woocommerce.emerchantpay.com/product-category/subscriptions/) to preview all sample **Subscriptions** defined for testing purposes.

More information about the **Subscription Payments** can be found [here](https://www.emerchantpay.com/shopping-cart-integration/woocommerce)  


***

_Note_: If you have troubles setting up the Subscriptions, get in touch with our [support] team

[WooCommerce Demo Store]: https://woocommerce.emerchantpay.com/

[support]: mailto:tech-support@emerchantpay.net