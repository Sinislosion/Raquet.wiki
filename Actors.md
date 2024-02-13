# Actors
The most complicated thing in Raquet are the Actors. I don't like making things more complicated than they need to be, and I wanted to keep Raquet as bare bones as possible, but when making a game you're gonna need to do something like this anyway, so why not include it?<br><br>
Actors are a structure of different common game variables that can be accessed and modified easily. This page will be documenting everything an Actor can do, so it's gonna be one of the larger pages.
## Creating an Actor
To create an actor, we need to create it as a pointer to an actor. If you're not familar with pointers, don't worry, nobody is.
```c
Actor* act_placeface;
```
All you need to know is that `*` is necessary.<br>
After creating an Actor, we need to initialize it like so:<br>
```c
act_placeface = Raquet_AllocateActor();
Raquet_CreateActor(act_placeface, chr_placeface);
```
`Raquet_AllocateActor()` simply does some magical computer stuff, while `Raquet_CreateActor()` initializes all the variables we need. Passing a `Raquet_CHR` value into the 2nd parameter will assign that sprite to the Actor, and will automatically assign a collision box to the height and width of that `Raquet_CHR`.<br><br>
## Drawing an Actor
After we create an actor, we can draw it on screen using the `Raquet_DrawActor()` function.
```c
Raquet_DrawActor(act_placeface);
```
We pass the actor we want to draw into the function, and it will be drawn on screen.
## Values of an Actor
The following are all values that can be accessed and modified with an actor.
```c
typedef struct Actor
{
	// Where we are in virtual space
	int x;
	int y;

	// how we're displayed
	Raquet_CHR cur_image;	    // Current CHR
	Raquet_Point origin;        // Our Origin Point (x, y) default is (0, 0)
	int width;		    // How wide we are (default is the width of the sprite)
	int height;		    // How tall we are (default is the height of the sprite)
        int angle;                  // Angle of the Actor, rotated around its origin
        SDL_RendererFlip flip;      // The Flip of the Actor.
	Raquet_BoundingBox bbox;    // Bounding box                  
	
} Actor;
```
`x` and `y` are where we are on the screen.<br>
`cur_image` is the current CHR we're displaying.<br>
`origin` contains an x and y value of the origin point of our image.<br>
`width` is how wide the actor is drawn onto the screen.<br>
`height` is how tall the actor is drawn onto the screen.<br>
`angle` is the angle of the actor's sprite, rotated around its origin.<br>
`flip` contains an [SDL_RendererFlip](https://wiki.libsdl.org/SDL2/SDL_RendererFlip) value that controls how the sprite is flipped.<br>
`bbox` is the bounding box of our actor (contains an x, y, width, and height. x and y are always from the top left of the CRH, not the origin).
## Modifying Values of an Actor
If I wanted to modify the x value of an Actor, I could do it like so:
```c
act_placeface->x = 5;
```
For actors, we use `->` instead of `.` because it's a pointer (haha get it?). But when accessing the values that contain values (e.g. the bounding box) we would do it like so:
```c
act_placeface->bbox.x1 = 2;
act_placeface->bbox.y2 = 2;
act_placeface->bbox.width = 4;
act_placeface->bbox.height = 4;
```
Confusing? probably.
## Unloading an Actor from Memory
To unload an actor from memory when we're done with one, we just need to call `Raquet_DestroyActor()` like so:
```c
Raquet_DestroyActor(act_placeface);
```
Sadly, there are no explosions (yet).