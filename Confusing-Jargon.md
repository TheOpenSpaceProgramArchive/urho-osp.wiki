### Craft, Spacecraft, Ship, Spaceship, Vessel, Vehicle
Yes

### Part
Describes a Node representing a fundamental building block of a vehicle, such as a Rocket Engine or Fuel tank.

### Part Prototype
A template for creating _Part Blueprints_ or _Physical Parts_. Part prototypes should be unique, and have no physics nor updating enabled. They are the direct result of loading _Sturdy files_.

### Part Blueprint
Disposable projections or clones of _Part Prototypes_, arranged in the CraftEditor to create _Craft Blueprints_.

### Physical Part
A _Part_ active in-game with physics, collision shapes, and _Machines_ enabled.

### Craft Blueprint
An arrangement of _Part Blueprints_ created in the CraftEditor. Craft Blueprints are indented to be the user's creations, and can be saved and loaded (not yet). They can be _solidified_ into _Physical Crafts_.

### Physical Craft
A _Craft_ active in-game with physics, collision shapes, and _Machines_ enabled.

### Sturdy file
File extension ".sturdy.gltf," normal glTF files with OSP-specific data describing Part Prototypes.

### Machine
A type of class that adds functionality to _Parts_. eg, The MachineRocket class turns paperweights into rocket engines; if MachineExplosive existed, it would turn paperweights into explosives.\

