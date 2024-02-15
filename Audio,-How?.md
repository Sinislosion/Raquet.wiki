# Audio, How?
In Raquet, you can load and play a variety of audio files very easily.
## In 3 Steps
First, you need to load an audio file into memory with `Raquet_LoadSound()`, using the Raquet_Sound type.<br>
For example:
```c
Raquet_Sound snd_placeface = Raquet_LoadSound("./assets/2A03_Kevvviiinnn-Superfusion.wav");
```
Next, we need to play the audio file with `Raquet_PlaySound()`
```c
Raquet_PlaySound(snd_placeface, 0);
```
Our first argument is the Raquet_Sound we want to play, and the second is the amount of times we want the sound to loop. -1 will make it loop infinitely, and 0 will only make it play once.<br><br>
After we're done with an audio file, we can unload it from memory with `Raquet_FreeSound()`
```c
Raquet_FreeSound(snd_placeface);
```
That's all there is to it!<br>
## Supported Formats
Supported audio formats depend on the version of `SDL_Mixer` you are using. Check what audio formats you can load by messing around and attempting to load anything. Load a png file even, see what happens.