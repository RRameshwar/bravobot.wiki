Code to be used to record in `bravobot/speaking/voices/` under the home directory:

1. Navigate to the correct folder in `bravobot/speaking/voices` like so

```
cd catkin_ws/src/bravobot/speaking/voices/{your_place}/short
```
for short wav files or
```
cd catkin_ws/src/bravobot/speaking/voices/{your_place}//long
```
for long wav files.

2. Record audio files (name them as {integer}.wav).  __Make sure your recording volume is not set to 100% as this will produce noisy recordings__.
```
arecord -c 2 -f S16_LE -r 44100 -t wav 1.wav
```

3. Test the audio quality by playing them before uploading to drive
```
aplay 1.wav
```