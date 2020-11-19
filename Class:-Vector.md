# Vector
The Vector class is what is used for positioning and sizing entities.
## Properties
* `Vector[0]`, `Vector.x`, `Vector.w` - All relate to the X value, or first value of the Vector.
* `Vector[1]`, `Vector.y`, `Vector.h` - All relating to the Y value, or the second value of the Vector.
## Functions
* `Vector.set(x[, y])` - Set the X and Y value of the Vector.
  * If `y` is not a number, it will default to `x`.
# Example #1: 
```javascript
let myBox = new Box();
myBox.pos = new Vector(6);
myBox.size = new Vector(500);
myBox.cornerRadius = 16;
```
### Output:
![Example](https://nubstoys.xyz/game_framework_dev/vector_example_1.png)
# Example #2:
```javascript
let boox = new Box();
boox.pos = new Vector(128, 256);
boox.size = new Vector(boox.pos.w/2);
boox.cornerRadius = 16;
```
### Output:
![Example](https://nubstoys.xyz/game_framework_dev/vector_example_2.png)