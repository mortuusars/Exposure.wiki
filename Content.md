# Camera
<div align=center><img src="https://github.com/mortuusars/Exposure/assets/65141267/6a331159-8cb3-4a53-a93a-c35e94d742c6" width="500"></div>

_Centerpiece of the mod._ <br><br>
To take photographs with a **Camera** you'll need a Film Roll. To insert it, open camera [attachments](https://github.com/mortuusars/Exposure/wiki/Content/_edit#attachments) menu with `sneak+use`. Then just use the **Camera** to look through the **Viewfinder** and compose you shots. 

While looking through **Viewfinder**, press `sneak` button to open the **Camera Controls** - where you would be able to: 
- Change Shutter Speed (brightens or darkens the image)
- Cycle Composition Guides
- Turn on/off Flash (if installed)
- See current Focal Length and Frames count

For those who want to be the main subject of a photo - there is a selfie mode. Accessed by the F5 key (by default). When looking through Viewfinder - F5 will toggle only between first-person and third-person-front views.

<br>

# Attachments

There are 4 attachments you can put on/in the camera:
- Film - lets you capture the light - [Custom Films](https://github.com/mortuusars/Exposure/wiki/Additional-Information/#custom-films)
- Flash - illuminates nearby area - [Custom Flashes](https://github.com/mortuusars/Exposure/wiki/Additional-Information/#custom-flashes)
- Lens - allows to zoom in further - [Custom Lenses](https://github.com/mortuusars/Exposure/wiki/Additional-Information/#custom-lenses)
- Filter - changes how camera sees the world - [Custom Filters](https://github.com/mortuusars/Exposure/wiki/Additional-Information#custom-filters)

<br>

# Photograph
<div align=center><img src="https://github.com/mortuusars/Exposure/assets/65141267/3c8f4727-b26d-4202-84de-fce476c30552" width="500"></div>

Final result of the process. Can be placed in a [Photograph Frame](https://github.com/mortuusars/Exposure/wiki/Content#photograph-frame), [Photo Album](https://github.com/mortuusars/Exposure/wiki/Content#photo-album) or shared with friends.

<br>

## Aged Photograph
<div align=center><img src="https://github.com/mortuusars/Exposure/assets/65141267/2b6174ba-b999-4a2c-b05e-cb8499f3fb3f" width="700"></div>

**Photograph** with a sepia-like effect. Looks pretty classy if you ask me. 
Created by crafting a **Photograph** with **brown dye** (`#exposure:photo_agers`)

<br>

## Chromatic Photograph
<div align=center><img src="https://github.com/mortuusars/Exposure/assets/65141267/b708732e-12ce-4eca-92ca-da0c995f4824" width="700"></div>

**Photograph** printed using mysterious process of isolating color channels and printing them one by one.

<br>

# Photo Album
<div align=center><img src="https://github.com/mortuusars/Exposure/assets/65141267/35e02128-d304-4123-a8b5-8ec147737e68" width="800"></div>

- Crafted by combining **Book and Quill** with **Phantom Membrane**
- Can have up to **16** pages. Page can have a **Photograph** and some text under it
- Can be placed on a **Lectern** and in a **Chiseled Bookshelf**
- Can be signed to give it a name and prevent editing the **Album** in any way
<br><br>
# Lightroom
Used to print the Photographs from film negatives. Requires paper and dyes for every print.<br>

Redstone:
- When the Lightroom Block receives the redstone pulse - it will start printing the selected frame. 
- After the print - next frame will become selected.
   - After printing last frame - Lightroom will eject the negative through the front. _(can be prevented by blocking front side with a non-transparent block)_
- This allows you to fully automate printing of the Photographs.

<br>

# Interplanar Projector
Special filter for the Camera, that allows loading images from a file on player's PC.
- To load the image - rename the **Projector** to a file path in an anvil, then expose a film with the filter attached.
    - File path should be an **absolute** path to the file: `D:/Images/cat.png`. Extension is not required.
    - Most popular image formats are supported (png, jpg, bmp, gif (will not be animated), and some others).
    - Transparency is supported, but only if the pixel is fully transparent.
- Projector has two modes: **Dithered** and **Clear**. 
    - **Dithered** with add grain to the image same way the regular photographs do.
    - **Clear** is useful when you want to load already dithered images (photographs from other worlds, for example).
- **Projector** is consumed on use (make sure that path is correct, as it will be consumed even if image wasn't loaded).

<br>

# Photograph Frame
Fancy display for your Photographs.
- Has three sizes: **1x1**, **2x2**, **3x3**. 
- Placed similar to Paintings, in that it would fill all available space that it can. But unlike a Painting, **Photograph Frame** can be placed on floor and ceiling as well.
- Use an Axe on a frame to remove the border. Apply a Stick to it to restore the border.
- Use a Glow Ink Sac on a frame to make it glow.