![wishlist-images-300x204](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/071bc5bb-0dff-47be-a861-b6a452d84d1b)

```php
/**
 * Set a default images for the wishlist when the wishlist is created
 * In this case, 7 is the id of the foreground image and 21 for the background image.
 */
add_filter( 'nmgr_default_data', function ( $data ) {
	$data[ '_thumbnail_id' ] = 7;
	$data[ '_background_image_id' ] = 21;
	return $data;
} );

```