This page details how to add new objects to existing systems. For instance, it will explain how to add a new type of obj_item, a new variation to obj_node, and so on. These are in no particular order, and you can jump around as needed.

* [Adding a new OBJ_ITEM](https://github.com/Berea-CS-Courses/capstone-project-EzraSkwarka/wiki/Adding-New-Objects-to-Systems#adding-a-new-obj_item)
* [Adding a new OBJ_NODE_PARENT](https://github.com/Berea-CS-Courses/capstone-project-EzraSkwarka/wiki/Adding-New-Objects-to-Systems#adding-a-new-obj_node_parent)
* [Adding a new Type of OBJ_STRUCTURE_PARENT](https://github.com/Berea-CS-Courses/capstone-project-EzraSkwarka/wiki/Adding-New-Objects-to-Systems#adding-a-new-type-of-obj_structure_parent)
* [Adding a new OBJ_CRAFTING_BUTTON](https://github.com/Berea-CS-Courses/capstone-project-EzraSkwarka/wiki/Adding-New-Objects-to-Systems#adding-a-new-obj_crafting_button)
* [Adding a New Minor Relic](https://github.com/Berea-CS-Courses/capstone-project-EzraSkwarka/wiki/Adding-New-Objects-to-Systems#adding-a-new-minor-relic)

TODO: 
- obj_tool
- New Region
- obj_enemy (once implemented)


## Adding a new OBJ_ITEM
1.  Add the name of the new item object to the item enumerator found in the create event of the backstage GUI object obj_inventory. Don't forget to update the value of height.
2. Add the 32x32px sprite to spr_inventory_items and the 16x16px version to spr_inventory_items_small.Both of these can be found in sprites/GUI (for some reason?). The slot to add the sprites to corresponds with the item's value in the enumerator, counting left to right, top to bottom, starting at zero.
3. You will also need to add the proper name of the item to the 'name_array' in obj_inventory. if it is a special case where its enum value does not match its index in the name_array (like how renown is -2 in the enum), you will need to add an exception to the scr_mat_array_to_text script to account for that.
4. Once you've filled in the info, you can refer to it in code using instance_create functions. You will need to set the new instances item_num, x_frame, and y_frame variables. This will look roughly like this:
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
#### Making the object:
1. Create a sprite to represent the node. It should be named "spr_name_node" and placed in the Sprites/Resources/Nodes folder. If it is a variation on a common type of node it may warrant its own subfolder. There aren't strict requirements for the size of the sprite, but there are a few rules of thumb:
     - The sprite should have a width of 32px
     - The height should be either 32px or 64px
     - if it is a "double-tall" sprite (64px), its collision box _should not extend past the 32px mark._ If it does, there had better be a really good reason
     - The center of the sprite will lie up with the center of the hex it spawns on, so keep that in mind when making the sprite
     - Give it a face!!!
2. Add the node to enum node_types found in the create event of the GUI object obj_NodeController.

#### Spawning the object:
1. To add a new type of node, you need to know its region(s) and its relative percentage chance of spawning.
2. Navigate to the scr_create_region_node script in the Scripts/Nodes folder.
3. In the switch (_region) section find the case region_list.region for where you want the node to spawn and add it to the appropriate rarity tier. For instance, let's say I want to add an uncommon chance of an iron rock spawning in the mountain region, and before I start, the case looks like this:
```
case region_list.mountian:
	common = [node_types.rock];
	uncommon = [];
	rare = [node_types.tree];
	ultrarare = [];
	break;
```
after adding it, it should look something like this:
```
case region_list.mountian:
	common = [node_types.rock];
	uncommon = [node_types.rock_iron];
	rare = [node_types.tree];
	ultrarare = [];	
	break;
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
     - The sprite should have a width of 32px
     - The height should be either 32px or 64px
     - if it is a "double-tall" sprite (64px), its collision box _should not extend past the 32px mark._ If it does, there had better be a really good reason
     - The center of the sprite will lie up with the center of the hex it spawns on, so keep that in mind when making the sprite
2. Add the name of the structure to the struct enumerator in the create event of the Backstage GUI object obj_structure_menu and update the height of the enumerator
3. In the step event of obj_struct_spawner, add a case to the selected_struct switch statement. It should look something like this:
```
case struct.name:
	active_sprite = spr_struct_name;
	active_object = struct.name;
	required_mats = [item.rock, 10];
	break;
```
4. Go to the scr_create_struct script, and add a new case to the struct_type switch statement.  The case should reference the position in the struct enumerator and you will need to set the draw_spr and draw_menu functions. It should look like this:
```
switch struct_type {
	case struct.name:
		draw_spr = spr_struct_name;
		draw_menu = menu_type.name;
		break;
```
## Adding a new OBJ_CRAFTING_BUTTON
#### Building the Menu
1. Ultimately what you need to do is create a new case under the menu_to_draw switch statement in the Draw GUI event of obj_MenuBuilder. Once you've done that you'll be able to follow the instructions for adding to an existing structure menu below.
2. To add a new case first you need to add the name of the structure to the menu_type enumerator in the create event of obj_MenuBuilder. Assuming you implemented the structure correctly, you won't have to specify the menu type to draw as it will pull that information from the structure object.
3. The code for a new structure crafting menu should look something like this:
```
switch (menu_to_draw) {
	case menu_type.name:
		if !(menu_drawn) {
			var _button_count = n //where n is the number of buttons
			var _width = 250; // width of a button
			var _height = 25; // height of a button
			var _h_space = 5; // space between buttons
			var _i = 0 //used to track the y-align of buttons
			// Background
			var _background = scr_static_background_button(spr_brown_button_base, (screen_width / 2) - (.6 * _width), 70,
									(1.2 * _width), (_button_count * (_height + _h_space) + 150))
				ds_list_add(button_ref_list, _background)
				
			// Button Code
			//3x Rock -> 1x Shiny rock, 60 tics
			level_up_button = scr_create_crafting_button(screen_width/2 -  _width/2, 100 + (_height + _h_space) * _i, _width, _height, 
					"Level up!", [item.shiny_rock, floor(power(1.1, scr_get_mouse_level()))], ["Level up", ""], x_base, y_base,
					struct_refrence, 60);
					_i++; // so the next button will be lower
				ds_list_add(button_ref_list, level_up_button) //to keep track of the button so I can be killed later
		menu_drawn = true;
		}
		
		//If you have dynamic buttons
		level_up_button.input = [item.shiny_rock, floor(power(1.1, scr_get_mouse_level()))];

		
		break;
```

#### Adding the Buttons
1. Go to the appropriate section of the menu_to_draw switch statement in the Draw GUI event of the Structures object obj_MenuBuilder.
2. Regardless of which of the types of crafting buttons the new button is some things will stay the same. First, you will call the scr_create_crafting_button script. The draw_x, draw_y, button_width, button_height, text, struct_refrence, and time variables will be the same regardless of which type of button you created. Remember that the time variable is measured in tics not seconds, so if you want a recipe to take a full second it will need to have a time of 60 tics. Make sure that you nest this call underneath the if !(menu_drawn) conditional.
3. This step will vary depending on the type of button you are creating. Currently, the three types of buttons are standard crafting recipe, level up button, and renown consuming button. Almost every structure should have a special case level up button, and any renown consuming buttons will persist between runs and affect relics either minor or major.
     - If the recipe is for a standard crafting recipe, that is to say, it intakes an array of inventory materials and outputs an array of obj_items, then its input array needs to be structured as an array of pairs where the first element is the item to consume and its corresponding next element is the amount to consume, i.e. [item.rock, 3, item.wood, 1]. The same principle applies to the output array.
     - If the recipe is for the level up function of the structure, the input array can be set up effectively the same way as for a standard crafting recipe. However the output array needs to be structured where the first element is the string "Level up"  exactly and the second element is a non-empty string. The content of the second element doesn't matter so long as it is non-empty. However the most important part when making the level up button is making sure that you assign the script to the level_up_button instance variable of obj_MenuBuilder. This is because the level-up function has a dynamic input instead of static one, so its input will need to be recalculated each step. To accomplish this, outside of the "if !(menu_drawn)" conditional make sure to include the line "level_up_button.input = [item.shiny_rock, floor(power(1.1, struct_refrence.structure_level))];" infrastructure only to have a level up button, this is the example given above.
 - - If the recipe is a renown consuming button, the input array should be "[item.renown_ref, floor(power(1.1, obj_relics_menu.relic_level))]",  and the output array should be "["Renown", minor_relics.relic_name]". The relic level should of course be the current level of the relic you're looking to upgrade, and the relic name is the name of the relic on the minor_relics enumerated list (you can find the enumerated list in the obj_relics_menu create event). Feel free to change the scaling rate for the input array if you find that 1.1 is too high of a power, but the first element of the output array needs to be exactly the string "Relic." Technically, these recipes also have a dynamic input and should be updated every step, but I haven't implemented that yet,  that issue is being tracked in issue #59. If a structure had only a single renown button, it would look like this:

```
if !(menu_drawn) {
	var _width = 250;
	var _height = 25;
	var _h_space = 5;
	//Renown -> Pick Power, 600 tics
	scr_create_crafting_button(screen_width/2 -  _width/2, 100 + (_height + _h_space) * 0, _width, _height, 
					"Strengthen Pickaxe", [item.renown_ref, floor(power(1.1, obj_relics_menu.pick_power))], ["Renown", minor_relics.pick_power], x_base, y_base,
					struct_refrence, 600);
}
menu_drawn = true;
break;
```

## Adding a New Minor Relic
This process is a bit more complicated than anything covered on this page yet. Setting up the tracking information for minor Alex is a straightforward and simple process, however, implementing their effects correctly is going to vary wildly depending on these specific relic types you're trying to implement so covering how to implement it is not really something that tutorial can be written for.
1. There's currently not a process for implementing any visual aspects to the relics. That is currently being tracked with issue #60 and once and when I did I will update this section accordingly.
2. Add the name of the minor relic to the minor relics enumerator found in the create event of the Backstage GUI Object obj_relics_menu. Update the height variable.
3. Create any specific tracking variables you will need for that minor relic in the same event below the enumerator and make sure to label that section with a comment so that it will be easier to navigate in the future. 
4. Once you've done that, you just go in and create a way for the player to obtain this minor relic, I imagine the most common way we'll be by creating a crafting button in the points shop structure. And then going throughout the codebase and using its tracking variable in places where its calculation would be important. For instance, using the pick_power relic, I have a pick_power tracking variable that is used in the node left-click script to increase the amount of health subtracted from each node on each click.