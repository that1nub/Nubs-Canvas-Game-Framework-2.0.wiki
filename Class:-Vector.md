```javascript
class Vector
```
The Vector class is what is used for positioning and sizing entities. \
# Usage:
```javascript
new Vector(x, y = x);
```
There are different ways to get or set the values of the vector:
```javascript
let pos = new Vector(16, 32);

// Getting
console.log(pos[0]); // 16 
console.log(pos[1]); // 32
console.log(pos.x); // 16
console.log(pos.y); // 32
console.log(pos.w); // 16; width
console.log(pos.h); // 32; height

// Setting
pos[0] = 24; // the x coordinate is now 24
pos[1] = 35; // The y coordinate is now 35
pos.x = 27; // The x coordinate is now 27
pos.y = 34; // The y coordinate is now 34
pos.w = 76; // The width (or x coordinate) is now 76
pos.h = 84; // The height (or y coordinate) is now 84
pos.set(24, 52) // The x coordinate is 24 and the y coordinate is 52
```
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