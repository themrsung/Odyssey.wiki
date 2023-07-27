# Quaternion
[Quaternion](https://github.com/themrsung/Odyssey/blob/master/OdysseyLibs/src/main/java/civitas/celestis/number/Quaternion.java)
is a number class with four component scalars which use the type `double`.

Quaternions are used in mathematics for various applications,
but Odyssey only uses them to represent the rotation of 3D vectors.
All rotation in Odyssey is denoted using quaternions.

## Immutability
To ensure the usability as a data class, quaternions are designed to be immutable.
Re-instantiation is required to change any of its component values.

## Constratints
For the flawless computation of 3D rotation, non-finite values are not allowed as input values for a component scalar.
This is enforced in the constructor of `Quaternion`.

## Methods
This section summarizes the commonly used methods of `Quaternion`.

### Scaling
Assuming we're talking about rotation quaternions (quaternions with a magnitude of 1),
the scaling of a rotation cannot be achieved by calling `Quaternion#multiply(double)` since that would change the magnitude.

Instead, the quaternion must be converted to axis/angle notation to scale only the angle,
then converted back to quaternion form.

This is automatically handled in the method `Quaternion#scale(double)`.

    final Quaternion q = RotationBuilder.fromAxisAngle(Vector.POSITIVE_Y, Math.PI / 4).build();
    final Quaternion p = q.scale(0.1); // This scales down the rotation to 10%

### Rotation
Rotating a rotation quaternion can be achieved by right-multiplication.
Note that quaternion multiplication is non-commutative. (their order matters)

In order to rotate a rotation quaternion `q` by another rotation quaternion `p`,
the resulting quaternion `r = p * q`.

    final Quaternion q;
    final Quaternion p;

    final Quaternion r = p.multiply(q);

This is mostly handled automatically by built-in methods,
and you won't have to deal with actively rotating quaternions unless you're aiming to optimize the engine's base code.

You really shouldn't be listening to my advice if that's the case.

## Constants
This section lists the predefined constants in `Quaternion`.

- `ZERO = new Quaternion(0, 0, 0, 0)`
- `IDENTITY = new Quaternion(1, 0, 0, 0)`