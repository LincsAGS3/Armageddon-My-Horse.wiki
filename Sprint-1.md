User Stories for the first sprint go below (copied from the Wish List).

Only the Scrum Master should edit this page.

Status should show either:

ToDo - The story is as yet unassigned
<Who> - The name of the person the story is assigned to
TestMe - The story has been completed and needs approval* from the group
*Work that have been approved should have its story moved to the Completed page.

Things to do:					acceptance criteria

create unity project			1hr	project uploaded to github  

=>Kinect in unity  			
==>add Kinect SDK to project solution   1hr	added KinectWheels to the project  
==>Kinect in menu			2hr	menu controlable with kinect  
==>Kinect in gameplay			2hr	gameplay controlable with kinect  

=>player  				
==>movement				
===>Keybaord control (testing)		1hr  	keyboard is compatible with game  
===>speed  				1hr	player speed is controlable  
===>turning				1hr	player can be turned  
==>Collisions  				2hr	player character collides with scenery, slows down and turns  
==>defence  				1hr	player character takes damage and loses health  
==>Attack  
===>sword				2hr	player swings sword, on its lefthand side, damages the enemies  
===>lance				2hr	the lance hitting an enemy damages the enemy  
===>power ups				2hr	the player gains the powers of the bosses it has defeated  

=>Map  
==>forts				2hr	forts are placed in the map and have an entrance/exit and walls
==>obsticles				1hr	obsicles are placed throughout the map (trees, rocks) and handle collisions  
==>water/game boundry			2hr	map has a boundry that handle edges of the playable area with appropriate collisions   

=>menu screen  				
==>keyboard controls  
==>menu screen buttons  
==>main menu  				1hr	screen has been created, menu buttons are selectable and provide expected results of selection  
						for example: selecting the option - options will lead to the options and settings menu  
==>options menu  			2hr	screen has the options available to select and alter, as mentioned in the design document  

==>high score  				
===>reading the score			1hr	code reads the score from a file, displays it onscreen  
===>score list				1hr	code reads the score file and displays the score on the screen  
===>showing current score		1hr	highlights current score outputs to the screen, if not in the top 10 it is shown at the bottom of the list   
==>name  
===>name /input  			2hr	3 initials are selectable for the player
===>saving/ sorting			2hr	3 initials and the score are stored to the file

=>enemy  
==>Infantry AI  
===>movement				4hr	enemy moves around the group point  
====>alert radius  			1hr	enemy is alerted to the player, based on proximity  
  
===>ranged  
====>attack  				1hr	fires arrow towards the player when in range  

===>melee  
====>attack				4hr	swings sword when within 2 metres, for 5 seconds

==>Cavalry AI  					has three randomly selected AI modes, chosen at spawn
===>movement  
====>Intercept				4hr	enemy moves to intercept the player as soon as the player is in range  
====>Follow				2hr	remains behind the player, chasing the player and avoiding objects  
====>Circle				4hr	circles the player, and moves to attack the player every 10-15 seconds  
===>Generic  
====>attack				2hr	checking the collisions between the cavalry lance and the player  

===>Bosses  
====>Famine attack			4hr	attack values alter based on its health, less health - higher attack - inversley proportional   
====>Death attack			4hr	in left hand scythe, 2.5 metres, swinging continuously, 180 degrees on its left hand side  
						taking 2 seconds for a complete cycle, forwards and backwards, (1 second form front to back, 1 second from back to front)  
====>Conquest attack  			2hr	randomly changes to use one of the three cavalry attacks, without using the same attack twice in a row
						shooting a crossbow from its left hand every 5 seconds, dealing 5 points of damage, travels in a straight line at 20m/s  

=>pausing  
==>Game States  
===>Pause menu				2hr	game pauses when pause option selected  
===>end game				1hr	game has an end state, either when the player dies, or when the player is successful and completes the game  
===>in game  				1hr	gameplay continues as expected, with everything moving relative to delta-time