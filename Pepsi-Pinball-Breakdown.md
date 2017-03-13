
**With Vuforia Unity Package installed and Image Database Imported.**

Main Scene:  
1) Main Camera in Unity is replaced with the ARCamera from "/Assets/Vuforia/Prefabs"  
   -Select the ARCamera from the hierarchy.  
    -In the Inspector tab of ARCamera  
     -go to Vuforia Behaviour (Script) and fill in your app license key.  
     -go to Database Load Behaviour (Script) and select the database and select activate.  
2) ImageTarget prefab from "/Assets/Vuforia/Prefabs" is placed into the scene.  
   -Select ImageTarget from the hierarchy  
    -In the Inspector tab of ImageTarget  
     -go to Image Target Behaviour (Script) set the database and set the image.  