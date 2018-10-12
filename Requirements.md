**Examples/Designs below are sample to display how the environment and scene will look like for when we actually receive our 3D 360 Camera.**

## [1.0] Implement Tutorial Scene
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Tutorial-Intro%20Screen.png)
> [1.1] Create 3D Unity "Dorm Room" Scene (bed, desk, window, etc.). <br/>
> [1.2] Write player camera scripts. <br/>
> [1.2.1] xyz axis camera movement. <br/>
> [1.3] Write Oculus Go remote control scripts. <br/>
> [1.3.1] Teleport player to designated locations. <br/>
> [1.3.2] Point and click to activate interactable objects. <br/>
> [1.4] Develop Interactable Objects (Laptop, Bulletin Board, Door, etc.) <br/>
> [1.4.1] Laptop: will be used to complete the Handshake and Resume exercises. Screen should enlarge and display corresponding information depending on which exercise is chosen. <br/>
> [1.4.2] Bulletin Board: Displays all exercises (Handshake, Resume, Mock Interview, Career Center, Career Fair), teleports user to the destination of the exercise they chose. <br/>
> [1.4.3] Door: will lead the user to a brief overview of all exercises, will be faster but less interactive (a tour). <br/>
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Laptop%20Interaction.png)
>[2.0] Bulletin Board and door for selection of scenes you want to go to <br/>  
>[2.1] The door will be a quick experience/tour <br/>
>[2.2] If door is selected, it will go through all the scenes and lets the user have a quick experience <br/>
>[2.3] if user selects on bulletin board, there will be a confirmation window that details the selected location for a more in depth experience <br/>
>[2.4] C# Scripts for interactions with the door, bulletin board and teleportation <br/>

## Working Resume 
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Working%20on%20Resume.png)
> The users will be asked to make a resume. The idea is to let them choose from a list of example resumes, some being bad options and some better. Their choices will affect how the mock interviews turn out, as well as the end goal: getting a job.
## Handshake 
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Handshake%20Profile%20Completion.png)
> Once the user selects "Complete Handshake Profile" in the Todo List, then they will be directed to this screen. The user would be able to complete their profile similar to the current Handshake as well as Linkedin. There will be recommendations on how a profile should look like, what to include and to exclude. 
## Mock interview
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/1-on-1%20Interview.jpg)
> The mock interview will be a 1-on-1 back and forth dialogue between the user and interviewer. There will be pre-existing choices for the user to select during their conversation and depending on the choices they select, different scenarios will pop up and recommendations of what to say will be given when the mock interview is finished. 
## Career Center
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Career%20Center%20with%20Objectives.png)
> The Career Center will serve mainly as an information hub for the user. Here, the user will interact with virtual staff as they offer more advice and strategy. If the user wants to rehear any advice they received from other scenes, they can find it here, as well as the information they missed.
## Job fair
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Job%20Fair%20with%20Objectives.jpg)
> The Job Fair provides the user with perspective into how the USC Job Fair will look and be organized. The user will interact with the characters with markers above their heads, initiating a conversation scene where the user will be greeted with introductions from different companies.
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Job%20Fair%20Mario%20Zoom.jpg)
> Each time the user interacts with a character within the Job Fair, the player will be teleported over to where that character is standing. From here the character will initiate dialogue with the user; describing their company, and asking questions about the user's resume.