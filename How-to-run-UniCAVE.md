Prerequisite
Locate the UniCAVE folder
There is a shared folder between Host and all IGs.
Display mode in SystemCommander is set to Uniview
If “overwrite_build” in config.yaml is True 
“Build_folder_destination” exists (can be empty)
“Build_folder_origin” exists (needs to have a unity build files inside)
The build folder in the “build_folder_destination” will be overwritten by the build folder in “build_folder_origin”
If “overwrite_build” in config.yaml is False 
Unity build files exist in the “build_folder_destination”
3.1 Python script explained
The python script to start the UniCAVE is located in start-cave folder. Files inside are as follows:
“config.yaml” file that hold configuration for starting Uni CAVE
“start-UniCAVE.exe” complied python script to exe
“start-UniCAVE.py” python script to start UniCAVE
“start-UniCAVE-UI.py” python script to start UniCAVE with UI (not fully tested)

3.2 Config.yaml
Example config.yaml
ig_shared_folder: "Y:/Build/"
build_folder_origin: "C:/unicave-brookes/UniCAVE2021/Build"
build_folder_destination: "//TVZ-HOST/SharedData/Build"
overwrite_build: True

“ig_shard_folder” - A folder on IG that is linked with “build_folder_destination”
“build_folder_origin” - A folder on Host machine where the Unity builds the executable
“build_folder_destination” - A folder on Host machine that is shared with IGs and where the build files will be moved from “Build_folder_origin”
“overwrite_build” - a True/False flag which determines if the build folder will be overwritten with new build from “build_folder_origin”

3.3 How to run
Make sure that the current version of the project is built in Unity (test running using the Play button does not build the project!)
Start IGs using “SystemCommander”
Start projectors using “SystemCommander”
Start “Vicon” software
Locate the UniCAVE folder
In the UniCAVE folder, there will be a folder called “start-cave”
Double-click “start-uniCave.exe” or run the python script “start-uniCave.py”