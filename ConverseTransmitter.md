### This script is responsible for:
- Microphone starting
- Microphone stopping
- Sending voice data to the server
***
# Inspector
<img width="596" height="441" alt="image" src="https://github.com/user-attachments/assets/7a1f55c3-6299-487b-b7e2-de7b18aff939" /> <br>

***
### Allow Transmission
If true, this transmitter will transmit microphone data to the server. This only affects transmitters which are locally sending data to the server. This should be controlled by script-side features like Push-To-Talk. <br>
<b>Default Value: True<b>
***
### Minimum Noise Gate
If the microphone input loudness is below this threshold, data will not be sent to the server. <br>
<b>Default Value: 0.06<b>
***
### Input Multiplier
Multiplies input received into this transmitter by other players by this value. Should be used for player volume control. <br>
<b>Default Value: 1<b>
***
### Output Multiplier
Multiplies output broadcasted by this transmitter by other players by this value. Should be used for boosting/lowering the users own microphone gain. <br>
<b>Default Value: 1<b>
***
### Linked Receivers
The list of ConverseReceivers that will get voice chat data sent into them by this ConverseTransmitter.
<br>
***
### Send Voice Data Back To Client
If true, this transmitter will send its own voice data back to the client that broadcasted it. Only useful if your scenario requires the player to be able to hear themselves from a receiver at a certain point. The server should be responsible for this value. This costs more server bandwidth if it is enabled.
<br>
<b>Default Value: false<b>
***
### Voice Room
Only ConverseTransmitters which share the same room will be able to receive data from eachother. This should be set by the server, ex. Team 0 should not receive any VC data for Team 1. There are currently no configurable listener/sender states for these teams for specific data sending management, but this may be improved in the future.
<br>
<b>Default Value: 0<b>
***
# Scripting API
## Methods
```cpp
StartMicrophone(string device)
```
<b>Description:</b> Starts VC transmission with the target device, setting this to null uses the system default. <br> <br>
Only one ConverseTransmitter may be receiving microphone data at a given time. If another ConverseTransmitter is actively reading from a microphone, it will be stopped in favor of this one.

***

```cpp
StopMicrophone()
```
<b>Description:</b> Stops Microphone transmission on this ConverseTransmitter. <br>

***

```cpp
AddReceiverNetworked(ConverseReceiver receiver)
```
<b>Description:</b> Networked function that adds a ConverseReceiver to this ConverseTransmitter. This can only be called on a ConverseTransmitter that is owned by the invoker.<br> <br>

This will automatically add the receiver to the transmitter on all clients including the invoking client.

***

```cpp
RemoveReceiverNetworked(ConverseReceiver receiver)
```
<b>Description:</b> Networked function that removes a ConverseReceiver to this ConverseTransmitter. This can only be called on a ConverseTransmitter that is owned by the invoker.<br> <br>

This will automatically remove the receiver from the transmitter on all clients including the invoking client.

***

## Fields
```cp
float transmitterLoudness
```
<b>Description:</b> Is the up-to-date loudness value of this transmitters microphone. This value is only updated on the transmitter that is currently using the players microphone.