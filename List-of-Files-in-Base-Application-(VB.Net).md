# List of files included in base:

### Code:
**GameLogic.vb**
-	Initialises game, opens graphics windows and loads resources, runs game loop.

**GameState.vb**
-	The GameStates represent the state of the Battleships game play.
-	This is used to control the actions and view displayed to the player.

**GameRecources.vb**
-	Used to load and incorporate resources

**HighScoreController.vb**
-	Controls displaying and collecting high score data.
-	Data is saved to a file.

**MenuController.vb**
-	The menu controller handles the drawing and user interactions from the menus in the game. 
-	These include the main menu, game menu and the settings menu.

**UtilityFunctions.vb**
-	This includes a number of utility methods for drawing and interacting with the Mouse.

**GameController.vb**
-	The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

**EndingGameController.vb**

-	The EndingGameController is responsible for managing the interactions at the end of a game.

**DiscoveryController.vb**

-	The battle phase is handled by the DiscoveryController.

**DeploymentController.vb**

-	The DeploymentController controls the players actions during the deployment phase.

**TileView.vb**
-	The values that are visable for a given tile.

**Tile.vb**
-	Tile knows its location on the grid, if it is a ship and if it has been shot before

**ShipName.vb**
-	The names of all of the ships in the game

**Ship.vb**
-	A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. - Its able to add tiles, remove, hits taken and if its deployed and destroyed.
-	Deployment information is supplied to allow ships to be drawn.

**SeaGridAdapter.vb**

-	The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

**SeaGrid.vb**

-	The SeaGrid is the grid upon which the ships are deployed.
-	The grid is viewable via the ISeaGrid interface as a read only grid. 
-	This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.

**ResultOfAttack.vb**
-	The result of an attack.

**Player.vb**
-	Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. 
-	A Player can also attach.

**ISeaGrid.vb**
-	The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

**Directions.vb**
-	The direction the ship can be oriented.

**BattleShipsGame.vb**
-	The BattleShipsGame controls a big part of the game. 
-	It will add the two players to the game and make sure that both players ships are all deployed before starting the game.
-	It also allows players to shoot and swap turns between player. 
-	It will also check if players are destroyed.

**AttackResult.vb**
-	AttackResult gives the result after a shot has been made.

**AIPlayer.vb**
-	The AIPlayer is a type of player. 
-	It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

**AIOption.vb**
-	The different AI levels.

**AIMediumPlayer.vb**
-	The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

**AIHardPlayer.vb**
-	AIHardPlayer is a type of player. 
-	This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. 
-	If that ship is not destroyed it will shoot the other way. 
-	Ship still not destroyed, then the AI knows it has hit multiple ships. 
-	Then will try to destoy all around tiles that have been hit.



### Resources:

**Animations:**

Splash.txt – Contains splash and explosion information

Startup.txt – Contains SwinGame splash screen animation.

**Bundles:**

FileDialog.txt – Contains images, Font and sound effects for error. (**Potentially Unused**)

Splash.txt – used to load recources used by the splash screen

**Fonts:**

Arial.ttf

Cour.ttf

Ffaccess.ttf

Maven_pro_regular.ttf

**Panels:**

FileDialog.txt – loads panel data for game.

**Sounds:**

Horrordrone.mp3 – 

SwinGameStart.ogg – Used on start up with SwinGame.

Error.wav

Hit.wav

Lose.wav

Sink.wav

SwinGameStart.wav

Watershot.wav

Winner.wav

**Images:**

Deploy.jpg – Background screen when deploying battleships

Discover.jpg – Main game background when firing at enemy

Main_page.jpg – Main screen background when in the initial menu.

Swinburne.jpg – Swinburne logo

SwinGameAni.jpg – SwinGame animation; set of images to form animation. (**potentially unused**)

Deploy_button_hl.png – button highlighting which ship is being deployed.

Deploy_dir_button_horiz.png – button highlighted showing horizontal movement selected for deployment.

Deploy_dir_button_vert.png – button highlighted showing vertical movement selected for deployment.

Deploy_play_button.png – button to click to move from deployment to battle phase.

Deploy_randomize_button.png – button used to randomise your initial positions.

Explosion.png – explosion set of images for animation when hitting enemy (**unused**)

fdFile.png – png for a file

fdFolder.png – png for a folder

FileDialog_Active.png – Screen used when Dialog is active (**Unused**)

FileDialog_Background.png – screen set for background whether active or inactive (default for inactive)(**Unused**)

FileDialog_Inactive.png – screen used when dialog is inactive (**Unused**)

FileDialog_Scroll.png – Blue scroll for scroll bar (**Unused**)

FileDialog_ScrollSmall.png – Smaller blue scroll for scroll bar (**Unused**)

Loader_empty.png – image for load bar when loading resources at game start, starts empty.  

Loader_full.png – image for load bar at game start, ends full.

Ship_deploy_horiz_1.png – image for ship size (1,1) when deployed horizontally

Ship_deploy_horiz_2.png - image for ship size (2,1) when deployed horizontally

Ship_deploy_horiz_3.png - image for ship size (3,1) when deployed horizontally

Ship_deploy_horiz_4.png - image for ship size (4,1) when deployed horizontally

Ship_deploy_horiz_5.png - image for ship size (5,1) when deployed horizontally

Ship_deploy_vert_1.png - image for ship size (1,1) when deployed vertically.

Ship_deploy_vert_2.png - image for ship size (1,2) when deployed vertically.

Ship_deploy_vert_3.png - image for ship size (1,3) when deployed vertically.

Ship_deploy_vert_4.png - image for ship size (1,4) when deployed vertically.

Ship_deploy_vert_5.png - image for ship size (1,5) when deployed vertically.

Splash.png – image set for splash animation (**Unused**).

Splashback.png – Background for splash screen.

Swingameani.png – image set for SwinGame animation (**Unused**)

**Other:**

Highscores.txt – contains highscore data which can be overwritten as well as loaded.

SwinGame.icns

SwinGame.ico – SwinGame icon.
