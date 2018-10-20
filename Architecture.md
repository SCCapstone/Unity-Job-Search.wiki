## Architecture
We are creating a Unity 3D Application and will treat each Scene as a separate component. There will be a First Person Character(The User) that will be the main application controller. As of now, we do not plan to use any DB to save state or data. 

## First Person Character(User)
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/User.png?raw=true)
* Will be using Oculus Platform SDK asset from [Oculus Development Kit](https://developer.oculus.com/downloads/package/oculus-platform-sdk/)
* After importing the whole package, we will use the "OVRPlayerController" Prefab for our character
* Since the Go has different control pads then the Rift, a script will have to be made for Input Detection in order to get the movement to work.
### Main Controller Functions 
> OVRInput.GetLocalControllerPosition() <br/>
> OVRInput.GetLocalControllerRotation() <br/>
> OVRInput.IsControllerConnected() <br/>
> OVRInput.Get() <br/>
> OVRInput.getUp() <br/>
> OVRInput.getDown() <br/>
> OVRInput.RecenterController();  <br/>
* Movement/Teleport will be used with the Controller-input where whenever a GameObject is selected then it will teleport the player to the location.
* Audio Component will be added with files and through the Unity platform.
* For the headset, we will use the OVRCameraRig prefab, which will contain the scripts OVRCameraRig.cs, OVRManager.cs.

## Main Scene/Hub(Dorm)
TBD

## Mini Game(Resume/Handshake)
TBD

## Mock Interview Khalil
TBD 

## Career Center/Fair
TBD

## Libraries/Packages
* Oculus Integration for Unity