![wishlist-images-300x204](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/071bc5bb-0dff-47be-a861-b6a452d84d1b)

```php
/**
 * Set a default images for the wishlist when the wishlist is created
 * In this case, 7 is the id of the foreground image we want to set, and
 * 21 is the id of the background image.
 * These ids can vary based on the user.
 */
function my_nmgr_set_default_wishlist_image_ids( $data, $object ) {
    if ( is_a( $object, 'NMGR_Wishlist' ) ) {
        /**
         * You can access the current user here using wp_get_current_user()
         * and extract information about him that you can use to set his wishlist images.
         */
        $data[ 'thumbnail_id' ] = 7;
        $data[ 'background_image_id' ] = 21;
    }
    return $data;
}
add_filter( 'nmgr_default_data', 'my_nmgr_set_default_wishlist_image_ids', 10, 2 );
```