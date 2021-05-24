This page details how to add new objects to existing systems. For instance, it will explain how to add a new type of obj_item, a new variation to obj_node, and so on.

TODO: 
* obj_item
* obj_parent_node
* obj_structure
* Relics
* obj_tool
* obj_enemy (once implemented)


## Adding a new OBJ_ITEM
1.  Add the name of the new item object to the item enumerator found in the create event of the backstage GUI object obj_inventory. Don't forget to update the value of height.
2. Add the 32x32px sprite to spr_inventory_items and the 16x16px version to spr_inventory_items_small.Both of these can be found in sprites/GUI (for some reason?). The slot to add the sprites to corresponds to the item's value in the enumerator, counting left to right, top to bottom, starting at zero.
3. Once you've filled in the info, you can refer to it in code using instance_create functions. You will need to set the new instances item_num, x_frame, and y_frame variables. This will look roughly like this:
```
var inst = instance_create_layer(x, y, "Active", obj_item);
with (inst) {
	item_num = resource_mat_number_to_spawn;
	x_frame = item_num mod (spr_width/cell_size);
	y_frame = item_num div (spr_width/cell_size);
}
// Note:spr_width and cell_size are controlled by obj_item
```

