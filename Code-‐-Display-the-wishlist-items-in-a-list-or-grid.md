To display all wishlist items in grid mode by default on frontend:

```php
add_action( 'wp', function () {
    if ( function_exists( 'is_nmgr_wishlist' ) && is_nmgr_wishlist() &&
        wc()->session && 'grid' !== wc()->session->get( 'nmgr_items_display_mode' ) ) {
        wc()->session->set( 'nmgr_items_display_mode', 'grid' );
    }
} );
```

To prevent users from toggling the grid mode after it has been set, you can also use css to hide the container.
```css
.nmgr-display-modes {display: none;}
```