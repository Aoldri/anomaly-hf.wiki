# Introductions
Assumptions:
- You have an object you want to add
- You are only interested in decorative props

Major parts:
- The actual object
  - The model itself (as an `.ogf` file)
  - The textures for it (`.dds` and `.thm` metadata). Objects using the STALKER textures will not need to re-add those textures since they're already in the `.db` files
	- Note: these textures can be overridden when you use texture mods (duh)
  - Dimensions and origins of bounding box
- The item
  - The icon for it (as an index into an image)
  - Properties like price, weight, name, description

# Prerequisite Software and Stuff:
- Unpacked gamedata
- [AXRToolset](https://github.com/revolucas/AXRToolset)
- [Blender](https://www.blender.org/) with [PavelBlend](https://github.com/PavelBlend/blender-xray/releases)
- [GIMP](https://www.gimp.org/)

You can choose to use other tools, but your experience may vary.

I am also using the Blender 27x Keymap, if only because I am used to it. As such, hotkeys mentioned in the guide may differ from the usual Blender keybinds.

# 1. Preparing the Object
Note: If you already have an `.ogf` and `.dds` file ready to go, you can skip to Step 2, but I recommend reading through Step 1 first to cover everything required - [Measure Bounding Box](#1ciii-measure-bounding-box) in particular.

## 1.a. Model Textures
These must be converted to the `.dds` format (I use GIMP for this). Materials are defined on a texture-by-texture basis through `.thm` files. These can be modified using the THM viewer in the AXRToolset.

These files should be placed in the `textures/` folder (can be put into subfolders within, personal choice). Keep this path in mind for the next part.

## 1.b. Model
If you haven't already, you need your object in the .ogf format. This can be done using Blender with the [Pavelblend addon](https://github.com/PavelBlend/blender-xray/releases). You'll need to unpack the game's textures and link it to the Pavelblend addon so that the addon can link textures to materials in the object.

Your object should be positioned at the world origin, and oriented towards the negative Y direction. In-game, the object will be placed with respect to a surface aligned to the X-Y plane (in Blender). When placed on angled surfaces (e.g. walls), the face towards the negative Y direction will point towards the ground.

<p align="center">
  <img src="https://user-images.githubusercontent.com/34401249/222984304-01b0f808-ba01-4a89-90ca-fbbd6d4de5c7.png" />
  <img src="https://user-images.githubusercontent.com/34401249/222984618-356aade7-91c6-4f0b-9b4b-d302007dd936.png" />
</p>

Textures are referenced via the File Name in Properties dropdown when in the Shader Editor. This will require you to to load the .dds file in the textures path in `Preferences` when exporting the ogf. Alternatively, you could export the model and define the texture path using the OGF editor by [Mortany](https://github.com/mortany/OGF-tool/releases/latest) or [Valerok](https://github.com/VaIeroK/OGF-tool/releases/latest) (be warned that I’ve heard of issues with Valerok’s version, so YMMV).

<p align="center">
  <img src="https://user-images.githubusercontent.com/34401249/222988939-1648c6f3-87e9-43ad-b290-8fd65c7d87c7.png" />
</p>

Shaders can be specified in the X-Ray Engine: Material section in the Material Properties. It is easier to take reference from other objects in the game. For us, we'll assign them as such:
- Shader: `models\model`
- Compile: `default`
- Material: `default_object`

<p align="center">
  <img src="https://user-images.githubusercontent.com/34401249/222988993-4c3d6d37-33f6-4837-94d7-5f9338bb3292.png" />
</p>

## 1.c. Skeleton
This determines how the object is animated and its collision. For this tutorial, we'll assume the object is stationary (i.e. has no animations).

If you have an existing armature, it's probably better to remove it to simplify the collision boxes.
### 1.c.i. Creation
1. Create an armature, give it a name (e.g. item_boar_leg.ogf)		
2. Move the origin of the armature to the center of the world (Alt-G).
   - It's easier to see the armature if you make it 'In Front' and display as `Wire` in `Object Properties > Viewport Display`.
3. In edit mode, select the bone, name it `link`, and position it at the center.
   - If you're modifying an existing armature, parent bones to the link bone so that they are connected.
4. Then parent the object mesh to the skeleton object.
5. Add the `Armature` modifier to the mesh, and set the `Object` field as the armature.
6. In `Object Data` properties, add a vertex group called `link`.
7. In edit mode, select all of the vertices and assign them to the vertex group `link`.
   - Probably skip if you have an existing armature.

### 1.c.ii. Creating Collisions
As stated before, the bones of the armature determines the collision boxes of the object.

1. In pose mode, select each bone and, in the Bone Properties tab and looking at X-Ray Engine: Bone section, select what shape type you want for collision (e.g. Box) and then finetune it by clicking Edit Shape.
2. In object mode, transform the box to fit your object, then click Apply Shape.
3. Increase the Mass to something large (e.g. 1000) so that it doesn't move around when pushed

If you don’t want the actor to collide with the object and instead want to allow them to pass through it freely, tick `No Physics`.
### 1.c.iii. Measure Bounding Box
This will be used to determine the size and position of the box used during the object's placement. You will want this to be accurate to the collision box you created above.

If you used a single bone in the armature, the bounding box will be the same shape you used in [Creating Collisions](#1cii-creating-collisions) above. If you originally used a different shape other than 'box' then, just for the purposes of creating this bounding box, set it to 'box' and click 'Fit to Shape'.

If you have multiple bones responsible for collisions, making a single box representative of all the different collision shapes is difficult to keep accurate. One compromise is to use the entire object with the method above, by duplicating your object and going back to use a single bone to repeat the above method. This has the advantage of making sure the object isn't obscured during placement, but isn't true to the actual collision boxes.

Further refinement can be done by transforming the box itself.

Once you're happy with the bounding box, you will need to note down the dimensions of the bounding box (width, depth, and height), and its center point (x,y,z).
Press 'N' to open a panel, navigate to the 'Item' tab, record its measurements as so:
- Location (x, y, z)
  - This will correspond to the origin point of the bounding box. Note that Y is the upwards axis in X-Ray, while Z is the upwards axis in Blender so you will need to swap them around
  - e.g. (0.1, 0.2, 0.3) in Blender -> 0.1, 0.3, 0.2 for X-Ray
- Dimensions (X, Y, Z)
  - X: width
  - Y: length
  - Z: height

### 1.c.iv. Final Steps

1. Select the armature
2. In Object Properties tab, tick `Object` in `X-Ray Engine: Object`
3. Tick `HQ Export`.
4. Set Type to `Dynamic`
5. Finally, export the armature as `.ogf` by selecting the object and navigating to `File > Export > X-Ray Game Object`

<p align="center">
  <img src="https://user-images.githubusercontent.com/34401249/222989532-81ae506a-e671-4442-8b45-bf971c2ec163.png" />
  <img src="https://user-images.githubusercontent.com/34401249/222989911-6a18ee60-7209-4ac2-b349-6cea7dedf2ba.png" />
  <img src="https://user-images.githubusercontent.com/34401249/222989933-c6930d63-1186-4ed6-96a3-4c6ee4d3b7ee.png" />
</p>

The ogf should be placed in `meshes/dynamics` folder, but it's personal choice (remember this path).

## 1.d. Icon Texture
_A better explanation is in [the Modding Book](https://igigog.github.io/anomaly-modding-book/configs/inventory_icons.html)._

You'll want to render the object for the icon texture, which is used in inventories. So illuminate your object with lights, reposition the camera for a flattering angle and render with a transparent background (Render Properties > Film > Transparent).

Take your new render, scale it down to fit the size of icons and export it as dds. It is good practice to have the textures in powers of 2 (e.g. 128x128, 256x256). Each cell in an inventory is 50x50, so scale the render to fit as many cells as you want (e.g. a 3x2 icon would take up 150x100). This icon texture should be placed in textures\ui.

Make sure that it is exported without compression, otherwise it'll look terrible.

The origin of the cell coordinates are at the top left, so keep the coordinates in mind for the next part.

# 2. Using Hideout Furniture
This is done through `.ltx` config files.\
Create an `.ltx` file and place it in `configs/items/items` and prefix it with `items_hf_`

There are two sections you need: the item itself, and the physical object. This tutorial will only cover the 'Hideout Furniture'-relevant fields, as the other ones are self-explanatory.

Fields (Item):
- `visual`: the ogf that is used when it is placed or dropped
- `placeable_type`: specific type of object
  - Set as `prop`
- `placeable_section`: reference to the physical object's section

Fields (Physical Object):
- `visual`: the ogf that is used when it is placed or dropped
- `placeable_type`: specific type of object
- `base_rotation`: initial rotation of the object prior to placing
  - Useful if you don't want to export the object again or are using model from the game files
- `script_binding`: class for handling the physical object
  - keep as `bind_prop_furniture.init`
- `item_section`: reference to the item's section
- `bounding_box_size`: dimensions of the bounding box in order: width, length, height
  - Use the 'Dimension' measured in [1.c. Measure Bounding Box](#1ciii-measure-bounding-box)
- `bounding_box_origin`: coordinates of the bounding box's origin
  - Use the `Location` measured in [1.c. Measure Bounding Box](#1ciii-measure-bounding-box)

# 3. Adding crafting recipes
This is easily done by DLTX-ing the [`configs/items/settings/craft.ltx`](https://github.com/Tosox/STALKER-Anomaly-gamedata/blob/v1.5.2/gamedata/configs/items/settings/craft.ltx) file.
This file also contains a brief explanation.

Example:
```ini
![2]
x_device_metal_torch = 1, recipe_basic_0, lead_box,1,device_flashlight,1,prt_i_capacitors,2,prt_i_scrap,2
```

# 4. Adding items to traders
Items can be easily added through HF's system, which uses the widely used `trader_autoinject.script`.

Create a `trade_<unique name>.ltx` file and place it in `configs/items/settings/hideout_furniture/trade`. Then populate the following fields:

| Field | Description |
| --- | --- |
| `items` | List of items
| `factions` | List of factions |
| `min_supply_level` | Minimum supply level for traders to sell the item(s) |
| `amount` | Amount of each item to be sold |

Example:
```ini
[nomad_lights_lamp]
items = device_gas_lamp
factions = bandit, greh, stalker, isg, renegade
min_supply_level = 1
amount = 1
```