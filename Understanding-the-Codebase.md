# Directories

> * **bin** - Contains the executable when built, and resource folders accessible by the application.
>   * **CoreData** - Core resources used by Urho3D. Copied directly from Urho3D and trimmed down. Don't mess with this folder.
>   * **Data** - Folder for resources necessary for OSP to operate, or temporary resources for development purposes. Contains many assets left over from Urho3D (remove them soon), and assets that belong in the Default folder.
>   * **OSPData** - Folder for addons. Each folder in here is used as a resource path.
>     * **Default** - Resources for the default game. Any asset related to Parts, the Editor, UI, Planets, etc, goes here.
> * **src** - The C++ source code.

# The Source Code

TODO

## Where the important action happens

### 1. On Execute

The program starts in main.cpp as always. The main function is generated at the bottom of the file with `URHO3D_DEFINE_APPLICATION_MAIN`.

* A new `OSPApplication` is created
* Its `Start()` method is called.
  * Setup UI and Loading screen
  * Initialize the **`OspUniverse`** named `m_osp`.
  * Add an empty scene
  * Setup AngelScript Subsystem
  * List folders in **OSPData**
  * Ask the OspUniverse to process all the directories

### 2. Processing directories

In OspUniverse, each directory in OSPData is scanned for resources in the `process_directory` function. Parts and scripts are loaded here. More functionality should be added to make this class more useful. So far, it does the following:

* Load Parts:
  * Recursively scan the **Parts** folder for any .sturdy.gltf files.
  * Start loading them in the background as `GLTFFile` resources.

* Load scripts:
  * Scan the top level of **Scripts** for any .as files.
  * Start loading them in the background as `ScriptFile` resources.
    * If a script has a `loaded()` function, then it is called immediately after it's loaded.

### 3. Main.as is Loaded

*Unintentionally, Main.as is loaded last. Add some "all loading finished" function some day.*

Once Main.as is finished loading, its `loaded()` function is called. 

* Load MenuUI from `bin/Data/UI/MenuUI.xml`, and add it to the root UI.
* Start listening to when the DO SOMETHING WITH ROCKETS is pressed

### 4. The Editor scene

*The editor is in the process of being beefed up. Everything right now is shoved into Main.as. Putting too much details here wouldn't be that useful. Generally, the following happens:*

* Editor Scene is loaded from `bin/Data/Scenes/VAB.json`
* Parts list UI is loaded from `bin/Data/UI/AssemblyUI.xml`
* Buttons are added for the parts previously loaded

### 5. SPACE is pressed

*`osp.debug_function(StringHash("create_universe"));` can be found in construct_keydown of Main.as*

This is where the virtual universe is really created.

* The craft just built is combined into a single rigid body (solidify_prototype())
* Call `OspUniverse::debug_function` with "create_universe"
  * Define a new "solar system" of just a single planet
  * Create a `PlanetTerrain` associated with that new planet
  * Create a large temporary sphere collider, as planet collisions aren't there yet
  * Create an **`ActiveArea`** located just above the planet

## Important Classes

### OSPUniverse

Handles lots of the beefy stuff. TODO

### ActiveArea

An ActiveArea is a component that can be added to a Scene. A single Scene cannot represent an entire solar system a couple astronomical units wide. ActiveArea acts like a small window into the large virtual universe defined elsewhere. ActiveArea handles floating origin, and should determine which objects are close enough to the viewer, so that they should appear on the scene. It should also be possible for the application to handle multiple active areas (multiple far-away crafts active simultaneously). 