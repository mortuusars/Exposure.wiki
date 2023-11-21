## Custom filters
You can add custom Camera filter with different effect. This will howewer require some knowledge of minecraft shaders. 

To do this, you'll need to add desired item to the `exposure:filters` tag. This allows the item into Camera's filter slot.<br>
Next - create a custom shader and place it into the `assets/exposure/shaders/post` folder. The shader should have the same name as the item's registry name (without namespace): `iron_trapdoor.json`, `honey_block.json`, etc.

If you want to create a simple shader that changes color/tint etc - look at included Exposure's shaders, with a bit of tinkering, you'll be able to create one no problem (hopefully). For complex shaders - may the light help you.