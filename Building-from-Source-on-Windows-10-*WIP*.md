First, you will need to have built or..."installed"...the Urho3D Game Engine on your PC/Laptop. Please follow this link: (https://github.com/urho3d/Urho3D/wiki/Setting-up-Urho3D-on-Windows-with-Visual-Studio) to the official build guide, its super helpful so do not skip anything.

First, Download the OSP source code and extract it to the directory of your choice, I made a folder called OSPMaster and placed all the files(bin, src, tests, CMakeLists.txt, etc.) in there. 

You should have to folders with Urho3D in it, the built one which you created for the system variable, and the source code downloaded from their GitHub. We want to use the source code folder, it will look like this. 

![Urho Folder](https://user-images.githubusercontent.com/49174146/55488861-d1b70f00-55fe-11e9-9021-6f03810db8a7.png)

Copy the CMake folder and paste it into the OSP source code folder. It will then look like this:

![OSPFolder](https://user-images.githubusercontent.com/49174146/55488788-b3e9aa00-55fe-11e9-8c3b-fa7f446a4b22.png)

Great, Now we need to build that code to a usable form, I am using VS 15 2017 for this. 

Create a folder called OSPVS or something like that, then open up CMake GUI. 

setup your "Where is the source Code" and "Where To build" so it looks like this:

![CmakeGui](https://user-images.githubusercontent.com/49174146/55489075-42f6c200-55ff-11e9-88f1-bc80ae0437b0.png)

Next, hit configure. Something like this will show up, but highlighted in red...THIS IS OK! Make sure all of the values have a check in the box and hit configure again and then hit generate, it will look like this. 

![GUIContinued](https://user-images.githubusercontent.com/49174146/55489319-b567a200-55ff-11e9-8d9c-3c1c0000105f.png)

Congratulations! you built our source code! Lets move on to opening in Visual Studio.