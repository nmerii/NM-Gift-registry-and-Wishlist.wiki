
![sort-by-favourite-1024x307](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/052c5ad9-d2b6-4943-b199-1f23e3923118)

It is possible to sort the rows in the tables showed by the plugin by specific columns when they are first displayed, as shown above. For example, to sort the items in the wishlist items table by **favourite** status:

```php
add_filter( 'nmgr_table_default_props', function ( $page, $table ) {
    if ( 'items' === $table->get_id() ) {
        $page[ 'orderby' ] = 'favourite';
        $page[ 'order' ] = 'desc'; // optional
    }
    return $page;
}, 10, 2 );
```

The full keys that can be used to sort the items are:
* `favourite`
* `purchased_quantity`
* `cost`
* `total_cost`
* `title`