# M (matrix & math utilities)

#### `M.PI`
Mathematical constant PI (3.1415927...)

#### `M:push(matrices)`
Pushes the current matrix state onto the stack

#### `M:pop(matrices)`
Pops the last matrix state from the stack

#### `M:scale(matrices, x, y, z)`
Scales the current matrix by the given X, Y, and Z factors

#### `M:moveX(matrices, amount)`
Translates the matrix along the X axis by the given amount

#### `M:moveY(matrices, amount)`
Translates the matrix along the Y axis by the given amount

#### `M:moveZ(matrices, amount)`
Translates the matrix along the Z axis by the given amount

#### `M:translate(matrices, x, y, z)`
Translates the matrix by the given X, Y, and Z values

#### `M:rotateX(matrices, amount)`
Rotates the matrix around the X axis by the given degrees

#### `M:rotateY(matrices, amount)`
Rotates the matrix around the Y axis by the given degrees

#### `M:rotateZ(matrices, amount)`
Rotates the matrix around the Z axis by the given degrees

#### `M:rotateX(matrices, amount, x, y, z)`
Rotates the matrix around the X axis by the given degrees using the specified pivot point

#### `M:rotateY(matrices, amount, x, y, z)`
Rotates the matrix around the Y axis by the given degrees using the specified pivot point

#### `M:rotateZ(matrices, amount, x, y, z)`
Rotates the matrix around the Z axis by the given degrees using the specified pivot point

#### `M:sin(a)`
Returns the sine of the given angle (in radians)

#### `M:cos(a)`
Returns the cosine of the given angle (in radians)

#### `M:clamp(a, min, max)`
Clamps the value between the specified minimum and maximum

#### `M:floor(a)`
Returns the largest integer less than or equal to the value

#### `M:abs(a)`
Returns the absolute value

#### `M:lerp(a, start, end)`
Linearly interpolates between start and end using factor `a` (0.0–1.0)

#### `M:pow(a, b)`
Returns `a` raised to the power of `b`

#### `M:ceil(a)`
Returns the smallest integer greater than or equal to the value

#### `M:round(a)`
Rounds the value to the nearest integer

#### `M:shear(matrices, shearX, shearY, shearZ)`
Applies a shear transformation to the current matrix using the given X, Y, and Z shear factors
