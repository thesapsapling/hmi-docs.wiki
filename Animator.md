# Animator

`animator` is a built in HMI class that lets you move model parts (quads)

## Existing animator methods

#### `animator:moveX(indexStart, indexEnd, amount)`
Moves all quads within the given index range along the X axis by the specified amount

#### `animator:moveY(indexStart, indexEnd, amount)`
Moves all quads within the given index range along the Y axis by the specified amount

#### `animator:moveZ(indexStart, indexEnd, amount)`
Moves all quads within the given index range along the Z axis by the specified amount

#### `animator:rotateX(indexStart, indexEnd, amount)`
Rotates all quads within the given index range around the X axis by the specified degrees

#### `animator:rotateY(indexStart, indexEnd, amount)`
Rotates all quads within the given index range around the Y axis by the specified degrees

#### `animator:rotateZ(indexStart, indexEnd, amount)`
Rotates all quads within the given index range around the Z axis by the specified degrees

#### `animator:rotateX(indexStart, indexEnd, amount, x, y, z)`
Rotates all quads within the given index range around the X axis by the specified degrees using the given pivot point

#### `animator:rotateY(indexStart, indexEnd, amount, x, y, z)`
Rotates all quads within the given index range around the Y axis by the specified degrees using the given pivot point

#### `animator:rotateZ(indexStart, indexEnd, amount, x, y, z)`
Rotates all quads within the given index range around the Z axis by the specified degrees using the given pivot point

#### `animator:scale(indexStart, indexEnd, x, y, z)`
Scales all quads within the given index range using the specified X, Y, and Z scale factors

Clears all queued poses from the animator
