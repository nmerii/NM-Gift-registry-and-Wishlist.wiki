The plugin comes with two images sizes, `nmgr_thumbnail` and `nmgr_medium` which are used for the wishlist items in the list and grid views respectively, as shown in the screenshots below.

![list-view-1024x329](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/6c36b441-9ed9-4ab5-a078-c3ee81483471)
<div align="center">List view</div>

![grid-view-1024x409](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/c586c3cc-3b0b-4245-b23e-88cb8bfb30ae)
<div align="center">Grid view</div>

&nbsp;  
If these image sizes don’t match with your theme, or for any other reason you want to change them, it is possible to set a custom size that would be used for the wishlist items. If for example you want to use the default image size woocommerce uses for products, `woocommerce_thumbnail`, you can do this:

```php
add_filter( 'nmgr_item_view_image_size', 'set_nmgr_item_view_image_size' );

function set_nmgr_item_view_image_size() {
    return 'wocoommerce_thumbnail';
}
```

When using the pro version, if you want to set a custom image size when viewing the wishist items in a grid, you can do this:

```php
add_filter( 'nmgr_item_view_image_size', 'set_nmgr_item_view_image_size', 10, 2 );

function set_nmgr_item_view_image_size( $size, $view ) {
    if ( 'grid' === $view->get_display()[ 'mode' ] ) {
        return 'woocommerce_thumbnail';
    }
    return $size;
}
```