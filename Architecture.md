## Architecture
We are creating a Unity 3D Application and there will be a First Person Character(The User) that will be the main application controller. The Hub/Main and  Resume/Handshake mini game environment will be created by our team while the rest of the scene will be from the 3D Camera. 
 
## Diagram of Application
![](https://raw.githubusercontent.com/SCCapstone/Unity-Job-Search/rukiab-wiki-images/GameState.diagram(1).png?token=AFVQ27RWBbodv97tiC6ihSbKbAf7g_5Mks5b08QBwA%3D%3D)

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

## Libraries/Packages
* Oculus Integration for Unity
* Oculus Platform SDK
* Unity Standard Assets