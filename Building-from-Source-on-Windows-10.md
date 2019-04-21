First, you will need to have built or..."installed"...the Urho3D Game Engine on your PC/Laptop. Please follow these links: 

First: (https://github.com/urho3d/Urho3D/wiki/Compiling-Urho3D-on-Windows)

Then: (https://github.com/urho3d/Urho3D/wiki/Setting-up-Urho3D-on-Windows-with-Visual-Studio) 

These are the official build guide(s), its super helpful so do not skip anything.

Before proceeding, please make sure that the URHO-3dHOME variables are set like in the below picture:
![User_Variables](https://user-images.githubusercontent.com/49174146/56464527-c82cf580-63b9-11e9-8685-075c1160b69e.png)

First, Download the OSP source code and extract it to the directory of your choice, I made a folder called OSPMaster and placed all the files(bin, src, tests, CMakeLists.txt, etc.) in there. 

You should have two folders with Urho3D in it, the built one which you created for the system variable, and the source code downloaded from their GitHub. We want to use the source code folder, it will look like this. 

![Urho Folder](https://user-images.githubusercontent.com/49174146/55488861-d1b70f00-55fe-11e9-9021-6f03810db8a7.png)

Copy the CMake folder and paste it into the OSP source code folder. It will then look like this:

![OSPFolder](https://user-images.githubusercontent.com/49174146/55488788-b3e9aa00-55fe-11e9-8c3b-fa7f446a4b22.png)

Now in CMakeLists.txt:
Set the variable URHO3D_HOME to the build directory of your Urho3d engine, and URHO3D_SRC to the source directory.
These can be the same folder, or different folders.

If you don't set these variables, then CMake will pick them up from the URHO3D_HOME environment variable. Note: URHO3D_SRC is not a recognized environment variable.

Set them with cmake on the command line like such: cmake ../my-source -DURHO3D_HOME=/path/to/urho/build/dir -DURHO3D_SRC=/path/to/urho/src

Great, Now we need to build that code to a usable form, I am using VS 15 2017 for this. 

Create a folder called OSPVS or something like that, then open up CMake GUI. 

setup your "Where is the source Code" and "Where To build" so it looks like this:

![CmakeGui](https://user-images.githubusercontent.com/49174146/55489075-42f6c200-55ff-11e9-88f1-bc80ae0437b0.png)

Next, hit configure. Something like this will show up, but highlighted in red...THIS IS OK! 

![image](https://user-images.githubusercontent.com/49174146/55516790-55dbb780-563c-11e9-8948-8161d9581bfa.png)

Make sure all of the values have a check in the box WARNING URHO_PACKAGING MUST BE DISABLED!!!! 

and hit configure again and then hit generate, it will look like this. 

![image](https://user-images.githubusercontent.com/49174146/55516826-6db33b80-563c-11e9-9728-4b1da9e12396.png)

Congratulations! you built our source code! Lets move on to opening in Visual Studio.

Navigate to where you built your binaries, I am going to go to the OSPVSBuild folder.

Inside you will find a OpenSpaceProgram.sln file, open it in Visual Studio 2017.

It will look like this.

![image](https://user-images.githubusercontent.com/49174146/56464704-61114000-63bd-11e9-81a1-e28cace6ee9d.png)

Finally, right click the OSP folder and > "Set as startup project"

Next right click the "Solution 'OpenSpaceProgram'(4 Projects)" and click build. (ctrl+shift+b)(as demonstrated below).

![image](https://user-images.githubusercontent.com/49174146/56464733-1643f800-63be-11e9-94cb-08f32c675a5c.png)

Go ahead and build the solution and now it should work!

Click F5 or click the Windows Debugger with the play button icon to play the game!