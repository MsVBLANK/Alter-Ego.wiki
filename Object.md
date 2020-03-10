An **Object** is a data structure in the [[Neo World Program]]. It represents a fixed structure within a [[Room]] that cannot be taken or moved by a [[Player]]. Their primary purpose is to provide additional details about the things inside of a Room. Note that these are not to be confused with JavaScript's [Object data type](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object). 

## Attributes
Objects have relatively few attributes. Although their behavior is mostly static, they are capable of quite a few things. Note that if an attribute is _internal_, that means it only exists within the [Object class](https://github.com/MolSnoo/Alter-Ego/blob/master/Data/Object.js). Internal attributes will be given in the "Class attribute" bullet point, preceded by their data type. If an attribute is _external_, it only exists on the [[spreadsheet]]. External attributes will be given in the "Spreadsheet label" bullet point.

### Name
* Spreadsheet label: **Object Name**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.name`

This is the name of the Object. All letters should be capitalized, and spaces and apostrophes are allowed. Note that multiple Objects can have the same name, so long as they are in different Rooms.

### Location
* Spreadsheet label: **Location**
* Class attribute: [[Room]] `this.location`

This is the Room the Object can be found in. This must match the Room's name exactly on the spreadsheet.

### Accessible
* Spreadsheet label: **Accessible?**
* Class attribute: [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) `this.accessible`

This is a simple Boolean value indicating whether the Object can currently be interacted with or not. If this is `true`, then players can inspect the Object, among other things. If it is `false`, Alter Ego will act as if the Object doesn't exist when a player tries to interact with it in any way.

### Child Puzzle Name
* Spreadsheet label: **Child Puzzle**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.childPuzzleName`

This is the name of a [[Puzzle]] that is associated with the Object, if any. The child Puzzle must be in the same room as the Object referencing it. If the name of a Puzzle is supplied, then any [[Items|Item]] contained within the Object will technically be contained within the child Puzzle. This allows Items to be made inaccessible until the child Puzzle is solved, while also allowing players to take and drop Items from/into the Object if the child Puzzle is solved. Additionally, when an Object containing Items is assigned a child Puzzle, the [[item list|Tutorial:-Writing-descriptions#il]] must be in the child Puzzle's [[already solved description|Puzzle#already-solved-description]]. If no child Puzzle is needed, this cell can simply be left blank on the spreadsheet.

### Child Puzzle
* Class attribute: [[Puzzle]] `this.childPuzzle`

This is an internal attribute which simply contains a reference to the actual Puzzle object whose name matches `this.childPuzzleName` and whose location is the same as the Object. If no child Puzzle name is given, this will be `null` instead.

### Is Hiding Spot
* Spreadsheet label: **Hiding Spot?**
* Class attribute: [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) `this.isHidingSpot`

This is another Boolean value indicating whether the Object is a hiding spot or not. If this is `true`, then a player can hide within the Object and will be removed from the Room channel. If this is `false`, the Object cannot be used as a hiding spot. For more information, see the article on [[hiding|Hiding]].

### Preposition
* Spreadsheet label: **Preposition**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.preposition`

This attribute is a string that performs two functions:
1. It determines whether or not the Object can contain Items. If it is blank, players cannot take Items from or drop Items into the Object. If it is not blank, then they can.
1. When a Player drops a non-discreet Item into the Object, Alter Ego will [[narrate|Narration]] them doing so using this preposition. For example, if the player Nero drops an Item named SWORD into an Object named CABINET whose preposition is "in", Alter Ego will send "Nero puts a SWORD in the CABINET." to CABINET's Room channel.

Note that a preposition can be multiple words, however care should be taken to ensure that the Narration Alter Ego sends will make grammatical sense. For example, if in the above example, Nero instead dropped the SWORD into an Object named DESK a preposition of "on top" would result in the strange sentence "Nero puts a SWORD on top the DESK." A preposition of "on top of" or just simply "on" would result in a better sentence.

### Description
* Spreadsheet label: **Description**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.description`

This is the description of the Object. When a Player inspects this Object, they will receive a parsed version of this string. See the article on [[writing descriptions|Tutorial:-Writing-descriptions]] for more information.

### Row
* Class attribute: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) `this.row`

This is an internal attribute, but it can also be found on the spreadsheet. This is the row number of the Object.