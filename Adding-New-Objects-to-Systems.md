This page details how to add new objects to existing systems. For instance, it will explain how to add a new type of obj_item, a new variation to obj_node, and so on.

TODO: 
* crafting recipe to a structure
* Relics
* obj_tool
* New Region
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

## Adding a new OBJ_NODE_PARENT
Making the object:
1. Create a sprite to represent the node. It should be named "spr_name_node" and placed in the Sprites/Resources/Nodes folder. If it is a variation on a common type of node it may warrant its own subfolder. There aren't strict requirements for the size of the sprite, but there are a few rules of thumb:
     * The sprite should have a width of 32px
     * The height should be either 32px or 64px
     * if it is a "double-tall" sprite (64px), its collision box _should not extend past the 32px mark._ If it does, there had better be a really good reason
     * The center of the sprite will lie up with the center of the hex it spawns on, so keep that in mind when making the sprite
     * Give it a face!!!
2. Add the node to enum node_types found in the create event of the GUI object obj_NodeController.

Spawning the object:
1. To add a new type of node, you need to know its region(s) and its relative percentage chance of spawning.
2. Navigate to the scr_create_region_node script in the Scripts/Nodes folder.
3. In the switch (_region) section find the case region_list.region for where you want the node to spawn and add the if conditional for your object. For instance, let's say I want to add a 5% chance of a molten rock spawning in the mountain region, and before I start, the case looks like this:
```
case region_list.mountian:
	if((random_number >= 10))	{node_type = node_types.rock;}
	else				{node_type = node_types.tree;}
	break;
```
after adding it, it should look something like this:
```
case region_list.mountian:
	if((random_number >= 10))	{node_type = node_types.rock;}
	else if((random_number >= 5))	{node_type = node_types.rock_molten;}
	else				{node_type = node_types.tree;}
	break;
// Note: this is subject to change via issue #57.
```


4. If this is a new type of node, you will also need to add it to the switch node_type section. This is a pretty straightforward process, and the easiest way is to just copy/paste an existing node type and update its specific instance vars. It looks like this:
```
case node_types.rock:
	var node = instance_create_layer(x + 0, y + 0, "Active", obj_node_parent);
	node.node_health = 2;
	node.spr_to_draw = spr_rock_node;
	node.mask_index = node.spr_to_draw;
	node.tool_to_use = tools.pickaxe;
	node.spawn_resource = item.rock;
	node.base_rate = 10;
	obj_NodeController.nodes_spawned += 1;
	break;
```

## Adding a new Type of OBJ_STRUCTURE_PARENT
1. Create a sprite to represent the structure. It should be named "spr_struct_name" and placed in the Sprites/Structures folder. There aren't strict requirements for the size of the sprite, but there are a few rules of thumb:
     * The sprite should have a width of 32px
     * The height should be either 32px or 64px
     * if it is a "double-tall" sprite (64px), its collision box _should not extend past the 32px mark._ If it does, there had better be a really good reason
     * The center of the sprite will lie up with the center of the hex it spawns on, so keep that in mind when making the sprite
2. Add the name of the structure to the struct enumerator in the create event of the Backstage GUI object obj_structure_menu and update the height of the enumerator
3. In the step event of obj_struct_spawner, add a case to the selected_struct switch statement. It should look something like this:
```
case struct.name:
	active_sprite = spr_struct_name;
	active_object = struct.name;
	required_mats = [item.rock, 10];
	break;
```