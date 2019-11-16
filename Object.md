> **WARNING:** This article is out of date.

An **Object** is a data structure in the [[Neo World Program]]. It represents a fixed structure within a [[Room]]. Their primary purpose is to allow players to learn more about the Room and add flavor to the [[map|Map]].

## Characteristics
Objects have a number of characteristics. Although their behavior is relatively static, they are capable of quite a few things.

### Name
This is the name of the Object. This must be in all uppercase letters. Spaces are allowed, but there must be no special characters such as apostrophes.

### Location
This is the name of the Room the Object can be found in. This must match the Room's name exactly.

### Accessible
This is a simple [Boolean value](https://en.wikipedia.org/wiki/Boolean_data_type) indicating whether the Object can currently be used or not. If this is `True`, then players can inspect the Object, among other things. If it is `False`, Alter Ego will act is if the Object doesn't exist when a player tries to interact with it in any way.

### Requires
This is the name of a [[Puzzle]] that is associated with the Object, if any. If this is not blank, then any [[Items|Item]] contained within the Object will technically be contained within the associated Puzzle. This allows Items to be made inaccessible until the given Puzzle is solved, while also allowing players to take and drop Items from/into the Object if the associated Puzzle is solved.

### Is Hiding Spot 
This is another Boolean value indicating whether the Object is a hiding spot or not. If this is `True`, then a player can hide within the Object and will be removed from the Room channel. If this is `False`, the Object cannot be used as a hiding spot. For more information, see the article on [[hiding|Hiding]].

### Preposition
This characteristic is a single word that performs two functions:
1. It determines whether or not the Object can contain Items. If it is blank, players cannot take Items from or drop Items into the Object. If it is not blank, then they can.
1. When a Player drops a non-discreet Item into the Object, Alter Ego will [[narrate|Narration]] them doing so using this preposition. For example, if the player Nero drops an Item named SWORD into an Object named CABINET whose preposition is "in", Alter Ego will send "Nero puts a SWORD in the CABINET." to CABINET's Room channel.

### Row
This is an internal characteristic that is only indirectly stored on the spreadsheet. This is the row number of the Object's spreadsheet entry. Alter Ego uses this data to determine which row of the Objects spreadsheet contains the [formatted](#formatted-description) and [parsed](#parsed-description) descriptions for the given Object.

### Formatted description
This is an external characteristic that is only stored on the spreadsheet. This is the description of the Object with any [[formatting|Formatting]] characters that allow Alter Ego to edit it. This is used any time a player takes an Item from or drops an Item into the Object. Alter Ego will pass the description into the parsing module, which will remove or add the Item from the formatted description and return both the formatted and parsed versions of the new description. Then, both versions of the description will be updated on the spreadsheet.

### Parsed description
This is an external characteristic that is only stored on the spreadsheet. This is the description of the Object with any formatting characters removed. This is what is sent to a player when they inspect the Object.