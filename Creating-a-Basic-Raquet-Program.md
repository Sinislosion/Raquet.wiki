# Creating a Basic Raquet Program
If you're able to compile the example given in the github repo, you're all set on being able to do **_stuff_** with Raquet. Delete the `main.c` in your `src/` folder, and then create a new `main.c` file, because we're gonna make our own program from scratch.
## Basic Setup
First, we need to include the Raquet Header file
```c
#include <include/Raquet.h>
```
This single header file contains everything that Raquet does and I don't want to hear any complaints about it, because it's easy.<br>
Anyways, the next step is to create and setup our main function.
```c
int main() 
{
    Raquet_Main();
    return 0;
}
```
Congratulations, we have created the program.