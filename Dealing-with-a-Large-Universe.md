In the real world, our solar system is 4.5 billion kilometers in radius. Using meters, poor little floating points will have seizures trying to accurately represent an object in the solar system. So how would one handle a virtual world of such a scale?

## Current Implementation

Why not make a coordinate system that can scale down to the quantum level, but also be able to span lightyears? Well this is a working solution, I guess.

The universe is a n-ary tree, and the nodes are known as **`Satellite`** classes. Satellites can be anything like stars, planets, moons, spacecraft, asteroids, or even just a virtual reference frame. So there exists a root Satellite in the "center of the universe," that is the ancestor to all other Satellites. **All positions are relative their parent**, there is **no global space**. Coordinates are in signed 64 bit ints, scale defined by parent's "precision" factor (explained later). This system is separate from the game physics and scene system.

_Simplified Satellite.h:_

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

    // Pointers to Children that shouldn't spontaneously deallocate
    Vector< UniquePtr<Satellite> > m_children;

    // How deep this satellite is in the tree, or number of direct ancestors
    // Root Satellite will be 0
    unsigned m_depth = 0;
}
```

Relative positions between Satellites can be calculated by finding a common ancestor, implemented in `calculate_relative_position()`.

Satellites travelling through the universe (aka: spacecraft) can change parents to nearby objects for accurate results; something like this should be used for a patched conics implementation.

_A bad, but easy to understand example of a solar system. Red outlines being the maximum space around the objects._

[[images/figure_largeuniverse0.png]]

### Precision

Satellites control the precision of their children's coordinates, or how many 64-bit int increments is equal to a meter. Increasing precision decreases maximum space, decreasing precision increases maximum space. Precision of coordinates will always be a power of two, because that's what the robots like. Precision should be set to a high value for small planets with moons and landed crafts as children, and a low value for larger objects like stars containing planets. The values are absolute and do not accumulate along ancestors.

The `m_precision` value is an exponent to 2. 

| m_precision | int units | Meters |
|-------------|-----------|--------|
| -3          | 1         | 8      |
| -2          | 1         | 4      |
| -1          | 1         | 2      |
| 0           | 1         | 1      |
| 1           | 2         | 1      |
| 2           | 4         | 1      |
| 3           | 8         | 1      |
| 4           | 16        | 1      |
| .. 10       | 1024      | 1      |

(10 is the default value)

Calculations for relative positions can be optimized with adding m_precisions together and bit shifts or something. 

If you don't like this implementation then go to the Discord server and yell at Capital-Asterisk.