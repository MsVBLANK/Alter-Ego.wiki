A **Puzzle** is a data structure in the [[Neo World Program]]. Its primary purpose is to allow [[Players|Player]] to interact with the game world and change its state in predictable, predefined ways. While this can be in the form of a gameplay puzzle that the Player can solve, a Puzzle can be far simpler than what would traditionally be called a puzzle in most games.

## Attributes
In order to provide a versatile array of behaviors, Puzzles have many attributes. Note that if an attribute is _internal_, that means it only exists within the [Puzzle class](https://github.com/MolSnoo/Alter-Ego/blob/master/Data/Puzzle.js). Internal attributes will be given in the "Class attribute" bullet point, preceded by their data type. If an attribute is _external_, it only exists on the [[spreadsheet]]. External attributes will be given in the "Spreadsheet label" bullet point.

### Name
* Spreadsheet label: **Puzzle Name**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.name`

This is the name of the Puzzle. All letters should be capitalized, and spaces are allowed. Players will be able to interact with this Puzzle by using it as an argument in the [use command](https://github.com/MolSnoo/Alter-Ego/blob/master/Commands/use_player.js). Note that multiple Puzzles can have the same name, so long as they are in different Rooms. However, to lower the likelihood of bugs and enable certain features, it is recommended that each Puzzle be given a unique name.

### Solved
* Spreadsheet label: **Solved?**
* Class attribute: [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) `this.solved`

This is a simple Boolean value indicating whether the Puzzle has already been solved or not. If this is `true`, then the Puzzle has been solved. If it is `false`, then the Puzzle has not been solved. How this affects a Puzzle's behavior varies based on the Puzzle's [[type|Puzzle#type]], but in general, if the Puzzle has not been solved, then a Player can attempt to solve it. If the Puzzle has been solved, then the Player will simply receive the text in the [[already solved description|Puzzle#already-solved-description]].

### Outcome
* Spreadsheet label: **Outcome**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.outcome`

This is a string indicating which [[solution|Puzzle#solutions]] the Puzzle has been solved with, if any. If the Puzzle is not solved or only has one possible solution, then this must be blank. In general, this does not need to be set manually. [[Alter Ego]] will automatically set this when the Puzzle is solved, if it has multiple possible solutions. This should only be set manually if the Puzzle should be solved by default. If that is the case, then it should match exactly one of the Puzzle's solutions.

### Requires Moderator
* Spreadsheet label: **Requires Mod?**
* Class attribute: [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) `this.requiresMod`

This is another Boolean value indicating whether the Puzzle requires [[moderator]] intervention to solve. If this is `true`, then the Puzzle can only be solved by a moderator using the [puzzle command](https://github.com/MolSnoo/Alter-Ego/blob/master/Commands/puzzle_moderator.js), and a Player who attempts to solve the Puzzle will receive the message "You need moderator assistance to do that." If this is `false`, then a Player will be able to attempt to solve the Puzzle freely.

A Puzzle that requires moderator intervention to solve can be useful in a few situations. A few examples are:
* A Puzzle whose solution cannot be entered in a [[Discord]] message and interpreted by Alter Ego, such as an image or an arrangement of items in a certain order,
* A Puzzle with an open-ended solution that requires a Player to think creatively,
* A Puzzle that can only be attempted under certain conditions,
* A Puzzle that is not intended to be solved until a certain time, and
* A Puzzle that is not intended to be directly interacted with, only existing for game-mechanic purposes.

By making use of this attribute, a Puzzle can be given greater flexibility of solutions, while still making use of the predefined behavior that makes Puzzles such a useful data type.

### Location
* Spreadsheet label: **Location**
* Class attribute: [[Room]] `this.location`

This is the Room the Puzzle can be found in. This must match the Room's name exactly on the spreadsheet.

### Parent Object Name
* Spreadsheet label: **Parent Object**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.parentObjectName`

This is the name of an [[Object]] that is associated with the Puzzle, if any. The parent Object must be in the same Room as the Puzzle referencing it. If the name of an Object is supplied, then a Player will be able to supply the name of the parent Object as an argument in the use command instead of the name of the Puzzle. [[Narrations|Narration]] involving the Puzzle will also use the parent Object's name instead of the Puzzle's name. This is particularly useful if every Puzzle is given a unique name. For example, if the Puzzle is named "PANIC BUTTON" and the parent Object is named "YELLOW BUTTON", then a Player will be able to interact with the Puzzle by sending `.use YELLOW BUTTON` or `.use PANIC BUTTON`. When the Puzzle is interacted with by a Player named Haru, Alter Ego will send "Haru uses the YELLOW BUTTON." to the PANIC BUTTON's Room channel.

Additionally, by assigning a Puzzle a parent Object, it becomes possible for the Puzzle to contain Items. This allows Items to be made inaccessible until the Puzzle is solved, while also allowing Players to take and drop Items from/into the parent Object if the Puzzle is solved. When an Object capable of containing Items is assigned a child Puzzle, the [[item list|Tutorial%3A-Writing-descriptions#il]] must be in the Puzzle's already solved description. If no parent Object is needed, this cell can simply be left blank on the spreadsheet.

### Parent Object
* Class attribute: [[Object]] `this.parentObject`

This is an internal attribute which simply contains a reference to the actual Object object whose name matches `this.parentObjectName` and whose location is the same as the Puzzle. If no parent Object name is given, this will be `null` instead.

### Type
* Spreadsheet label: **Type**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.type`

This is a string which determines the specific behavior of the Puzzle. This must match exactly one of the predefined Puzzle types that have been programmed into Alter Ego. Here, each Puzzle type will be listed, and their behavior will be detailed. Note that if the term `[PUZZLE NAME]` is used, it doesn't necessarily refer to the Puzzle's name attribute. It can refer to that, or the name of the Puzzle's parent Object, if it has one.
* `password`
   * A Player must enter the correct password in order to solve the Puzzle. The password is case sensitive.
   * Once the Puzzle has been solved, it can never be directly unsolved by a Player without moderator intervention.
   * If a Player attempts to solve the Puzzle again, they will be sent the Puzzle's already solved description.
   * When a Player interacts with the Puzzle in any way, whether they solve it or not, Alter Ego will narrate "`[Player displayName]` uses the `[PUZZLE NAME]`." in the Puzzle's Room channel.

* `interact`
   * A Player must only interact with the Puzzle in order to solve it.
   * Once the Puzzle has been solved, it can never be directly unsolved by a Player without moderator intervention.
   * If a Player attempts to solve the Puzzle again, they will be sent the Puzzle's already solved description.
   * When a Player interacts with the Puzzle in any way, whether they solve it or not, Alter Ego will narrate "`[Player displayName]` uses the `[PUZZLE NAME]`." in the Puzzle's Room channel.

* `toggle`
   * A Player must only interact with the Puzzle in order to solve it.
   * Once the Puzzle has been solved, it can be unsolved when a Player interacts with it again. This allows it to be "toggled" between two states at will.
   * If a Player unsolves the Puzzle, they will be sent the Puzzle's already solved description.
   * When a Player interacts with the Puzzle, whether they solve or unsolve it, Alter Ego will narrate "`[Player displayName]` uses the `[PUZZLE NAME]`." in the Puzzle's Room channel. However, if the Player attempts to unsolve it and the [[requirements|Puzzle#requirements-strings]] have not all been met, Alter Ego will narrate "`[Player displayName]` attempts to use the `[PUZZLE NAME]`, but struggles." instead.

* `combination lock`
   * A Player must enter the correct password in order to solve the Puzzle. The password is case sensitive. If a Player solves the Puzzle, Alter Ego will narrate "`[Player displayName]` unlocks the `[PUZZLE NAME]`." in the Puzzle's Room channel.
   * Once the Puzzle has been solved, it can be unsolved when a Player attempts to solve it again using an incorrect password or by using the lock alias for the use command.
   * If a Player unsolves the Puzzle, they will be sent "You lock the `[PUZZLE NAME]`.", and Alter Ego will narrate "`[Player displayName]` locks the `[PUZZLE NAME]`." in the Puzzle's Room channel.
   * If the Puzzle is already solved and a Player attempts to solve the Puzzle again using the right password, or without supplying a password, Alter Ego will narrate "`[Player displayName]` opens the `[PUZZLE NAME]`." in the Puzzle's Room channel.
   * If a Player fails to solve the Puzzle, Alter Ego will narrate "`[Player displayName]` attempts and fails to unlock the `[PUZZLE NAME]`." in the Puzzle's Room channel.

* `key lock`
   * A Player must have an [[Inventory Item]] based on the [[Prefab]] specified in the Puzzle's solution in order to solve the Puzzle. If no solution is given, this Puzzle behaves almost identically to a `toggle`-type Puzzle. If a Player solves the Puzzle, Alter Ego will narrate "`[Player displayName]` unlocks the `[PUZZLE NAME]`." in the Puzzle's Room channel.
   * Once the Puzzle has been solved, it can be unsolved when a Player uses the lock alias for the use command, but only if they have the required Inventory Item. If the Player does not have the required Inventory Item, Alter Ego will narrate "`[Player displayName]` attempts and fails to lock the `[PUZZLE NAME]`." in the Puzzle's Room channel.
   * If a Player unsolves the Puzzle, they will be sent "You lock the `[PUZZLE NAME]`.", and Alter Ego will narrate "`[Player displayName]` locks the `[PUZZLE NAME]`." in the Puzzle's Room channel.
   * If the Puzzle is already solved and a Player attempts to solve the Puzzle again while holding the required Inventory Item, Alter Ego will narrate "`[Player displayName]` opens the `[PUZZLE NAME]`." in the Puzzle's Room channel.

* `probability`
   * A Player must only interact with the Puzzle in order to solve it. One of the Puzzle's solutions will be randomly chosen as the outcome.
   * Once the Puzzle has been solved, it can never be directly unsolved by a Player without moderator intervention.
   * If a Player attempts to solve the Puzzle again, they will be sent the Puzzle's already solved description.
   * When a Player interacts with the Puzzle in any way, whether they solve it or not, Alter Ego will narrate "`[Player displayName]` uses the `[PUZZLE NAME]`." in the Puzzle's Room channel.

* `channels`

* `weight`

* `voice`

* `switch`

* `media`