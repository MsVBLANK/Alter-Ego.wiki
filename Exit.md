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

This indicates whether the Exit is unlocked or not. If this is `true`, then [[Players||Player]] can travel through this Exit. If it is `false`, then the Player will simply be told that the Exit is locked.

### Destination
* Spreadsheet label: **Leads To**
* Class attribute: [[Room]] `this.dest`

This is the Room that the Exit leads to. When a Player travels through this Exit, their permission to view the channel of their current Room will be revoked and they will then be given permission to view the channel associated with the Exit's destination. Needless to say, when entering a destination on the spreadsheet, it must match the name of the desired Room exactly.

### Link
* Spreadsheet label: **From**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.link`

This is the name of the Exit in the destination Room that this Exit leads to. That Exit must also have this Exit as its link. That is, Exits must link back to one another in both directions. For example, in a set of two Rooms, each with one Exit only, their Exit tables must look like this:

| Room Name | Exit | Leads To | From |
| --------- | ---- | -------- | ---- |
| room-1    | DOOR | room-2   | EXIT |
| room-2    | EXIT | room-1   | DOOR |

### Description
* Spreadsheet label: **Description**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.description`

This is the description of the Room coming from this Exit. That is, when a Player enters a Room from this Exit, they will receive a parsed version of this string. See the article on [[writing descriptions|Tutorial:-Writing-descriptions]] for more information. Note that [[Items|Item]] can be listed in an Exit description, however once they are taken, they cannot be put back, and they will be removed from all Exits in the Room simultaneously.

### Row
* Class attribute: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) `this.row`

This is an internal attribute, but it can also be found on the spreadsheet. This is the row number of this Exit in a Room.

## Methods
This is a list of functions defined in the Exit class. Note that although data types are given in the function parameters, as JavaScript is a loosely-typed programming language, data of any type can be passed as a function argument, however this may result in errors. For simplicity's sake, methods which simply return a cell coordinate in [A1 notation](https://developers.google.com/sheets/api/guides/concepts#a1_notation) are omitted.

### unlock()
This method sets the Exit's unlocked attribute to `true`, then pushes a [[QueueEntry]] to update this Exit's unlocked cell on the spreadsheet with "TRUE".

### lock()
This method sets the Exit's unlocked attribute to `false`, then pushes a [[QueueEntry]] to update this Exit's unlocked cell on the spreadsheet with "FALSE".