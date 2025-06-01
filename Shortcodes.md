> Note that Blocks are available for all shortcodes and should be used if using the wordpress block editor.

Below are the available plugin shortcodes:

* `[nmgr_wishlist]`
* `[nmgr_archive]`
* `[nmgr_search]`
* `[nmgr_search_form]`
* `[nmgr_search_results]`
* `[nmgr_add_to_wishlist]`
* `[nmgr_cart]`
  
&nbsp;  
## [nmgr_wishlist]
`[nmgr_wishlist id=1 type=gift-registry]`

Displays specific content for a wishlist such as profile information, items, images and share links and allows users to add the wishlist items to the cart.

Attributes accepted:
* **id:** The id of the wishlist. If left blank the plugin attempts to get the id from the global wishlist variable, post object, or database.
* **type:** The type of wishlist. Values are "gift-registry" or "wishlist". The default is "gift-registry".

&nbsp;  
## [nmgr_archive]
`[nmgr_archive show_header=true show_title=true show_results_count=true title='']`

Displays the wishlist archive page showing all the published wishlists.

Attributes accepted:
* **show_header:** Whether to show the header above the archive results. The header includes the archive title such as `Wishlists` and the results count with page number such as `2 results found - page 2`. The value should be _true_ or _false_. Default is _true_.
* **show_title:** Whether to show the archive title in the header. The value should be _true_ or _false_. Default is _true_.
* **show_results_count:** Whether to show the number of results found and the page number in the header. The value should be _true_ or _false_. Default is _true_.
* **title:** Set a custom title for the archive results. Uses default archive title if none is set.

&nbsp;  
## [nmgr_add_to_wishlist]
`[nmgr_add_to_wishlist id=2 type=wishlist]`

Displays the button for adding a product to the user’s wishlist.

Attributes accepted:
* **id:** The product id. If left blank the plugin attempts to get the id from the global product variable or post object.
* **type:** The type of wishlist ot add the product to. Options are “gift-registry” or “wishlist”. If left blank, the plugin adds the product to the gift registry by default.

&nbsp;  
## [nmgr_cart]
`[nmgr_cart type=gift-registry]`

Displays the wishlist icon showing how many items are in the wishlist.

Attributes accepted:
* **type:** The type of wishlist ot add the product to. Options are “gift-registry” or “wishlist”. Default is "gift-registry".

&nbsp;  
## [nmgr_search]
## [nmgr_search_form]
## [nmgr_search_results]
See [searching wishlists](https://github.com/nmerii/nm-gift-registry-and-wishlist/wiki/Searching-wishlists).