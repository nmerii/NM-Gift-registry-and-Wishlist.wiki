The titles of the products in the wishlist items table on the single wishlist page are usually clickable. This allows the customer to visit the product page to learn more about the product. To prevent customers from being able to click these titles, use the code below:

```php
/**
 * Remove links from the product titles in the wishlist items table
 */
add_filter( 'post_type_link', 'my_nmgr_remove_product_title_link', 10, 2 );

function my_nmgr_remove_product_title_link( $link, $post ) {
    if ( 'product' === $post->post_type && false !== strpos( wp_get_referer(), nmgr_get_url() ) ) {
        $link = '';
    }
    return $link;
}
```