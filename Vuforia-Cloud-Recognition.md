Download the Core Features sample package from Vuforia. Import the package into your Unity project. You only need the Cloud Reco portion of the package. 

Create a cloud database in the Vuforia Target Manager. Upload a target and its metadata file (.txt), which contains the information you want returned.

In the Unity Editor, in the Image Target Behaviour Script component, change the “type” field to “Cloud Reco.” 
Add the Cloud Recognition prefab to your scene. Put in the Client Access Keys, which can be found in the cloud database in the Vuforia Target Manager.