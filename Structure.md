### Universe

So far, the only code that defines a solar system in urho-osp is in `SystemOsp::debug_function("create_universe")` in OSP.cpp. SystemOsp is a singleton that is suppose to handle in-game functionality, and is initialized before loading starts. Create_universe is called when space is pressed in the construction scene. When called, an `Urho3D::Node` is created named "SolarSystem" that has an `osp::AstronomicalBody` component.

AstronomicalBody inherits `osp::Satellite` which is a base class for anything orbiting or landed. AstronomicalBody differs by including planetary data, such as radius. SolarSystem is stored inside the "hidden scene" of SystemOsp.

The hidden scene is inactive, does not experience any updates, not rendered, and has no physics. It is there to store information on the universe and also stores the prototypes for parts. The player should not be able to interact with it directly.

Create_universe also adds an `osp::ActiveArea` to the current scene. The construction scene is just a typical Urho3D scene without anything special. Active Area turns it into a view of somewhere in the universe defined in the hidden scene, calculating gravity at that area, and (not yet implemented) floating point origin. The player should interact with this scene, and crafts are flown around here. An `osp::PlanetTerrain` is also added by create_universe, which gets data from an AstronomicalBody to construct into physical objects in the active area (heavily WIP). There can also be multiple Active Areas, being able to run multiple crafts that are located far away.