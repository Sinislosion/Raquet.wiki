# Creating Sprites
Raquet is a bit of a funny guy. He has the capability to read modern file formats, but he refuses to unless you rearrange his internals and perform a lobotomy. Instead, he prefers to use his own file format that his mother used to make.
## What The Hell is a .PPF?
A .PPF file is identical to the NES .CHR format, just with a header because I didn't know I was making the .CHR format by accident don't judge me.<br>
## How Do I Make a .PPF?
You can create a .PPF file by either using a .CHR editor, and then adding the header manually through hex editing, or you can use the (PPF-Sprite-Editor)[https://sinislosion.github.io/PPF-Sprite-Editor] tool to create the format (beware, it's a bit buggy when switching through palettes, we usually just do sprite creation in a seperate program before porting it over with the tool).<br>
![Screenshot 2024-02-09 8 14 08 AM](https://github.com/Sinislosion/Raquet/assets/71605138/8964d06e-1993-477d-8493-537db7a0c7e6)<br>
These little guys are funny, I like them.
## The .PPF Specification
**This section is more for if you're writing your own interpreter or renderer for the .PPF format**<br><br>
The .PPF V1.0 Specification is very simple.<br>
Firstly, the Header is just an ASCII "PPFv" followed by hex numbers representing the version. Currently, the only .PPF version is `01 00 00 00`<br><br>
The format is stored with 2 bits per pixel, with 16 bytes allocated for each 8x8 tile. The first 8 bits is for Transparency and Palette 1, and the second 8 bits is for Palette 2 and Palette 3, which only gets drawn if both bits are set to 1.<br>
For example: If I want to have the first row of my tile to be a solid Palette 1, I can set the first 16 bits to:<br>`11111111 00000000`<br>
If I want to set it to Palette 2:<br>`00000000 11111111`<br>
If I want to set it to Palette 3:<br>`11111111 11111111`<br>
And if I want it to be transparent:<br>`00000000 00000000`<br>
The Palettes get their colors in runtime when they're uncompressed into SDL-Compatible RGBA textures.