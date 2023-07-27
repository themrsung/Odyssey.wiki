# RotationBuilder
[RotationBuilder](https://github.com/themrsung/Odyssey/blob/master/OdysseyLibs/src/main/java/civitas/celestis/util/RotationBuilder.java)
is a builder class provided by Odyssey for the easier instantiation of rotation quaternions.

## Instantiation
The building sequence is started by obtaining an instance of `RotationBuilder`.
This can be achieved by either calling a constructor, or using the static getter `RotationBuilder#fromAxisAngle(Vector, double)`.

    RotationBuilder.fromAxisAngle(Vector.POSITIVE_Y, Math.toRadians(12));
    new RotationBuilder(); // Starts with no rotation

## Modification
Rotation can be added by calling any of the modifier methods.
All methods return `this`, and can be chained together.

    new RotationBuilder().addYawDegrees(34).addPitchDegrees(-33).addRollDegrees(12);

## Building
Once you have finished building the rotation, simply call `RotationBuilder#build()` to obtain your rotation quaternion.

    final Quaternion rq = new RotationBuilder().build(); // This will assign the identity quaternion

## Usage
This is all designed to be written in one line.

    final Vector v = new Vector(1, 2, 3);
    final Vector p = v.rotate(RotationBuilder.fromAxisAngle(Vector.POSITIVE_Y, Math.toRadians(23)).addRollDegrees(-11).build());