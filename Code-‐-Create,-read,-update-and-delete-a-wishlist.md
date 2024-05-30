## Create a wishlist
```php
$wishlist = new NMGR_Wishlist();
$wishlist->set_title('My wedding list');
$wishlist->set_first_name('John');
$wishlist->set_last_name('Mark');
$wishlist->save();
```
Settting the properties of the new wishlist is completely optional. If any properties are not set, the default properties set by the plugin would be used. The save method must be called at the end for the wishlist to be registered in the datatabase.

&nbsp;
## Read a wishlist
To get the details of a wishlist with id 7:

```php
$wishlist = nmgr_get_wishlist(7);

if($wishlist) {
  $title = $wishlist->get_title();
  $first_name = $wishlist->get_first_name();
  $items_in_wishlist = $wishlist->get_items();
  $shipping_address = $wishlist->get_shipping_address();
  // and much more
}
```

&nbsp;
## Update a wishlist
To update the title and email of a wishlist with id 7:

```php
$wishlist = nmgr_get_wishlist(7);

// If necessary, check if the wishlist exists before updating it
if($wishlist) {
  $wishlist->set_title('My new title');
  $wishlist->set_email('email@emailcom');
  $wishlist->save();
}
```

&nbsp;
## Delete a wishlist
To delete a wishlist with id 7.

```php
$wishlist = nmgr_get_wishlist(7);

if($wishlist) {
  // To trash the wishlist use this
  $wishlist->delete();

  // To force delete the wishlist without moving it to the trash, use this instead
  //$wishlist->delete(true);
}
```

