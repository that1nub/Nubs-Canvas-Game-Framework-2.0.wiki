# Vector(x[, y])
The Vector class is what is used for positioning and sizing entities.
## Arguments
* `x` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The x value of the Vector.
* `y` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The y value of the Vector. Defaults to the `x` value if not specified.
## Properties
* `Vector[0]`, `Vector.x`, `Vector.w` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - All relate to the X value, or first value of the Vector.
* `Vector[1]`, `Vector.y`, `Vector.h` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - All relating to the Y value, or the second value of the Vector.
* `copy` \<Vector> - Creates a new instance of the vector and returns it.
* `array` [\<array>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Converts the Vector into array format `[x, y]`.
* `object` [\<object>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Converts the Vector into object format `{x: x_value, y: y_value, w: x_value, h: y_value}`.
* `magnitude` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - Returns the magnitude of the Vector, which is the distance from `(0, 0)`.
## Functions
* `<Vector>.set(x[, y])` \<Vector> - Set the X and Y value of the Vector.
  * `x` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The new X value for the Vector.
  * `y` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The new Y value for the Vector.
* `<Vector>.add(b)` \<Vector> - Adds Vector `b` to the `<Vector>` you called it on.
  * `b` \<Vector> - The Vector to add to this `<Vector>`.
* `<Vector>.sub(b)` \<Vector> - Subtracts Vector `b` from the `<Vector>` you called it on.
  * `b` \<Vector> - The Vector to subtract from this `<Vector>`.
* `<Vector>.mult(b)` \<Vector> - Multiplies the current `<Vector>` and Vector `b`.
  * `b` \<Vector> - The Vector to multiply this `<Vector>` by.
* `<Vector>.div(b)` \<Vector> - Divides the current `<Vector>` from Vector `b`.
  * `b` \<Vector> - The Vector to divide this `<Vector>` by.
* `<Vector>.dot(b)` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - Gets the dot product of the current `<Vector>` and Vector `b`. The dot product is the sum of the `x`s multiplied and the `y`s multiplied.
  * `b` \<Vector> - The Vector to get the dot product from.
* `<Vector>.rotate(angle[, origin])` \<Vector> - Rotates the current `<Vector>` around the `origin` (if defined) by `angle` degrees.
  * `angle` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The angle in degrees to rotate the vector by.
  * `origin` \<Vector> - The origin of rotation. Defaults to `(0, 0)`.
## Class Functions
* `Vector.distance(a, b)` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - Returns the distance between Vectors `a` and `b`.
  * `a` \<Vector> - The starting point.
  * `b` \<Vector> - Where to measure to from the starting point.
* `Vector.rotate(vec, angle[, origin])` \<Vector> - Creates a new vector rotated around a certain point.
  * `vec` \<Vector> - The vector to make non-destructive transformations to.
  * `angle` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The angle in degrees to rotate by.
  * `origin` \<Vector> - The origin point to rotate around. Defaults to `(0, 0)`.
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