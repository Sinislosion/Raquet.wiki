# Internal Settings
Raquet has some internal settings that you can easily modify. Let's go over what they are. All of these settings can be found within the first few lines of the `Raquet.h` file, so don't be shy to edit them
## Modifying the Window Name
By default the window name is set to `Raquet Game Engine` but if you're making a game, you probably don't want to have the title be something stupid like the engine's name, so you can change this easily.
```c
#define WINDOW_TITLE        "Raquet Game Engine"
```
Let's change it to `B-TRON`
```c
#define WINDOW_TITLE        "B-TRON"
```
swag.
## Modifying the window resolution
By default, Raquet is in a weird 16:9 low quality resolution.
```c
#define SCREEN_WIDTH	      480
#define SCREEN_HEIGHT	      270
```
We can change this to anything we desire. For example: setting it to the NES resolution (256 x 240) would be:
```c
#define SCREEN_WIDTH	      256
#define SCREEN_HEIGHT	      240
```