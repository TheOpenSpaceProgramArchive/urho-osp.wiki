I. Build Urho3D
  A. Open VS 2019
  B. Choose to clone from a repository
    1. Choose the link of the Urho3D repository from Github by clicking the green button on the repository homepage
    2. Choose an empty folder on your computer to store the Urho3D files
  C. Let the files download and let CMake do its magic
  D. Change the build configuration by selecting "Manage Configurations" in the drop down next to "x64-Debug (default)" at the top of the screen
  E. Click the green "+" on the left and select "x64-Release"
  F. In the "CMakeSettings.json window, find the heading called "CMake Variables and Cache"
    1. Click "Save and Generate CMake Cache to Load Variables" (errors may occur --- this is okay)
    2. If the output below only generated a line or two of a response, click the same button again
    3. Uncheck the variable URHO3D_PCH
    4. At the top right of the table of CMake values, click "Save to JSON"
    5. Click "Save and Generate CMake Cache to Load Variables" again, and another time if there is little output
  G. In the menu bar at the top of the screen, select "Build", and choose "Build All"
  H. Wait for the build to finish


II. Build OSP
  A. Open a new instance of VS 2019
  B. Choose to clone from a repository
    1. Choose the link of the urho-osp repository from Github by clicking the green button on the repository homepage
    2. Choose an empty folder on your computer to store the urho-osp files
  C. Let the files download and let CMake do its magic (errors might occur --- this is fine)
  D. Change the build configuration by selecting "Manage Configurations" in the drop down next to "x64-Debug (default)" at the top of the screen
  E. Click the green "+" on the left and select "x64-Release"
  F. In the "CMakeSettings.json window, find the heading called "CMake Variables and Cache"
    1. Click "Save and Generate CMake Cache to Load Variables" (errors may occur --- this is okay)
    2. If the output below only generated a line or two of a response, click the same button again
    3. Assign the value of URHO3D_SRC as the folder location of Urho3D used during the cloning of Urho3D from Github
    4. Take note of the assigned location of URHO3D_HOME in the table (to be used shortly)
    5. At the top right of the table of CMake values, click "Save to JSON"
    6. Click "Save and Generate CMake Cache to Load Variables" again, and another time if there is little output
G. Scrolling up a little bit, find the heading "Command Arguments"
    1. Under "CMake Command Arguments", type "-DURHO3D_HOME= -DURHO3D_SRC="
    2. Immediately after the first equal sign, paste the location of URHO3D_HOME that you found above
    3. Immediately after the second equal sign, paste the folder location of the Urho3D files
    4. Click "Save and Generate CMake Cache to Load Variables" again, and another time if there is little output
  H. In the menu bar at the top of the screen, select "Build", and choose "Build All"
  I. Wait for the build to finish
  J. In the output window of VS 2019 at the bottom of the screen, change "Show output from" to "Build"
  K. Take note of the install path that ends in "OSP.exe"
  L. Navigate to that path and you're all set! 