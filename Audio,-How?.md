# Audio, How?
In Raquet, you can load and play WAV files from disk very easily.
## In 3 steps
First, you need to load a WAV file into memory with `Raquet_LoadWAV()`, using the Raquet_WAV type.<br>
For example:
```c
Raquet_WAV wav_placeface = Raquet_LoadWAV("./assets/2A03_Kevvviiinnn-Superfusion.wav");
```