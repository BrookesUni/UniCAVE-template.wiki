1.1 Overview
UniCAVE is a plugin for Unity 3D designed to facilitate the development of immersive virtual reality (VR) environments on multiple display systems. Unity does not directly support the CAVE system, so a third-party plugin is needed. There exists a commercial plugin called MiddleVR; however it is very expensive. 

As part of the CAVEPET project, a template was created to aid the development of projects for the CAVE system. A GitHub repository is available under the Brookes account [BrookesUni/UniCAVE-template](https://github.com/BrookesUni/UniCAVE-template).

This version of UniCave works on the Brookes cave in UniView mode. For Multiview mode multiple CAVE objects would be required in the scene (to allow for viewers being in different positions) and this is not implemented yet.

There is existing documentation for UniCAVE; however, Brookes' template is updated to the newest version of networking for Unity, and some of the information is not valid ([link](https://widve.github.io/UniCAVE/)). 


The structure of the template is as follows:
OpenGLDLL DLL (Dynamic-Link Library) files associated with OpenGL (Open Graphics Library).
“Python-Cluster-Launcher” Python script for running UniCAVE locally for testing
“ClusterLauncher.py” python script to run UniCAVE locally
“config.yaml” config file that holds information about the UniCAVE, there is a need to edit the “build-path” config and edit the IP address to the local IP address
“start-cave” Python script for starting the UniCAVE in CAVE. This requires the Antycip launcher to be running on all machines (which it should be by default)
“start-uniCAVE.py” python script to run UniCAVE
“start-uniCAVE-UI.py” python script to run UniCAVE with UI (not thoroughly tested)
“config.yaml” config file that holds information about the CAVE setup, 
“UnityUniCAVE” Unity project with UniCAVE plugin
“Assets” 
“Prefabs” 
“Brookes-CAVE.prefab” Virtual representation of the Brookes CAVE used for camera and network settings. here should be  no need to edit any configs
“Brookes-Network Manager.prefab” Creates Server-Client connection between Host and Image Generators (IGs)
“MoveCaveController.prefab” A prefab that enables navigation within the VE 
“SceneManager.prefab” A prefab that is used to change scenes
“Scenes”
“CAVE-00.unity” A starting unity scene, loads another Unity scene
“CAVE-01-Tuscany.unity” A demo scene with the Tuscany environment
“Scripts”
“UniCAVE” A folder with scripts needed to run UniCAVE
“DontDestroyOnLoad.cs” Objects with this script won’t be destroyed; it is needed when the scene changes
“MovementController.cs” A script that takes input from the controller (or keyboard) and changes the position of the CAVE prefab in the scene, which creates the effect of the person within the CAVE moving around the environment
“UnicaveSceneManager.cs” A script used for changing scenes
“UniCAVE”  A folder with other UniCAVE-related assets
“UniCAVE-Tuscany” Free 3D assets for UniCAVE found in the [link](https://widve.github.io/UniCAVE/pages/downloads.html)
“Build” Folder where the UniCAVE project is created; it is required by the Unity build system.  

1.2 Getting Started with a Template
You are ready to start after cloning the template from Brookes's GitHub repository. Open the UnityUniCAVE project in Unity with the correct version. CAVE-00 is a starting scene from which other scenes can be loaded; in the case of the template, it is CAVE-01-Tuscany. You can change this by going to the SceneManager object and changing the Scene Asset in Unicave Scene Manager.
 
Unicave Scene Manager is a singleton, and only one can exist in the scene at the same time. Most of the development is like any other Unity project except that the objects must be synchronised between Host and IGs. [Unity Netcode ](https://unity.com/products/netcode)is used for synchronisation. It works like an online game with one server and six clients connected to it, except that the clients do not do anything except render their viewpoints.