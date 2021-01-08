# Vector(x[, y])
The Vector class is what is used for positioning and sizing entities.
## Arguments
* [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `x` - The x value of the Vector.
* [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `y` - The y value of the Vector. Defaults to the `x` value if not specified.
## Properties
* [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `Vector[0]`, `Vector.x`, `Vector.w` - All relate to the X value, or first value of the Vector.
* [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `Vector[1]`, `Vector.y`, `Vector.h` - All relating to the Y value, or the second value of the Vector.
* Vector `copy` - Creates a new instance of the vector and returns it.
* [array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) `array` - Converts the Vector into array format `[x, y]`.
* [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) `object` - Converts the Vector into object format `{x: x_value, y: y_value, w: x_value, h: y_value}`.
* [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `magnitude` - Returns the magnitude of the Vector, which is the distance from `(0, 0)`.
## Functions
* Vector `<Vector>.set(x[, y])` - Set the X and Y value of the Vector.
  * [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `x` - The new X value for the Vector.
  * [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `y` - The new Y value for the Vector.
* Vector `<Vector>.add(b)` - Adds Vector `b` to the `<Vector>` you called it on.
  * Vector `b` - The Vector to add to this `<Vector>`.
* Vector `<Vector>.sub(b)` - Subtracts Vector `b` from the `<Vector>` you called it on.
  * Vector `b` - The Vector to subtract from this `<Vector>`.
* Vector `<Vector>.mult(b)` - Multiplies the current `<Vector>` and Vector `b`.
  * Vector `b` - The Vector to multiply this `<Vector>` by.
* Vector `<Vector>.dib(b)` - Divides the current `<Vector>` from Vector `b`.
  * Vector `b` - The Vector to divide this `<Vector>` by.
* [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `<Vector>.dot(b)` - Gets the dot product of the current `<Vector>` and Vector `b`. The dot product is the sum of the `x`s multiplied and the `y`s multiplied.
  * `Vector `b` - The Vector to get the dot product from.
* Vector `<Vector>.rotate(angle[, origin]) - Rotates the current `<Vector>` around the `origin` (if defined) by `angle` degrees.
  * [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `angle` - The angle in degrees to rotate the vector by.
  * Vector `origin` - The origin of rotation. Defaults to `(0, 0)`.
## Class Functions
* [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `Vector.distance(a, b)` - Returns the distance between Vectors `a` and `b`.
  * Vector `a` - The starting point.
  * Vector `b` - Where to measure to from the starting point.
* Vector `Vector.rotate(vec, angle[, origin])` - Creates a new vector rotated around a certain point.
  * Vector `vec` - The vector to make non-destructive transformations to.
  * [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) `angle` - The angle in degrees to rotate by.
  * Vector `origin` - The origin point to rotate around. Defaults to `(0, 0)`.
# Example #1: 
```javascript
let myBox = new Box();
myBox.pos = new Vector(6);
myBox.size = new Vector(500);
myBox.cornerRadius = 16;
```
### Output:
![Example](https://nubstoys.xyz/gfd/vector_example_1.png)
# Example #2:
```javascript
let boox = new Box();
boox.pos = new Vector(128, 256);
boox.size = new Vector(boox.pos.w/2);
boox.cornerRadius = 16;
```
### Output:
![Example](https://nubstoys.xyz/gfd/vector_example_2.png)