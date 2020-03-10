An **Item** is a data structure in the [[Neo World Program]]. It represents an item in a [[Room]] that a [[Player]] can take with them. It is an instance of a [[Prefab]], and is similar to an [[Inventory Item||InventoryItem]].

## Attributes
Items themselves have relatively few attributes, however being instances of Prefabs, they inherit many attributes as a result. Note that if an attribute is _internal_, that means it only exists within the [Item class](https://github.com/MolSnoo/Alter-Ego/blob/master/Data/Item.js). Internal attributes will be given in the "Class attribute" bullet point, preceded by their data type. If an attribute is _external_, it only exists on the [[spreadsheet]]. External attributes will be given in the "Spreadsheet label" bullet point.

### Prefab
* Spreadsheet label: **Prefab**
* Class attribute: [[Prefab]] `this.prefab`

This is the ID of the Prefab this Item is an instance of. It gives the Item most of its properties. The class attribute, `this.prefab` is a reference to the actual Prefab object underlying the Item, making all of that Prefab's attributes accessible.

### Single Name
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.name`

This is an internal attribute which is a copy of the Prefab's single name. Its purpose is to make accessing the Prefab's single name slightly easier.

### Plural Name
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.pluralName`

This is an internal attribute which is a copy of the Prefab's plural name. Its purpose is to make accessing the Prefab's plural name slightly easier.

### Single Containing Phrase
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.singleContainingPhrase`

This is an internal attribute which is a copy of the Prefab's single containing phrase. Its purpose is to make accessing the Prefab's single containing phrase slightly easier.

### Plural Containing Phrase
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.pluralContainingPhrase`

This is an internal attribute which is a copy of the Prefab's plural containing phrase. Its purpose is to make accessing the Prefab's plural containing phrase slightly easier.

### Location
* Spreadsheet label: **Location**
* Class attribute: [[Room]] `this.location`

This is the Room the Item can be found in. This must match the Room's name exactly on the spreadsheet.

### Accessible
* Spreadsheet label: **Accessible?**
* Class attribute: [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) `this.accessible`

This is a simple Boolean value indicating whether the Item can currently be interacted with or not. If this is `true`, then players can inspect and take the Item. If it is `false`, Alter Ego will act as if the Item doesn't exist when a player tries to interact with it in any way.

### Container Name
* Spreadsheet label: **Container**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.containerName`

This is a type and name of the container the Item can be found in. An Item's container is the data structure whose description contains a mention of the Item in an [[item list|Tutorial:-Writing-descriptions#il]]. When the Item is taken, mention of the Item will be removed from the item list in its container. Note that the Item's container must be in the same Room as the Item itself.

In order to properly specify an Item's container, the type of the container must be specified, then a colon, then the container's name. However, if the container is another Item, then its Prefab must be given instead of its name, and the [[inventory slot|Prefab#inventory]] this Item is in, with both separated by a forward slash (`/`). If no container name is given, the Room will be considered the Item's container. For some examples of correct container names, see the following table:

| Type | Name | Prefab ID | Inventory Slot | Container Name |
| - | - | - | - | - |
| Room | lobby | | | | 
| Object | SHELF | | | Object: SHELF |
| Puzzle | LOCKER 1 | | | Puzzle: LOCKER 1 |
| Item | BACKPACK | KAEDES BACKPACK | MAIN POCKET | Item: KAEDES BACKPACK/MAIN POCKET |