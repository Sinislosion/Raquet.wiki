# Creating a Basic Raquet Program
If you're able to compile the example given in the github repo, you're all set on being able to do **_stuff_** with Raquet. Delete the `main.c` in your `src/` folder, and then create a new `main.c` file, because we're gonna make our own program from scratch.
## Basic Setup
First, we need to include the Raquet Header file
```c
#include <include/Raquet.h>
```
This single header file contains everything that Raquet does and I don't want to hear any complaints about it, because it's easy.
## The Main Functions
Anyways, the next step is to create and setup our main function.
```c
int main() 
{
    Raquet_Main();
    return 0;
}
```
Congratulations, we have created the program. From here, we need to setup our creation and loop functions that Raquet uses. In your code, before your main function, define the following 2 functions: `void createthedog()` and `void runthedog()`. As their names suggest, `createthedog` will be run once, at the beginning of our program, while `runthedog` will be the constant looping code.
```c
void createthedog()
{

}

void runthedog()
{

}
```
## Our Favorite Color
Now, let's do something simple. We need to be able to clear the screen before and after we draw to it, otherwise our graphics will stack on top of eachother and it'll look really messy. For demonstration purposes, we'll clear the screen with a nice blue, specifically PAL12. We'll put it at the beginning of our `runthedog` function. (For more info on Palettes, see the [enclosed instruction booklet](https://github.com/Sinislosion/Raquet/wiki/Palette))
```c
void runthedog()
{
     Raquet_Clear(PAL12);
}
```
Now, at the beginning of each frame, we will clear the screen with a nice vibrant blue :)<br>
...<br>
Just kidding! We need to also tell Raquet to update the window, so let's do that also.
```c
void runthedog()
{
    Raquet_Clear(PAL12);

    Raquet_Update();
}
```
![Screenshot_2024-02-06_12-52-42](https://github.com/Sinislosion/Raquet/assets/144758323/96b14cea-6c94-455b-ba50-dd7de8ca9656)
We put our update function at the end of the loop, so that we can draw everything we need before the window gets updated.<br>
Compiling our program now, should give us a bright blue window! perfect for the senses! :)