Exposure has several commands that can be useful for pack/map devs or just debugging.

_Note:_<br>
__All commands require level 2 (gamemaster) permissions. "export" requires level 3 permissions. __

_Square brackets indicate that the argument is optional._<br>
_Angle brackets indicate placeholder for a value._

---

#### `/exposure load [withDithering] <size> <path> <id>` - loads exposure from a file.
- `[withDithering]` - _literal_ - self explanatory.
- `<size>` - _number_ - resolution of the loaded exposure. _Photos taken by the camera have size of 320px_
- `<path>` - _string_ - filepath to the image. Pay attention to slashes.
- `<id>` - _string_ - name for this exposure. This is then referenced in photographs, film, etc, to show the image.

---

#### `/exposure show id|texture|latest` - Should be more or less intuitive.
- `texture <path>` - _Example: `"exposure:textures/block/lightroom_side.png"`_
- `latest` - will show exposures captured by you in the current session (will be gone when the game is closed).

---

#### `/exposure expose [<size>]` - Basically takes a screenshot, but with Exposure's processing (square crop, dithering). Saved into `<instance>/exposures/<world>` folder. When size is omitted - image size would be minecraft window height (or width, wichever is smaller).

---

#### `/exposure export id|all [<size>] [<look>]` - Exports exposure(s) to the `<world>/exposures` folder. _Note: When playing on a remote server - this folder will not be on your PC (unless it's hosted on your PC, then it will be)_
- `id <id>` - id of the exposure to export.
- `all` - all exposures stored on the server will be exported.
- `<size>` - Multiplier to the size of an image. `X1/X2/X3/X4`
- `<look>` - Style of an image. `regular/aged/negative/negative_film`

---

#### `/exposure debug clearRenderingCache` - Clears rendering cache of exposures. Literally. I'm not sure it's helpful to anyone except me (when developing). 

---
<br>

## Shaders

#### `/shader apply <player selector> <shaderLocation>` - allows applying loaded shaders (the ones used in filters and others). Available shaders will be shown as autocomplete suggestions.
#### `/shader remove <player selector>` - cancels applied shader effect.
