Unlike TechViz, the host does not constantly send the state of the scene to the IGs. Each IG runs its own copy of the scene. The Network Object and NetworkTransform components must be used to ensure that these copies are (or look) the same. 

An example of a network object can be found in Brookes-CAVE prefab -> Head. The head object has Network Object and Network Transform, which synchronise the position of the head between the Host and IGs so that the images can be correctly created on the walls. 

An example of how it can be synchronised with RPC calls can be found in MainMenu.cs. For the RPC calls to work, the object containing the Script must have a NetworkObject component. 
