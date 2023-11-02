2.1 Vicon VRPN to Unity coordinates
One of the main challenges with making UniCAVE work was correctly translating the coordinates from Vicon to Unity. The UniCAVE plugin had an incorrect position and rotation translation, resulting in unnatural VR displayed. 
The script responsible for translating the Vicon VRPN to Unity coordinates is located in VRPN.cs and VRPNTrack.cs. 
(NB other people have had the same problem: you can see it in the first video on [this page](https://widve.github.io/UniCAVE/pages/media.html) where the line is bent and should be straight )


Position

Unity | VRPN
-- | --
x | - z
y | - y
z | - x

Rotation
Unity | VRPN
-- | --
x | - z
y | - y
z | - x
w* | w

2.2 Glasses are not working and flashing red led
If none of the glasses is working and flashing red, there is a need to restart the stereo transmitter at the base of the front projector. It is a small round device that should have two blue lights flashing on both sides. If it doesn’t, unplug and plug the cable again and check if the glasses work.

2.3 Tracking is not working
If the objects are undetected, and Vicon software looks like Fig 1, go to Vicon -> Objects and select the checkbox for each object.

2.4 Unity Build Error: "System.UnauthorizedAccessException: Access to the path 'C:\Users\..\lib_burst_generated.txt' is denied."
At some point during the development, this error appeared. To fix this error, go to Project Settings -> check off "Enable Burst Compilation" and "Enable Optimisations" 

2.5 Projector’s half-screen is pink
Restart the projector

2.6 Unity is not receiving the VRPN signal
Make sure that UDP Object Stream is enabled in the VICON TRACKER and that it is running.

2.7 Stereo 3D is not working
In the first couple of months of the development, 3D was without an inverse perspective. To fix it, there is a need to swap the eyes on the projector. Go to http://192.168.10.22:9999/#!/stereo on the host pc and toggle the “swap eyes”. 

2.8 IGs cannot communicate with Host PC
There was a situation where an internet connection was added to the Host machine, breaking the connections between the Host and the Clients. The host could send commands to clients to start the application; however, the clients could not connect with the host. To fix this problem, the firewall rule was added, which enabled the clients to connect to the host on a specific port. The firewall rule enabled the communication between Host and IGs on all ports using TCP and UDP. 

2.9 Delay in starting host and IGs
At the beginning of development, synchronisation between the Host and IGs was challenging. There was a connection timeout error where the Clients tried to connect to Host PC, but it was not ready. It resulted in clients trying to connect to Host before it was ready. In response, 20 seconds delay was introduced before sending a signal to IGs to start the connection. 


2.10 Outdated networking
The original template can be found on [GitHub](https://github.com/widVE/UniCAVE). The networking used in that template is outdated and requires an update. For the CAVEPET project, the networking was updated to use [Unity Netcode](https://unity.com/products/netcode). This decision ensured the template created could benefit from the newest Unity updates. After the UniCAVE plugin was updated, the core elements for session initialisation and Vicon objects synchronisation between the host and IGs. However, some features potentially need more reworking, primarily related to Joystick.

 2.11 Vicon cameras not visible in the software
If the Vicon software is running and does not show any cameras or objects in the software, it might be necessary to calibrate the cameras.