# Vector2
[Vector2](https://github.com/themrsung/Odyssey/blob/master/OdysseyLibs/src/main/java/civitas/celestis/number/Vector2.java)
is a number class with two component scalar values which use the type `double`.
The term "vector" refers to the 2D vector `Vector2` within this page.

Vectors can represent any type of two-dimensional spacial data including coordinates.
Vectors are also used as the base building block of Odyssey UI components which require non-integer input.

## Immutability
To ensure its usability as a data class, vectors are designed to be immutable.
Re-instantiation is required for modification of its values.

## Constraints
For flawless physics calculations, non-finite values are not allowed as parameters.
This is enforced in the constructor of `Vector2`.

## Instantiation
An instance of `Vector2` can be obtained by defining its 2 component scalars.

    final Vector2 v = new Vector2(13, 24);
    // Defines a new vector with x = 13, y = 24

## Methods
This section summarizes the most commonly used methods in `Vector2`.

### Magnitude
The magnitude of a vector can be obtained by either calling `Vector2#magnitude()` or `Vector2#magnitude2()`.
The former invokes `Math.sqrt(double)`.

    final double magnitude = v.magnitude();
    final double m2 = v.magnitude2();

### Arithmetic
Vectors support both vector-scalar and vector-vector arithmetic.

    final Vector2 v = new Vector2(1, 2);
    final Vector2 p = new Vector2(3, 4);

    final Vector2 sum = v.add(p);
    final Vector2 diff = v.subtract(p);
    final Vector2 product = v.multiply(p);
    // Vector2 multiplication uses complex number multiplication to get the product
    
    final Vector2 q = p.multiply(4);


### Normalization
Vectors can be normalized by calling `Vector2#normalize()`.
This does not invoke `Math.sqrt(double)`, but uses the [fast inverse square root](https://en.wikipedia.org/wiki/Fast_inverse_square_root)
to calculate its return value.

    final Vector2 normalized = v.normalize();

### Rotation
Vectors can be rotated by providing the amount of rotation in radians as a `double`.
Positive values translate to counter-clockwise rotation.

    final Vector2 rotated = Vector2.POSITIVE_Y.rotate(Math.toRadians(45));

### Distance
The distance between two vectors can be obtained by either calling `Vector2#distance(Vector2)` or `Vector2#distance2(Vector2)`.
The former returns the actual distance, while the latter returns the squared distance.

The actual distance invokes `Math.sqrt(double)`.

    final double distance = v.distance(p);
    final double d2 = v.distance2(p);

The squared distance can be used for comparison as long as the other term is squared as well.

## Constants
This section lists all constants defined in `Vector2`.

- `ZERO = new Vector2(0, 0)`
- `POSITIVE_X = new Vector2(1, 0)`
- `POSITIVE_Y = new Vector2(0, 1)`
- `NEGATIVE_X = new Vector2(-1, 0)`
- `NEGATIVE_Y = new Vector2(0, -1)`
