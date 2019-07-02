This is a guide on how to create parts for a severely incomplete game. Although there might be some tips, this is not a modelling tutorial.

### You will require:

 * A working urho-osp build
 * Blender 2.8

In case Blender 2.8 is not usable, use the glTF exporter with a stable version:
https://github.com/KhronosGroup/glTF-Blender-Exporter

## The .sturdy.gltf format

A convenient feature of urho-osp is that part data is stored in [glTF files](https://www.khronos.org/gltf/). The files have the extension `sturdy.gltf.` Parts can be created, edited, and viewed without the use of specialized software. The sturdy parts in `bin/OSPData/Default/Parts/*` can be dragged into online glTF viewers [like this](https://gltf-viewer.donmccurdy.com/). The "extras" categories of the glTF nodes are used for OSP specific data.

The [GLTFFile importer](https://github.com/Capital-Asterisk/Urho3D-glTFLoader) in this repository is not entirely complete. 

## Modelling

The only modelling guidelines for now, is to use metallic-roughness PBR materials, and try to keep the triangle count low.

This model was slightly inspired by the XLR-11. It is made of multiple objects, and will feature multiple engine plumes to demonstrate flexibility.

[[images/blender0.png]]

## Make it recognisable by OSP
1. Add an empty object, prefer the Arrows display type.
2. Position the empty to the center of mass of the model.
3. Rotate the empty so that -Y points forward, and Z points up (Y arrow going out of the nozzle).
4. Set the empty as the parent of all the objects in the model.
5. Rename the empty to a technical name with the prefix `part_`. This is the name it will be referred to in code.

[[images/blender1.png]]

Correction: The direction of the cone empty here is incorrect as the cone actually points backwards.

Add the following custom properties to the root empty. They should be self-explanatory:

| Property name | DataType    | Example                         |
|---------------|-------------|---------------------------------|
| country       | String      | United States                   |
| description   | String      | Elon's RP-1 powered Linear Beef |
| manufacturer  | String      | SpaceX                          |
| massdry       | Number (kg) | 22200                           |
| name          | String      | Falcon 9 Block 4                |

As simple as that, this can now exported into a .sturdy.gltf file.

[[images/screenshot1.png]]

### Adding Colliders

When brought to life as an OSP::Entity, the object just falls through the ground.

Colliders are defined by any node named with a prefix `col_`. Their transform is used, and shape specified by the `shape` custom property.

Supported shapes:
 * cube
 * cylinder
 * TODO 

1. Create a cube empty and name it something like "col_somethingCollider"
2. Add the right `shape` custom property
3. Rotate, translate, and scale the cube empty into place. For cylinders, make sure that Z points along the axis of the desired cylinder.
4. Parented it to the root empty

Note: Unfortunately, there is no cylinder empty for blender. It may help to parent a cylinder mesh to the empty to help visualize.

[[images/blender5.png]]

Using 4 identical cylinders, and 1 large cylinder.

[[images/screenshot2.png]]

In-game with CollisionShapes drawn

### Making it apply thrust

[link to a page on machines goes here]

Use a Machine class to add functionality to parts. They are defined under the the "machines" custom property.

The Blender interface has troubles interfacing with custom properties that are arrays or directories. Use the scripting console to set it.

TODO

```python

bpy.data.objects["part_hexelr"]["machines"] =
[
  {
    "type": "Rocket", # Use the MachineRocket class

    # Maximum used for Thrust and Efficiency factors defined later
    "maxPressure": 200000,
    "maxSignificantProximity": 1,
    "maxHeat": 1770,

    # Thrust or efficiency can vary 2 seconds after launch (not used)
    "timePeriod": 2,
    "loopTimePeriod": false,

    "baseThrust": 1000,
    "baseEfficiency": 300,

    # Factors that affect thrust
    "thrust": {
      "throttle": [0, 4, 80, 100], # thrust = thrust * 100% at max throttle
      "pressure": [100, 0], # thrust = thrust * 0% at max throttle
      "proximity": [140, 100], # Increased thrust when close to the ground (this isn't that important, ignore it)

      # The following are not entirely important
      "dotAcceleration": [100],
      "acceleration": [100],
      "time": [100],
      "mach": [100]
    },
    # Factors that affect efficiency
    "efficiency": {
      "pressure": [100, 50] # Reduced efficiency at higher pressures
    }
  }
]
```

### Exporting

 * Triangulate all meshes to properly export tangents for normal maps
 * Tick Export Extras
 * Use glTF Separate
 * File extension must be .sturdy.gltf
 * Must be in a `bin/OSPData/*/Parts` folder
