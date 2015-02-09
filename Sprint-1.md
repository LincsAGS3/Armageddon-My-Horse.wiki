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
|Completed|create unity project|1hr|project uploaded to github|
||Kinect in unity ||| 			
|ToDo|add Kinect SDK to project solution|1hr|added KinectWheels to the project|
|ToDo|Kinect in menu|2hr|menu controllable with kinect|
|ToDo|Kinect in game-play|2hr|game-play controllable with kinect|
||player|||				
||movement|||			
|James|Keyboard control (testing)|1hr|keyboard is compatible with game|
|James|speed	|1hr|player speed is controllable|
|James|turning|1hr|player can be turned|
|James|Collisions|2hr|player character collides with scenery, slows down and turns|
|James|defence|1hr|player character takes damage and loses health|
||Attack|||
|ToDo|sword|2hr|player swings sword, on its lefthand side, damages the enemies|  
|ToDo|lance|2hr|the lance hitting an enemy damages the enemy|
|ToDo|power ups|2hr|the player gains the powers of the bosses it has defeated|
||Map|||  
|Will|forts|2hr|forts are placed in the map and have an entrance/exit and walls|
|Will|obstacles|1hr|obstacles are placed throughout the map (trees, rocks) and handle collisions|
|Will|water/game boundry|2hr|map has a boundry that handle edges of the playable area with appropriate collisions|
||menu screen|||
|Tom|main menu|1hr|screen has been created, menu buttons are selectable and provide expected results of selection, for example: selecting the option - options will lead to the options and settings menu|
|Tom|options menu|2hr|screen has the options available to select and alter, as mentioned in the design document|
|Will|Pause menu|1hr|Pause menu displayed when the game is in the pause state, with main menu and continue buttons|
||high score|||
|Tom|reading the score|1hr|code reads the score from a file and displays the score on the screen|
|Will|showing current score|1hr|highlights current score outputs to the screen, if not in the top 10 it is shown at the bottom of the list|
||name|||
|Tom|name /input|2hr|3 initials are selectable for the player|
|Tom|saving/ sorting|2hr|3 initials and the score are stored to the file|
||enemy|||
||Infantry AI|||
|Adam|movement|4hr|enemy moves around the group point|
|Adam|alert radius|1hr|enemy is alerted to the player, based on proximity|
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
|Adam|Pause state|2hr|game pauses when pause option selected|
|Will|end game|1hr|game has an end state, either when the player dies, or when the player is successful and completes the game|
|ToDo|in game|1hr|gameplay continues as expected, with everything moving relative to delta-time|