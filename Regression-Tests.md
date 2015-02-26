Regression Tests here

Any member of the team can add or change the regression tests on this page.

### Sprint 1

**As Sarah Luaus I want the cavalry to have varied behaviour so that they are interesting to fight against**  

***

**As Adrian Wilkinson I want the GUI to display the game time, amount of enemies I have killed, the bosses I have killed and how much health I have left so that I can easily see how well I am doing**  
 
Regression Test 1 : within the editor check that within the GUI canvas, the game time and enemies killed text is in the top left of the screen, the three images are placed in the top right and the two rectangular images for the health is placed in the bottom left  

Regression Test 2 : Check the game time updates  
* load the game and check that the text in the top left starts at 0 and updates every second  
 
Regression Test 3 : Check the enemies killed text updates
* Manually change the amount of enemies killed within the Player script, this should change the value of the amount displayed in the text  
* move the player to an enemie and proceed to kill it, this should add one to the text  

Regression Test 4 : Check health bar decreases
* Manually change the players health within the player script, this should change the fill amount of the health bar  
* Move the players avatar to a enemie and allow it to attack the player, doing so should lower the health bar  

Regression Test 5 : Check the boss kill icons change
* Manually change the bool value for each boss within the gui script, false means alive, true means dead, when the bool is false the bosses icon should display that the boss is alive, when set to true, the bosses icon should have a red X going through it  

***

**As a Developer I want place holders in the game so that I can test the game and get an idea of how the game might play and look like once complete**  

***

**As Sarah Lucas I want the obstacles and buildings on the map to be solid so that my avatar doesn't pass through them**  
Regression Test 1 : Each prefab that is solid should contain a 2D collider, ether Box, Circle or polygon  
Regression Test 2 : Create a new scene with just the player prefab with controls and the obstacle prefab that needs testing, the player avatar should not be able to enter the obstacle at all    

***

**As Edwin Roy I want the map layout to be logical so that it is easy to understand where I need to go next as-well as being easy to navigate**   

***

**As Adrian Wilkinson I want the Leader board background to look like a old tablet so that my score looks like it written on stone.**  
Regression Test 1 : Within the MainMenu scene; GameObject named "Main Menu" -> Leaderboard Menu -> Completion Time Panel + Enemies Killed Panel + Least Damage Panel should all contain the source image "TabletV2"  
Regression Test 2 : Load the game and navigate to the leader board, the background image should be displayed behind each leader board  

***

**As Adrian Wilkinson I want to clearly see when I have defeated a boss so that I know that I have progressed in the game**  

***

**As Sarah Lucas I want the Main menu title to look like it is on fire so that it fits in with the apocalyptic theme**   
Regression Test 1 : Within the MainMenu scene; GameObject named "Main Menu" -> Main Menu -> Titleimage, the image script should contain the source image "TitleV2"  
Regression Test 2 : load the game and check the image is displayed on the main menu

***

**As Edwin Roy I want the arrows and crossbow bolts to be historically correct so that when I am playing the game it looks like the enemies are firing real medieval style projectiles at me**  

***

**As Sarah Lucas I want the menu titles on all the screens apart from the main menu to follow the same style so that the headings are easy to read and the text style is consistent**  

***

**As Sarah Lucas, I want to control my avatar using my wheelchair so that my wheelchair can be used as a controller in the game.**  
Regression Test 1 : Current angle is displayed at the top of the screen  

***