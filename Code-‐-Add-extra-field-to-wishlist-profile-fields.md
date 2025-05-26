To add extra fields to the wishlist profile fields, you can use this example which adds a phone field to the wishlist profile form.

**STEP 1:** Add the phone field to the wishlist profile form

```php
/**
 * Add the phone field to the array of fields for the plugin
 */
add_filter( 'nmgr_fields', function ( $fields, $args ) {
	$fields[ 'phone' ] = array(
		'type' => 'text',
		'label' => 'Phone',
		'placeholder' => 'Phone',
		'required' => true, // Remove this or set it to false if the field is not required
		'fieldset' => 'profile', // This makes the field appear among the profile fields
		'value' => get_post_meta( $args[ 'wishlist' ]->get_id(), 'phone', true ),
		'priority' => 55, // Place the phone field above the email field
		'show_in_settings' => false, // Do not show fields in plugin settings in admin backend.
		'show_in_email' => true, // Show field in emails when wishlist details is shown
	);

	return $fields;
}, 10, 2 );
```

**STEP 2:** Save the phone field

```php
/**
 * Save the phone field
 */
add_action( 'save_post_nm_gift_registry', function ( $post_id ) {
	if ( !empty( $_POST[ 'phone' ] ) ) {
		update_post_meta( $post_id, 'phone', $_POST[ 'phone' ] );
	}
} );
```