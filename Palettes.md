# Palettes
Raquet offers the ability to change the palette's colors to anything you want; but by default we use the "Digital Prime" Palette by FirebrandX. (see below)<br>
![Digital Prime (FBX)](https://github.com/Sinislosion/Raquet/assets/144758323/76ff2a9b-b4ce-4a49-8ae3-e9dfc91531b7)<br>
Color names are formatted by left to right, up to down rows, and are numbered in base 16, which is represented in the image (see above above). The first row is 00 through 0F, second is 10 through 1F, so on so forth.<br>Each row end `(0F, 1F, 2F, 3F)` is transparency.<br>
## Modifying the Palette
You can modify the palette within the Raquet.h file very easily, as well as add colors externally. The colors are stored in a hexadecimal RGBA with 8 bits per value. An example would be: If you want gross yellow, you would assign a palette to `0x00FFFFFF`, or with some transparency: `0x00FFFF80`<br>
For example:
```c
/* DEFINE CUSTOM PALETTES */
// First 2 hex digits are Red
// Second 2 hex digits are Green
// Third 2 hex digits are Blue
// Fourth 2 hex digits are Alpha
const Palette MY_PAL20 = {0x00FFFF80};
```
And you will be able to address it like the built-in palette.