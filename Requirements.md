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

## [3.0] Working Resume && Handshake 
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Working%20on%20Resume.png)
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Handshake%20Profile%20Completion.png)
> [3.1] Create interactable portal for the Laptop Game Object. <br/>
> [3.1.1] Portal teleports player to a new Unity Scene. <br/>
> [3.2] Create an audio file explaining the "Resume/Handshake mini-game". <br/>
> [3.3] Create interactable objects with readable text, that fall from a distance. <br/>
> [3.3.1] Each object has something good/bad to have on resume/handshake. <br/>
> [3.3.2] Objects are collected when interacted with, and are stored until the end of the mini-game. <br/>
> [3.3.3] At the end of the mini-game, the texts from the objects chosen are displayed together for the player to see. <br/>
> [3.3.4] Player recieves a grade based on what they chose (based on amount of good/bad choices). <br/>
> [3.4] Player is teleported back to the "Dorm Room" Unity scene after completing the mini-game and reviewing their score. <br/> 
## Mock interview
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/1-on-1%20Interview.jpg)
> [4.1] User will be given the choice to enter a mock interview after selecting a employer to talk to. <br/>
> [4.2] The employer will ask questions and the user will be presented with dialog options to reply with. <br/>
> [4.3] The user will point to the options displayed on their HUD with the Oculus Go remote, and select one. <br/>
> [4.4] Different options will either increase or decrease the employer's opinion of the user, this will act as the user's "score". <br/>
> [4.5] The employer's questions or demeanor may change if the user's "score" gets too low. <br/>
> [4.6] If the user's score drops too low before the end of the interview game, then the employer will end it early. <br/>
> [4.7] By the end of the interview game, the employer will bid farewell to the user. <br/>
> [4.8] If the score was high, he'll say something of "I look forward to talking to you again" to let the player know they did well. <br/>
> [4.9] If the user scored high, they will recieve a phone call from the employer once they get back to their dorm at the end of the day. <br/>

## Career Center && Job fair
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Career%20Center%20with%20Objectives.png)
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Job%20Fair%20with%20Objectives.jpg)
![](https://github.com/SCCapstone/Unity-Job-Search/blob/rukiab-wiki-images/Job%20Fair%20Mario%20Zoom.jpg)
> [5.0]