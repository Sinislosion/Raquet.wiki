Raquet offers the ability to change the palette's colors to anything you want; but by default we use the Smooth (FBX) Palette by FirebrandX. (see below)<br>
![Smooth (FBX)](https://raw.githubusercontent.com/Sinislosion/Raquet/master/smoothv2.png)<br>
Actually, we currently use V1, and we need to update to V2 (see above)<br>
Either way, you can modify the palette within the Raquet.h file very easily. The colors are just stored in RGBA with 8 bits per value. An example would be: If you want Piss yellow, you would assign a palette to `0x00FFFFFF`, or with some transparency: `0x00FFFF80`