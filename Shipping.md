Some of the shipping settings of the plugin are described below.

## Calculate shipping separately for wishlist items
By default, wishlist items are treated as normal items in the cart and shipping is calculated for them together with the other items using the address of the person buying the items if provided. This setting allows the cart to be split into various packages and puts the wishlist items into separate packages thus allowing shipping to be calculated for them based on the shipping address of the wishlist’s owner.

![calculate-shipping](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/02297cdb-144d-4a06-9e5f-1f8774d73391)
&nbsp;  
&nbsp;  
## Select shipping methods for wishlist items
The plugin also allows you to set the shipping methods that should only be available for wishlist items. As usual the cart treats wishlist items the same a normal items so it makes the same shipping methods available to all of them. If however you want the wishlist items in the cart to have separate shipping methods you would select the shipping methods here. The shipping methods not selected would be excluded from the frontend and only those selected would be available for selection for the wishlist items in the frontend.

For example, if you want all wishlist items in the cart to be free shipping, you should select only free shipping from the options. This would prevent the person buying the wishlist items from being charged shipping costs for them.

Note that the shipping methods available here are those which have been registered in the admin area for woocommerce. So out of the box, the plugin would typically show the default woocommerce shipping methods such as free shipping, local pickup and flat rate. If any plugins have registered additional shipping methods in the admin area, they would also be shown. Some shipping methods, however, may be added dynamically much later in the order process and since the plugin cannot tell what these are, they would not be shown here.

![shipping-methods](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/2e7df1ae-2ea4-4c3b-9344-bac8addd3383)

Another thing to be sure of is that apart from being registered in the woocommerce admin area, any shipping methods selected should also be activated or enabled for it to actually work. So for example, if you want customers to be able to select only local pickup and free shipping for wishlist items in the frontend, these methods should also be enabled in the woocommerce admin area as shown in the screenshot below.

![shipping-zones](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/9a26240e-47fc-4f65-a4e4-c93b9076062c)
&nbsp;  
&nbsp;  
## Ship items to the wishlist’s owner’s address
The plugin offers the ability to ship all cart items to the wishlist’s owner’s address. If this setting is enabled, the main shipping address on the cart and checkout pages and for the order would be set to the wishlist’s owners address. These means that if there are non-wishlist items in the cart, they would also be shipped to the wishlist’s owner’s address. When this setting is checked, the purchaser of the items would not be able to change the shipping address on the cart or checkout pages.

> Note that it is also possible to ship wishlist items to the wishlist’s owner’s address without necessarily setting the main shipping address to that of the wishlist owner. Simply check the setting that allows you to calculate shipping for wishlist items separate from normal items. In a situation where the store manager wants guests to be able to buy items for themselves which ship to their own address, and in the same cart buy items for the wishlist owner, which ship to the wishlist’s owner’s address, this is what should be done.

![ship-to-wishlist-address](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/0f619ae1-7008-4b0f-8fd7-65fce2da7da5)
&nbsp;  
&nbsp;  
## Hide wishlist’s owner’s shipping address fields
Sometimes store manages want privacy for wishlist owners. You don’t necessary want to display the full details of the wishlist’s owner’s shipping address on the frontend. The visibility of every single shipping address field of the wishlist owner can be toggled using the plugin. This allows the store manager to display the wishlist’s owner’s shipping address the way he wants on the frontend, or even hide it completely.

Note that this only applies to the frontend, for easy management of orders, the wishlist’s owner’s address field is not hidden in the backend.

![hide-wishlist-address](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/ebdc3702-3abf-415f-bacb-ea4d838b821c)
&nbsp;  
&nbsp;  
## Replace wishlist’s owner’s shipping address fields
Instead of hiding all or parts of the wishlist’s owner’s address fields on the frontend, the plugin allows the store owner to completely replace the text generated for these fields with something customized and bespoke. It makes available to other information from the wishlist’s owner’s profile for use in generating the custom shipping address text that would be displayed to the guests buying for the wishlist on the frontend.

![replace-wishlist-address](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/31440105-bc13-4141-8649-142dcb14015a)
&nbsp;  
&nbsp;  
&nbsp;  
> Note on plugin conflicts:
>
> The shipping module of the plugin is one of the complex aspects of the plugin. As such in some rare cases there may be conflicts with other plugins that modify woocommerce’s shipping functionality. You may need to watch out for this especially when activating the pro version for the first time. However the ability to toggle different shipping settings in the plugin is designed to minimise this.




