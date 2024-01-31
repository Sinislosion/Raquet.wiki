# Simple Setup
**Warning: Raquet is still in beta development, and audio is not fully implemented**<br><br>

Raquet uses `libgme` for its audio, a library that allows you to emulate the sound chips of various game systems (NES, SNES, Genesis, and [more](https://github.com/mcfiredrill/libgme)).<br>
Specifically, Raquet uses a wrapper written in C99 that interfaces with GME.<br><br>

For this example, I'm gonna use the example project in the repo.
to first play a file, you must load the file into Raquet with `RaquetSound_LoadAudio(char* path)`. This will pipe your file into our little wrapper that does stuff. Afterwards, you can just put `RaquetSound_StartTrack(int track, int fadeout)` to start your track within your file, and that's it.

For example (from the example):
```c
const char* nsfpath = "./assets/2A03_Kevvviiinnn-Superfusion.nsf";
RaquetSound_LoadAudio(nsfpath);
RaquetSound_StartTrack(0, 0);
```
<br>
