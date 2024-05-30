A key aspect of how the plugin works particularly when used as a gift registry is in marking wishlist items as purchased.

Firstly, the purchased quantity column on the wishlist items table has to be visible for the plugin to tell that the administrator wants purchases to be registered for the wishlist items.

![purchased-qty](https://github.com/nmerii/NM-Gift-registry-and-Wishlist/assets/171164006/856604a6-412b-419a-a872-549b45726ee2)

Secondly, item purchases are only registered after the order has been paid for. This means that after an order containing a wishlist item has been created at checkout, the wishlist item purchase status would still be zero until the order has been set as paid in the WooCommerce order page in the WordPress backend. This is typically when the status of the order is updated to `processing` or `completed`.

Once the order has been paid for, the plugin would start tracking the quantity of the wishlist item in the order, updating it when necessary such as when the order status changes or there is a refund.

The plugin updates the purchased quantity of the wishlist item only at specific order statuses which correspond to the item being purchased or refunded. The status of the order must be in, or updated to, any of these statuses for the wishlist item purchased quantity to be updated. (Table 1 below shows these statuses). Changing the item quantity during a manual refund, or deleting the manual refund, are two actions which would also result in the item purchased quantity being updated regardless of the order status as long as it is not a payment cancelled status. (Table 2 below shows these actions).

The third and final thing to know about how purchases are recorded is that the plugin only tracks the quantity of the wishlist item present in the paid order. It does not track the price paid for the item or any other detail about it. This means that the price may change for example, or be set to zero, as is the case when the order is fully refunded, but as long as there is a valid quantity for the wishlist item in the order, say one, this would still be recorded as a purchase.

Essentially, wishlist item purchased quantities are tracked in a similar way to how WooCommerce tracks the stock levels of products in the order. So generally, if the stock level of a product (for products which have managed stock) which is also a wishlist item reduces in the order, the wishlist item is marked as purchased and its purchased quantity is increased. If the stock level increases, the wishlist item’s purchased quantity decreases and the action is treated as a refund of the reduced quantity of the wishlist item. It doesn’t mean that wishlist items are tracked with the stock levels of products. They are tracked independently by the plugin and their tracking manner can be modified using action and filter hooks. However the tracking manner works similar to how WooCommerce tracks product stock levels in an order depending on the change in order status or the execution of other actions on the order screen.




