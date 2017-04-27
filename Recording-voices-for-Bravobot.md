Code to be used to record in `bravobot/warmup/voices/ under the home directory:

1. Navigate to the correct folder in `bravobot/warmup/voices` like so

```
cd {your_place}/short
```
for short wav files or
```
cd {your_place}/long
```
for long wav files.

2. Record audio files (name them as {integer}.wav)
```
arecord -c 2 -f S16_LE -r 44100 -t wav 1.wav
```