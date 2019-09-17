In the real world, our solar system is 4.5 billion kilometers in radius. Using meters, poor little floating points will have seizures trying to accurately represent an object in the solar system. So how would one handle a virtual world of such a scale?

## Current Implementation

Why not make a coordinate system that can scale down to the quantum level, but also be able to span lightyears? Well this is a working solution, I guess.

The universe is a n-ary tree, and the nodes are known as **`Satellite`** classes. So there exists a root Satellite in the "center of the universe," that has children, that also have children, that also have children, that also have children... **All positions are relative to parent**, there is **no global space**. Coordinates are in signed 64 bit ints, scale defined by parent's "precision" factor (explained later).

Simplified Satellite.h:

```cpp
class Satellite ...
{
...
protected:

    // Position relative to parent
    LongVector3 m_position;

    // The comment from the original file is pretty long, read below
    int m_precision = 10;

    // Position will be relative to this
    // Will be null for the root
    WeakPtr<Satellite> m_parent;

    // How deep this satellite is in the tree, or number of direct ancestors
    // Root Satellite will be 0
    unsigned m_depth = 0;
}
```

Relative positions between Satellites can be calculated by finding a common ancestor, implemented in `calculate_relative_position()`.

Satellites travelling through the universe can change parents to nearby objects for accurate results; something like this should be used for a patched conics implementation.

### Precision

Satellites control the precision of their children's coordinates, or how many 64-bit int increments is equal to a meter. Increasing precision decreases maximum space, decreasing precision increases maximum space. Precision of coordinates will always be a power of two, because that's what the robots like. Precision should be set to a high value for small planets with moons and landed crafts as children, and a low value for larger objects like stars containing planets.

The `m_precision` value is an exponent to 2. 

| m_precision | int units | Meters |
|-------------|-----------|--------|
| -3          | 1         | 6      |
| -2          | 1         | 4      |
| -1          | 1         | 2      |
| 0           | 1         | 1      |
| 1           | 2         | 1      |
| 2           | 4         | 1      |
| 3           | 8         | 1      |
| 4           | 16        | 1      |
| .. 10       | 1024      | 1      |

(10 is the default value)

Precision values are absolute and do not accumulate along ancestors.