A **Recipe** is a data structure in the [[Neo World Program]]. Its primary purpose is to allow [[Players|Player]] to transform [[Items|Item]] or [[Inventory Items|Inventory Item]] into other Items or Inventory Items using game-like crafting mechanics.

This article will impose two terms. **Crafting** is the act of transforming two Inventory Items into one or two Inventory Items using the [craft command](https://github.com/MolSnoo/Alter-Ego/blob/master/Commands/craft_player.js). **Processing** is the act of transforming one or more Items into zero or more Items using an [[Object]]. Every Recipe is either a crafting-type Recipe or a processing-type Recipe, but not both.

## Attributes
Recipes have relatively few attributes. Their behavior is entirely static, incapable of changing. These attributes simply serve to provide instructions for Alter Ego to follow. Note that if an attribute is _internal_, that means it only exists within the [Recipe class](https://github.com/MolSnoo/Alter-Ego/blob/master/Data/Recipe.js). Internal attributes will be given in the "Class attribute" bullet point, preceded by their data type. If an attribute is _external_, it only exists on the [[spreadsheet]]. External attributes will be given in the "Spreadsheet label" bullet point.

### Ingredients
* Spreadsheet label: **Ingredient Prefab(s)**
* Class attribute: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[[Prefab]]> `this.ingredients`

This is a comma-separated list of [[Prefab IDs|Prefab#id]]. When Recipes are loaded, Alter Ego will automatically convert these to actual references to the Prefabs. Multiple Recipes can have the same list of ingredients. There are different sets of rules for ingredients, depending on the Recipe's type.

Crafting-type Recipes:
* Must have exactly two ingredients and
* Can have two of the same Prefab as ingredients.

Processing-type Recipes:
* Must have at least one ingredient,
* Must not have more than one of the same Prefab as ingredients, and
* Can have infinitely many ingredients.