### This script is responsible for:
- Receiving voice data
- Relaying it to the attached AudioSource
***
# Inspector
![](https://github.com/notnotnotswipez/ConverseVoicechat/blob/main/Assets/Wiki/conversereceiverinspector.png)

***
### Volume Multiplier
All received audio loudness will be multiplied by this value. <br>
<b>Default Value: 1<b>
***
### Muted
If true, no data will be heard from this Receiver. <br>
<b>Default Value: false<b>
***
### Allow Self Data Playback
If a transmitter is allowed to broadcast data back to itself, AND this setting is on, then the voice data that we just sent to the server will be heard from this receiver. <br>
<b>Default Value: false<b>
***
### Source Position Override
If set, audio data will come out of this transform rather than the audio sources position. <br>
<b>Default Value: None<b>
***
# Scripting API
## Methods
```cpp
List<AudioSource> GetAllActiveSources()
```
<b>Description:</b> Gets all source copies this receiver has currently made. Every transmitter that has sent data to this ConverseReceiver gets its own unique AudioSource copy. This is only useful if you need to change a filter realtime across all AudioSource instances.
***

## Fields
```cpp
float loudness
```
<b>Description:</b> Is the up-to-date loudness value of this receivers dataset. Multiple transmitters sending data contribute to this value simultaneously, so multiple people talking through one receiver will result in a higher value.