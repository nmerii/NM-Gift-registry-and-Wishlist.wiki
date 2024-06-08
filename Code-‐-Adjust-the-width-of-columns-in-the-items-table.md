Sometimes the columns in the items table may be too long or too short for various reasons. The image below shows an example of the cost column too short causing the price to overflow into the next line.

![image-1024x160](https://github.com/nmerii/nm-gift-registry-and-wishlist/assets/171164006/84c00788-06a6-4506-8571-62ae9c514f19)

To solve this, all you need to do is to add some css to adjust the width of the column header. In the case above we add the css below to expand the width of the column and accomodate the long price.

```css
.nmgr-items-table th.nmgr_cost { min-width: 200px; }
```

The **cost** column header is identified with the class `.nmgr_cost`. All the columns have their identifying classes as shown below.
* `nmgr_checkbox`
* `nmgr_thumbnail`
* `nmgr_title`
* `nmgr_cost`
* `nmgr_quantity`
* `nmgr_purchased_quantity`
* `nmgr_favourite`
* `nmgr_total_cost`
* `nmgr_add_to_cart_button`
* `nmgr_action_buttons`

If for example we wanted to target the **product** title column and reduce it’s width to allow other columns to expand, we can use the css below:

```css
.nmgr-items-table th.nmgr_title { width: 200px; }
```

An alternative way to solve the problem is to make the entire content in the table smaller by adjusting the font-size using the css below:
```css
.nmgr-items-table { font-size: .875em; }
```