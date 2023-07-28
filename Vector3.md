# Vector
[Vector3](https://github.com/themrsung/Odyssey/blob/master/OdysseyLibs/src/main/java/civitas/celestis/number/Vector3.java)
is a number class which has three scalar components which use the type `double`.
Vectors can represent anything from coordinates to direction.

## Immutability
To ensure its usability as a data class, vectors are designed to be immutable.
This means its values cannot be changed after instantiation, and re-instantiation is required to change any value.

## Constraints
For flawless physics calculations, non-finite values are not allowed to be used as component values.
Non-finite values are defined as `Double#NaN`, `Double#POSITIVE_INFINITY`, and `Double#NEGATIVE_INFINITY`.
This is enforced in the constructor of `Vector`.

## Instantiation
In order to obtain an instance of `Vector3`, you can either call the constructor and define its three component values,
or start with an existing value and use a modifier method.

    final Vector3 v = new Vector3(1, 2, 3); // Define a new vector
    final Vector3 p = v.multiply(4); // Modify an existing vector

    // The values of v will not be changed after calling v.multiply()

## Methods
This section is a summary of all frequently used methods in `Vector3`.

### Magnitude
The magnitude of a vector can be obtained by either calling `Vector3#magnitude()` or `Vector3#magnitude2()`.
Using the former invokes `Math#sqrt(double)`, which can be computationally costly.

    final double magnitude = v.magnitude();
    final double m2 = v.magnitude2();

The squared magnitude is still proportional to the actual magnitude,
and can be used to compare vectors' relative magnitudes.

### Arithmetic
Vectors support vector-scalar and vector-vector arithmetic.

    final Vector3 v = new Vector3(1, 2, 3);
    final Vector3 p = new Vector3(4, 5, 6);

    final Vector3 sum = v.add(p);
    final Vector3 diff = v.subtract(p);
    final Vector3 cross = v.cross(p);
    final double dot = v.dot(p);

### Normalization
Vectors can be normalized to a unit vector by calling `Vector3#normalize()`.
This does not invoke `Math#sqrt(double)`, but uses the [fast inverse square root](https://en.wikipedia.org/wiki/Fast_inverse_square_root)
to calculate the return value.

    final Vector3 v = new Vector(2000, 3000, 5000);
    final Vector3 p = v.normalize();
    
    // The magnitude of p will be approximately 1

### Distance
You can get the distance between two vectors by calling `Vector3#distance(Vector3)` or `Vector3#distance2(Vector3)`.
Using the latter is recommended, as the former invokes `Math.sqrt(double)`.

    final double distance = v.distance(p); // Only use if absolutely necessary
    final double distance2 = v.distance2(p);

The squared distance can also be used to check if two vectors are at least some distance apart.

    final double min = 10;
    final boolean isApart = v.distance2(p) >= Math.pow(10, 2);
    
    // Square the other term to compare distances without calling Math.sqrt()

### Rotation
Vectors can be rotated by use of a rotation quaternion.
Rotation quaternions can be obtained by a [RotationBuilder](https://github.com/themrsung/Odyssey/wiki/RotationBuilder).

    final Quaternion rq; // Obtain a rotation quaternion by using a RotationBuilder
    final Vector3 v = new Vector3(10, 0, 0);
    final Vector3 p = v.rotate(rq);

## Constants
This section contains all predefined constants in `Vector3`.

- `ZERO = new Vector3(0, 0, 0);`
- `POSITIVE_X = new Vector3(1, 0, 0)`
- `POSITIVE_Y = new Vector3(0, 1, 0)`
- `POSITIVE_Z = new Vector3(0, 0, 1)`
- `NEGATIVE_X = new Vector3(-1, 0, 0)`
- `NEGATIVE_Y = new Vector3(0, -1, 0)`
- `NEGATIVE_Z = new Vector3(0, 0, -1)`