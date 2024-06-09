Sometimes your products have custom fields that do not get displayed in the wishlist items table when the products are shown. In order to display these custom fields so that your customers can see them, you need to add a little code.

The example below shows how to add a product custom field below the title of the items in the table. The custom fields can however be added anywhere on the table you want, with the right action hook.

```php
/**
 * Show a product custom field below the product title in the
 * wishlist items table
 *
 * @param \NMGR\Tables\ItemsTable $table The table object
 */
add_action( 'nmgr_item_title_end', function ( $table ) {
	// Get the current item in the table
	$item = $table->get_row_object();

	// Get the item's product
	$product = $item->get_product();

	// Get the custom field from the product
	// For simplicity, let's just assume here that it is the product price
	$custom_field = $product->get_price();

	// Display display the custom field
	echo '<div>' . __( 'Custom field - price: ' ) . esc_html( $custom_field ) . '</div>';
} );
```