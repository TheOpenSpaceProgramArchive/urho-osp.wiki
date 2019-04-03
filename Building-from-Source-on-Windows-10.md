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

Next, hit configure. Something like this will show up, but highlighted in red...THIS IS OK! 

![image](https://user-images.githubusercontent.com/49174146/55516790-55dbb780-563c-11e9-8948-8161d9581bfa.png)

Make sure all of the values have a check in the box WARNING URHO_PACKAGING MUST BE DISABLED!!!! 

and hit configure again and then hit generate, it will look like this. 

![image](https://user-images.githubusercontent.com/49174146/55516826-6db33b80-563c-11e9-9728-4b1da9e12396.png)

Congratulations! you built our source code! Lets move on to opening in Visual Studio.

Navigate to where you built your binaries, I am going to go to the OSPVSBuild folder.

Inside you will find a OpenSpaceProgram.sln file, open it in Visual Studio 2017.

It will look like this.

![image](https://user-images.githubusercontent.com/49174146/55489532-142d1b80-5600-11e9-9788-1ae2c757c9c8.png)

Next right click the "Solution 'OpenSpaceProgram'(5 Projects)" and click build. (ctrl+shift+b)

As of writing this, we have a few errors that need to be attended to in the windows build, lets go through them.

Delete the #include <Urho3D/Engine/Application.h> in PlanetWrenderer.h (it should be on line 10), this will fix a few errors but not all of them.

Next, go to line 100 and paste this in place of whats there already:

`UpdateRange(): m_start(Pow((int)2ul, (int)sizeof(buindex) * 8) - 1u), m_end(0)`

It will then look like this:

![image](https://user-images.githubusercontent.com/49174146/55489937-dda3d080-5600-11e9-81ec-14b42546af0d.png)


Almost done!

Finnaly, go to `PlanetTerrain.cpp` and add the following include:

add `#include <Urho3D/Core/Context.h>` in the top of PlanetTerrain.cpp

It will now look like this:

![image](https://user-images.githubusercontent.com/49174146/55490115-34a9a580-5601-11e9-934b-883ef56b1921.png)

Finnaly, right click the OSP folder and > "Set as startup project"

Go ahead and build the solution and now it should work!

Thank you to ab4daa on the Urho3D forums for helping me out with the errors! ~Josh