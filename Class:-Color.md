# Color(r[, g[, b[, a]]])
The Color class is what is used for, well, coloring stuff :^).
## Arguments
* `r` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type)|[\<string>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - If `r` is a number, this is the red value of the Color. Defaults to `0` if not specified. If `r` is a string, it is determined to be a string hexadecimal (such as `"#0096ff"`) and the following arguments are ignored.
* `g` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The green value of the Color. Defaults to the `r` value if not specified.
* `b` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The blue value of the Color. Defaults to the `r` value if not specified.
* `a` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The alpha value of the Color. Defaults to `255` if not specified.
## Properties
* `Color[0]`, `Color.r`, `Color.red` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - All relate to the red value of the Color.
* `Color[1]`, `Color.g`, `Color.green` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - All relating to the green value of the Color.
* `Color[2]`, `Color.b`, `Color.blue` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - All relating to the blue value of the Color.
* `Color[3]`, `Color.a`, `Color.alpha` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - All relating to the alpha value of the Color.
* `rgba` [\<string>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Returns the rgba function as if it were in CSS, such as `"rgba(0,150,255,255)"`.
* `rgb` [\<string>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Returns the rgb function as if it were in CSS, such as `"rgba(0,150,255)"`.
* `hex` [\<string>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Returns the hexadecimal format as if it were in CSS, such as `"#0096ffff"`.
* `copy` \<Color> - Returns a new instance of the color.
* `array` [\<array>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Converts the Color into array format `[r, g, b, a]`.
* `object` [\<object>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Converts the Color into object format `{r: r_value, g: g_value, b: b_value, a: a_value}`.
## Functions
* `<Color>.set(r[, g[, b[, a]]])` \<Color> - Set the red, green, blue, and alpha values of the Color.
  * `r` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The new red value for the Vector. Can also be a string, refer above.
  * `g` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The new green value for the Vector.
  * `b` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The new blue value for the Vector.
  * `a` [\<number>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) - The new alpha value for the Vector.
* `<Color>.add(b)` \<Color> - Adds Color `b` to the `<Color>` you called it on.
  * `b` \<Color> - The Color to add to this `<Color>`.
* `<Color>.sub(b)` \<Color> - Subtracts Color `b` from the `<Color>` you called it on.
  * `b` \<Color> - The Color to subtract from this `<Color>`.
* `<Color>.mult(b)` \<Color> - Multiplies the current `<Color>` and Color `b`.
  * `b` \<Color> - The Color to multiply this `<Color>` by.
* `<Color>.div(b)` \<Color> - Divides the current `<Color>` from Color `b`.
  * `b` \<Color> - The Color to divide this `<Color>` by.
## Class Functions & Properties
* `Color.add(a, b)` \<Color> - Returns a new Color that is the sum of Color a and Color b.
  * `a` \<Color> - The first color to operate with.
  * `b` \<Color> - The second color to operate with.
* `Color.sub(a, b)` \<Color> - Returns a new Color that is the difference between Color a and Color b.
  * `a` \<Color> - The first color to operate with.
  * `b` \<Color> - The second color to operate with.
* `Color.mult(a, b)` \<Color> - Returns a new Color that is Color a and Color b multiplied together.
  * `a` \<Color> - The first color to operate with.
  * `b` \<Color> - The second color to operate with.
* `Color.div(a, b)` \<Color> - Returns a new Color that is the quotient of Color a and Color b.
  * `a` \<Color> - The first color to operate with.
  * `b` \<Color> - The second color to operate with.
* `Color.fromHex(hex)` \<Color> - Returns a new color determined from a string hexadecimal.
  * `hex` [\<string>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - The string to be converted to a Color.
* Any CSS color is also determined already, just type `Color.[css_color_name]`, such as `Color.fuchsia` or `Color.aquamarine`.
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