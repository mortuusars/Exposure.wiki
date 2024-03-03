# Attachments

### Custom Films 🎞️

You can customize film by setting two properties in film item's NBT tag: `FrameSize` and `FrameCount`.

- `FrameSize` - resolution of the captured photo. _Default is 320._
- `FrameCount` - number of frames in a film. _Default is 16._

_Warning! Larger values of `FrameSize` can cause lag and stutters. Larger values of `FrameCount` can cause disconnects from server and/or other issues. 32 will probably be fine, 64 maybe. But I haven't tested it. Use at your own risk._

This custom film can be added to the game with a custom recipe, quest reward or in a loot table.

---

### Custom Flashes 💡
Any item can be added to `exposure:flashes` tag to make it behave like a flash while on camera.

---

### Custom Lenses 🔍
To add a custom lens, you would need to add the item to `exposure:lenses` tag, and edit the config to specify what focal range this lens has. Config allows you to create a lens/edit existing to values beyond the defaults. So you can make a ultrawide lens or make one that zooms even further, or both in one lens.

---

### Custom Filters ⏹️
You can add custom Camera filter with different effects. This will howewer require some knowledge of minecraft shaders. 

To do this, you'll need to add desired item to the `exposure:filters` tag. This allows the item into Camera's filter slot.<br>
Next - create a custom shader and place it into the `assets/exposure/shaders/post` folder. The shader should have the same name as the item's registry name (without namespace): `iron_trapdoor.json`, `honey_block.json`, etc.

If you want to create a simple shader that changes color/tint etc - look at included Exposure's shaders, with a bit of tinkering, you'll be able to create one no problem (hopefully). For complex shaders - may the light help you.

---

# Use in quests 📑
Photograph item contains a fair amount of additional information:  Position, Dimension, Biome, Weather, Light Level, etc. But most interesting is the entities that were captured in the photo.<br> Mods like KubeJS can be used to process this info and do various interesting things with it.


For simple quests - Photograph will contain a boolean NBT-tag for every entity that was captured which will look like this: `"minecraft:warden":true`.<br>
This can be used in FTBQuests, for example, to create a quest where a player needs to take a photo of the specific entity.