### Setup

+ Download/Install Unity 5 Engine https://store.unity.com/?_ga=1.214416798.86343493.1464050365 free version for development  

+ Download Vuforia SDK for Unity at https://developer.vuforia.com/downloads/sdk  

+ In the Vuforia Developer Portal click on the develop tab.  

+ Click Add License Key  
-set as development for now.  
-Copy the license key.  

+ Click on the target manager tab.  
-add a database  
-select the database created.  
-click add target to add target image for tracking.  
-click download database and select unity.  

## With Vuforia Unity Package installed and Image Database Imported.

### Main Scene:  
1) Main Camera in Unity is replaced with the ARCamera from "/Assets/Vuforia/Prefabs"  
+ Select the ARCamera from the hierarchy.  
+ In the Inspector tab of ARCamera  
-go to Vuforia Behaviour (Script) and fill in your app license key.  
-go to Database Load Behaviour (Script) and select the database and select activate.  

2) ImageTarget prefab from "/Assets/Vuforia/Prefabs" is placed into the scene.  
+ Select ImageTarget from the hierarchy  
+ In the Inspector tab of ImageTarget  
-go to Image Target Behaviour (Script) set the database and set the image. 

### UploadScores Scene  
1) Setup canvas with an input field  

2) Create LeaderboardController - (New GameObject)  
+ Attach WWWLeaderBoard Script and set input field  

### Restart Scene  
1) Setup canvas with text field and buttons  

2) Create ScoresController - (New GameObject)  
+ Attach GetScores script and set the text field

## ----------Game Objects Start----------  
1) Wall (Cube)  
+ Box Collider 2D with bounce material  
+ Rigid Body 2D with bounce material  
+ Remove mesh renderer

2) Bumper (Sphere)  
+ Circle Collider 2D with bounce material
+ Rigid Body 2D with bounce material  
+ Remove mesh renderer
+ Audio Source
+ Bumper Controller Script

3) Left/Right Flipper  
+ Rigid Body 2D
+ Box Collider 2D with Bounce material
+ Hinge Joint 2D - uses motor and angle limits

5) Boundary (Cube)  
+ Rigid Body 2D, isTrigger is checked  
+ Boundary Script  
+ Remove mesh renderer

6) Spawn (Game Object - no components)  
+ Just used as a point reference for the ball to spawn  

7) Game Controller  
+ Game Controller Script

## ------------Game Objects End------------

## --------------Scripts Start--------------  
1) Boundary Script  
+ Destroys any game object that touches the object it is attached to.  

2) BumperController Script  
+ Takes in the GameController  
+ Takes in Audio clip  
+ Triggers Audio clip on collision  
+ Triggers AddScore on collision  

3) GetScores Script  
+ Does JSON request to get scores from server  

4) Exit Script  
+ Exits the app  

5) ButtonUI Script  
+ Hides/Shows UI buttons if tracking image is found  
+ Attach to ImageTarget object  

6) SceneTransition Script  
+ Changes scene to specified scene

7) WWWLeaderboard Script  
+ Does a post of score to server

8) Game Controller Script  
+ Contains the score tracking  
+ Contains lives tracking
+ Contains flipper movement  

## --------------Scripts End--------------  

## Create the pinball game on top of the image using GameObjects and Scripts  