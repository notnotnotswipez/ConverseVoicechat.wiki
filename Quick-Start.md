# Getting Started
### Make an empty GameObject in your scene, and put a ConverseManager component on it. <br>
This should be put inside your initial/persistent scene, as it will be put inside of DontDestroyOnLoad when it is first initialized. <br>
<b>You should only ever have *one* made.</b> The same rules as the NetworkManager component apply to the ConverseManager.

# How do I add VC to my player?
Firstly, you need to have your player rig <b> already made</b>. This is an image of what a basic networked player prefab might look like. <br>

<img width="430" height="446" alt="image" src="https://github.com/user-attachments/assets/969b2f8f-1f86-428b-9cd2-881ef4957a8d" />

***
You should make <b>separate objects</b> for both your ConverseTransmitter and your ConverseReceiver components. <br>
They can be called anything, but remember to keep them separate from your other objects which already have scripts on them.

For this example, I have organized them this way.

<img width="205" height="136" alt="image" src="https://github.com/user-attachments/assets/7e20f84f-0725-4950-8b80-55f502764a57" />

They can be called anything or be under anything obviously, but they should be their <b>own standalone GameObjects</b>.
***
Add the <b>ConverseTransmitter</b> component to your Transmitter GameObject, and your <b>ConverseReceiver</b> component to your Receiver GameObject.

Once you've added your <b>ConverseReceiver</b> component, it should have automatically created an AudioSource component for you, along with a <b>ConverseVoiceFilter</b> component, which you shouldn't ever need to worry about.

Configure your AudioSource with whatever you'd like, messing with the inspector settings, adding filters, etc. <br>
You <b>likely</b> want your players vocal source to be 3D, so change your AudioSource accordingly. It doesn't have to be if you don't want it to be though.

<img width="430" height="399" alt="image" src="https://github.com/user-attachments/assets/a8bdd9a1-e2d4-4344-9d47-d5a3151a64bf" />

***

On your <b>ConverseTransmitter</b>, add the <b>ConverseReceiver</b> thats on your player into the Linked Receivers list, like so:

<img width="407" height="462" alt="image" src="https://github.com/user-attachments/assets/03ea0db4-f6bb-43f6-8b4d-9a37aa5d758c" /> <br>

You may configure whatever settings you'd like on your <b>[ConverseTransmitter](https://github.com/notnotnotswipez/ConverseVoicechat/wiki/ConverseTransmitter)</b> or your <b>[ConverseReceiver](https://github.com/notnotnotswipez/ConverseVoicechat/wiki/ConverseReceiver)</b>. You can get information on those component settings via each components respective wiki site.

***

# How do I activate my microphone?
### You must activate transmitter microphones via scripting!
They don't need to be complex, for simple integration, you can do something like:

```csharp
using Converse;
using Mirror;
using UnityEngine;

public class SimpleVoiceChat : NetworkBehaviour
{
    [SerializeField]
    ConverseTransmitter localTransmitter;

    void Start()
    {
        if (isLocalPlayer) {
            localTransmitter.StartMicrophone(null);
        }
    }
}
```

The script above would start the players own transmitter with their system default microphone. <br>
Putting this on your player prefab might look like: <br>

<img width="601" height="300" alt="image" src="https://github.com/user-attachments/assets/65b9c3f8-6118-49af-9c35-c93fde2a99e8" /> <br>

That is all that is required for bare-minimum voice chat. <br>
For PTT or adding/removing receivers at runtime, check ConverseDemoController.cs inside of Converse/Demonstration/Scripts along with its associated ConverseDemoScene.






