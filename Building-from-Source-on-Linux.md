Urho-OSP builds like any other Urho3D project. In case the procedures described here are not for you, refer to the Urho3D documentation:

 * [Building Urho3D library](https://urho3d.github.io/documentation/1.7/_building.html)
 * [Using Urho3D library](https://urho3d.github.io/documentation/1.7/_using_library.html)

### Linux:
**Requires packages used by Urho3D:** https://github.com/urho3d/Urho3D/wiki/Getting-started-in-Linux

**1.** Let's create and enter a new directory for OSP:
```bash
mkdir ~/OSP && cd ~/OSP
```
**2.** Clone `urho-osp` and the Urho3D game engine
```bash
git clone https://github.com/TheOpenSpaceProgram/urho-osp
git clone https://github.com/urho3d/Urho3D
```
**3.** Build and install Urho3D
```bash
cd Urho3D
cmake .
sudo make install
```
**4.** Copy `CMake` folder to the `urho-osp` cloned repository:
```bash
cp -r CMake ../urho-osp/CMake
```
**5.** Set the `URHO3D_HOME` environment variable in `.bashrc`:
```bash
echo 'export URHO3D_HOME="~/OSP/Urho3D"' >> ~/.bashrc && source ~/.bashrc
```
**6.** Build `urho-osp`:
```bash
cd ../urho-osp
cmake .
make
```
**7.** Play OSP 
navigate to the bin folder and open up a terminal.
```bash
cd ../urho-osp/bin
chmod +x OSP
./osp
```

