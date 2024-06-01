This section hopefully explains how to add objects that automatically spawn in the world.
Assumptions:
- You have this addon loaded (duh)
- You have some object you want to spawn

Data about the objects must be recorded and placed into an LTX file for the game to place them accordingly. Such metadata includes type of object (section), position, level vertex id, game vertex id, and rotation.

To record this information, tick on the checkbox in MCM for `Record Placed Objects in LTX`. Opening the game in **Debug Mode** and placing objects will prompt a textbox for the name of the entry. You can leave this empty instead, and the date and time will be used as the name instead.
Note that spaces are removed in the final name.

This data will be saved in `cache_dbg.ltx` in `configs/`.

Example:
```ini
[debug-map-light]
gvid     = 5303
lvid     = 317
object   = placeable_light_altar
position = -0.082543209195137, -0.031162247061729, 3.4157280921936
rotation = 0, -0.074644736945629, -0
```

To add these objects to the world, move these sections to a new `.ltx` file, prefixed with `mod_spawns_`, in `configs/plugins/world_objects/`.