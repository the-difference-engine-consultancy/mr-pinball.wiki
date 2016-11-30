————————————————————————————————————————
Getting Started
————————————————————————————————————————

Download/Install Unity 5 Engine https://store.unity.com/?_ga=1.214416798.86343493.1464050365 free version for development

Download Vuforia SDK for Unity at https://developer.vuforia.com/downloads/sdk

In the Vuforia Developer Portal click on the develop tab.

Click Add License Key
-set as development for now.
-Copy the license key.

Click on the target manager tab.
-add a database
-select the database created.
-click add target to add target image for tracking.
-click download database and select unity.

————————————————————————————————————————
Using Unity
————————————————————————————————————————

The Unity Editor is broken up into a few main windows.

-Scene - Window where you setup objects.
-Game - Window that displays what the main camera/ar camera see.
-Hierarchy - Contains the list of all the objects that you have placed in the scene.
-Project - Contains your asset files (scripts, scenes, images, prefabs, …..etc)
-Inspector - Allows for you to modify game objects by adding components.
-Console - Shows the errors and other data.

————————————————————————————————————————
Using Unity and Vuforia
————————————————————————————————————————

Create a new project in Unity
-Execute the Vuforia SDK for Unity
-Execute the database of target images that were downloaded.

-After executing the Vuforia SDK there should be a Vuforia folder located in the Assets folder of the project window.
Inside the Vuforia folder is a Prefab folder that has ARCamera and ImageTarget.
You can drag and drop those prefabs into the Scene window.
Select the ARCamera from the Hierarchy window and in the Inspector, Vuforia Behaviour, App License Key field, paste your Vuforia license key there.
Make sure that in the Database Load Behaviour, Load Database field and Active field are checked.
Select the ImageTarget from the Hierarchy window and in the inspector in Image Target Behaviour, select the database and the image target that you want to be tracked.

After those two things are set up you can begin building or placing the things that you want to be displayed in AR.

The objects that you want in AR should be parented to the ImageTarget object. (Nested)