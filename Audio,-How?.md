# Audio, How?
In Raquet, you can load and play WAV files from disk very easily.
## In 3 steps
First, you need to load a WAV file into memory with `Raquet_LoadWAV()`, using the Raquet_WAV type.<br>
For example:
```c
Raquet_WAV wav_placeface = Raquet_LoadWAV("./assets/2A03_Kevvviiinnn-Superfusion.wav");
```
Next, we need to play the WAV file with `Raquet_PlayWAV()`
```c
Raquet_PlayWAV(wav_placeface, 0);
```
Our first argument is the Raquet_WAV we want to play, and the second is the amount of times we want the WAV to loop. -1 will make it loop infinitely, and 0 will only make it play once.<br><br>
After we're done with a WAV file, we can unload it from memory with `Raquet_FreeWAV()`
```c
Raquet_FreeWAV(wav_placeface);
```
That's all there is to it!