An **Exit** is a data structure in the [[Neo World Program]]. It represents an exit in a [[Room]].

## Attributes
Exits are the internal data structure linking Rooms to one another. As such, most of their attributes serve this purpose. Note that if an attribute is _internal_, that means it only exists within the [Exit class](https://github.com/MolSnoo/Alter-Ego/blob/master/Data/Exit.js). Internal attributes will be given in the "Class attribute" bullet point, preceded by their data type. If an attribute is _external_, it only exists on the [[spreadsheet]]. External attributes will be given in the "Spreadsheet label" bullet point.

### Name
* Spreadsheet label: **Exits**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.name`

This is the name of the Exit. All letters should be capitalized, and spaces and apostrophes are allowed. For clarity's sake, it should usually be mentioned in all descriptions of the Room it belongs to, unless it is supposed to be hidden.

### Position
* Class attribute: [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) `this.pos`

This is an internal attribute whose properties are the X, Y, and Z coordinates of the Exit. For more information, see the article on [[Maps|Map]].

#### X
* Spreadsheet label: **X**
* Class attribute: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) `this.pos.x`

This is the X coordinate of the Exit.

#### Y
* Spreadsheet label: **Y**
* Class attribute: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) `this.pos.y`

This is the Y coordinate of the Exit.

#### Z
* Spreadsheet label: **Z**
* Class attribute: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) `this.pos.z`

This is the Z coordinate of the Exit.

### Unlocked
* Spreadsheet label: **Unlocked?**
* Class attribute: [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) `this.unlocked`

### Destination

### Link

### Description

### Row