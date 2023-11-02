2.1 Vicon VRPN to Unity coordinates
One of the main challenges with making UniCAVE work was correctly translating the coordinates from Vicon to Unity. The UniCAVE plugin had an incorrect position and rotation translation, resulting in unnatural VR displayed. 
The script responsible for translating the Vicon VRPN to Unity coordinates is located in VRPN.cs and VRPNTrack.cs. 
(NB other people have had the same problem: you can see it in the first video on [this page](https://widve.github.io/UniCAVE/pages/media.html) where the line is bent and should be straight )


Unity | VRPN
-- | --
x | - z
y | - y
z | - x
