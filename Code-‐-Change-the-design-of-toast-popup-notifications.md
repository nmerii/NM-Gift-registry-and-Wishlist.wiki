In some situations the plugin displays toast notices such as the below.

![notices](https://github.com/user-attachments/assets/9ce1daf0-c6fc-4001-8b0c-11ea29221fae)

You can change the design of these notices to match you site design. 

To do so first add the code below to keep the notices visible, as they fade away after a few seconds by default.

```php
add_filter( 'nmgr_toast_options', function ( $options ) {
	$options[ 'autohide' ] = false;
	return $options;
} );
```

Next activate one of the notices on the page, either by clicking a button or performing an action.

When the notice is shown you can then use the browser's developer tools to target its html and change its design. An example of the code you could add to do this is shown below:

```php
add_action( 'wp_head', function () {
	?>
	<style>
		.nmgr-notice.success {
			background-color: purple !important;
			color: orange;
			border-radius: 0;
			border-left: 3px solid yellow;
		}
	</style>
	<?php
} );
```
This code transforms the success notice above to look like this:

![success](https://github.com/user-attachments/assets/8e00336e-61be-426a-bfcf-3ffed00a282d)

When you have finished styling the notices you can remove the first code you added above to keep them visible as it is no longer needed.