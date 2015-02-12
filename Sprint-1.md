User Stories for the first sprint go below (copied from the Wish List).

Only the Scrum Master should edit this page.

Status should show either:

ToDo - The story is as yet unassigned
<Who> - The name of the person the story is assigned to
TestMe - The story has been completed and needs approval* from the group
*Work that have been approved should have its story moved to the Completed page.

##User stories  

-As a wheelchair user, I want to be able to use my wheelchair to play the game  
-As Sarah Lucas, I want intuitive controls so that I can play easily.  
-As someone who regularly plays games I want easily navigable menus because otherwise it would reduce immersion and frustrate the player  
-As a gamer I want the enemies to be consistent in their behaviour so that I can predict their movements and plan my next actions.  
-As Edwin Roy, I want a variety of enemies so that I can try to discover all of them.  
-As Lucy River I want the ability to pause and/or save the game at any point so that I will be able to return to where I finished off at a later time.  

##To do list  

|Status|Things to do:|time | acceptance criteria |
|------|-------------|------|---------------------|
|Completed|create unity project|1hr|project uploaded to github, Two scenes added to the project, Main menu and Game|
||Kinect in unity ||| 			
|ToDo|add Kinect SDK to project solution|1hr|added KinectWheels SDK to the unity project, Kinect Wheels SDK executes with the expected results|
|ToDo|Kinect in menu|2hr|menu controllable using a wheelchiar via kinectwheels|
|ToDo|Kinect in game-play|2hr|game-play controllable with kinect|
||player|||				
||movement|||			
|Completed|Keyboard control (testing)|1hr|Arrows keys can be used to control the players avatar without the need of Kinect Wheels
|Completed|speed|1hr|player speed is controllable, player can speed up, player can slow down|
|Completed|turning|1hr|player avatar can be turned, player avatar can turn right, player avatar can turn left|
|Completed|Collisions|2hr|The players avatar can collides with scenery such as rocks, trees, buildings, When the players avatar collides their speed decreases, When the players avatar collides they turn left or right|
|Completed|defence|1hr|The players avatar can collide with enemy weapon or attack, Player loses health points|
||Attack|||
|ToDo|sword|2hr|player swings sword, on its lefthand side, damages the enemies, Causes damages the enemies if the sword collides with an enemy hit box|  
|ToDo|lance|2hr|the player lance collides with the with an enemy hit box and damages the enemy|
|ToDo|power ups|2hr|the player gains the powers of the bosses it has defeated, gains the buff from Famine, Death and Conquest|
||Map|||  
|Completed|forts|2hr|Basic square map created, Two Circular forts created with two doors, One square castle placeholder created with one door,  Forts and castle are placed in the map|
|Completed|obstacles|1hr|obstacles are placed throughout the map (trees, rocks) and handle collisions, Tree placeholder obstacles are created, Rock placeholder obstacles are created|
|Completed|water/game boundary|2hr|map has a boundary that handle edges of the playable area with appropriate collisions, Water has a boundary which stops the players avatar from entering the water|
||menu screen|||
|Completed|Basic main menu|1hr|Basic menu system created, with the buttons "Quit", "Play", "Options" and "Leader boards" ; Menu buttons are selectable using keyboard input, Buttons provide expected results of selection, for example: selecting the option - options will lead to the options and settings menu|
|Completed|Basic options menu|2hr|Basic options menu created with the four options "Aspect Ratio", "Resolution", "Full Screen", "Blood"|
|Completed|Basic Pause menu|1hr|Pause menu displayed when the game is in the pause state, with main menu and continue buttons|
||Leader Board menu|||
|Completed|Load Leader board data|1hr|Script created to read csv file in, containing the leader board data, Data is separated into three data groups for each leader board type|
|Will|showing current score|1hr|Checks if the players position is within the top 10, if the players position is within the top 10 they score is saved to the CSV file using the file saving script, If the play is not within the top 10, there score is added to the bottom of the list and highlighted with a downwards arrow where there number would be, if the players score is within the top 10 there score is highlighted on the leader board |
||name|||
|Completed|name /input|2hr|Initials are changeable by using the left and right arrow keys, 3 initials are selectable for the player, Continue button adds the three initials to a string|
|Completed|saving/ sorting leader board data to file|2hr|Completion Time data sorted with the lowest time first, Enemies Killed data sorted with the highest number first, Least Damage taken data sorted with the lowest number first, The score is saved to the text file, The 3 initials are saved to the text file|
||enemy|||
||Infantry AI|||
|Completed|movement|4hr|Group point is defined, Enemies randomly patrol around the group point|
|Completed|alert radius|1hr|enemy checks the player range, Enemy is alerted to the player if within alert radius|
||ranged|||
|ToDo|attack|1hr|fires arrow towards the player when in range|
||melee|||
|ToDo|attack|4hr|swings sword when within 2 metres, for 5 seconds|
||Cavalry AI||has three randomly selected AI modes, chosen at spawn|
||movement|||
|ToDo|Intercept|4hr|enemy moves to intercept the player as soon as the player is in range|
|ToDo|Follow|2hr|remains behind the player, chasing the player and avoiding objects|
|ToDo|Circle|4hr|circles the player, and moves to attack the player every 10-15 seconds|
||Generic|||
|ToDo|attack|2hr|checking the collisions between the cavalry lance and the player|
||Bosses|||
|ToDo|Famine attack|4hr|attack values alter based on its health, less health - higher attack - inversley proportional|
|ToDo|Death attack|4hr|in left hand scythe, 2.5 metres, swinging continuously, 180 degrees on its left hand side taking 2 seconds for a complete cycle, forwards and backwards, (1 second form front to back, 1 second from back to front)|
|ToDo|Conquest attack|2hr|randomly changes to use one of the three cavalry attacks, without using the same attack twice in a row, also shooting a crossbow from its left hand every 5 seconds, dealing 5 points of damage, travels in a straight line at 20m/s|
||pausing|||
||Game States|||
|Completed|Pause state|2hr|game pauses when pause option selected, pause state is defined, everything stops updating|
|Completed|end game|1hr|End game state is defined, when the player dies the defeat screen is displayed, when the player is successful and completes the game the victory screen is displayed|
|ToDo|in game|1hr|gameplay continues as expected, with everything moving relative to delta-time|