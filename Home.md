**Setup**

+ Download/Install Unity 5 Engine https://store.unity.com/?_ga=1.214416798.86343493.1464050365 free version for development  

+ Download Vuforia SDK for Unity at https://developer.vuforia.com/downloads/sdk  

+ In the Vuforia Developer Portal click on the develop tab.  

+ Click Add License Key -set as development for now. -Copy the license key.  

+ Click on the target manager tab. -add a database -select the database created. -click add target to add target image for tracking. -click download database and select unity.  

**With Vuforia Unity Package installed and Image Database Imported.**

Main Scene:  
1) Main Camera in Unity is replaced with the ARCamera from "/Assets/Vuforia/Prefabs"  
+ Select the ARCamera from the hierarchy.  
+ In the Inspector tab of ARCamera  
+ go to Vuforia Behaviour (Script) and fill in your app license key.  
+ go to Database Load Behaviour (Script) and select the database and select activate.  

2) ImageTarget prefab from "/Assets/Vuforia/Prefabs" is placed into the scene.  
+ Select ImageTarget from the hierarchy  
+ In the Inspector tab of ImageTarget  
+ go to Image Target Behaviour (Script) set the database and set the image.  

**Creating the pinball game.**

3) Build out the walls using cubes.
+ When all the walls are in place remove the mesh renderer.