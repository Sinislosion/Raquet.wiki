# Creating Sprites
Raquet is a bit of a funny guy. He has the capability to read modern file formats, but he refuses to unless you rearrange his internals and perform a lobotomy. Instead, he prefers to use his own file format that his mother used to make.
## What the hell is a .PPF?
A .PPF file is identical to the NES .CHR format, just with a header because I didn't know I was making the .CHR format by accident don't judge me.<br>
## How do I make a .PPF?
You can create a .PPF file by either using a .CHR editor, and then adding the header manually through hex editing, or you can use the (PPF-Sprite-Editor)[https://sinislosion.github.io/PPF-Sprite-Editor] tool to create the format (beware, it's a bit buggy when switching through palettes, we usually just do sprite creation in a seperate program before porting it over with the tool).<br>
![Screenshot 2024-02-09 8 14 08 AM](https://github.com/Sinislosion/Raquet/assets/71605138/8964d06e-1993-477d-8493-537db7a0c7e6)<br>
These little guys are funny, I like them.