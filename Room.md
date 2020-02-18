A **Room** is a data structure in the [[Neo World Program]]. It represents a room that [[Players|Player]] can move to.

## Attributes
Despite being the basis of the Neo World Program game, Rooms have relatively few attributes. Note that if an attribute is _internal_, that means it only exists within the [Room class](https://github.com/MolSnoo/Alter-Ego/blob/master/Data/Room.js). Internal attributes will be given in the "Class attribute" bullet point, preceded by their data type. If an attribute is _external_, it only exists on the [[spreadsheet]]. External attributes will be given in the "Spreadsheet label" bullet point.

### Name
* Spreadsheet label: **Room Name**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.name`

This is the name of the Room. Unlike the name attribute in most other data structures, this must be in all lowercase letters, with no spaces (though hyphens are allowed) or special characters. The reason for this is that the Room name must be exactly the same as the corresponding [[Discord]] channel.

### Channel
* Class attribute: [TextChannel](https://discord.js.org/#/docs/main/stable/class/TextChannel) `this.channel`

This is an internal attribute. When the Room data is loaded, [[Alter Ego]] will attempt to find the channel whose name matches the name of the Room. By making the channel a persistent internal attribute, Alter Ego can perform many operations more easily, such as adding a Player to the Room's channel. It should be noted that even if a Room's channel is not part of a [[room category|Settings#roomcategories]], Players will still be added to the channel when moving to its associated Room and  [[Narrations|Narration]] will still be sent to the channel, but [[commands]] and [[dialog]] sent to that channel will not be passed through the [commandHandler](https://github.com/MolSnoo/Alter-Ego/blob/master/Modules/commandHandler.js) and [dialogHandler](https://github.com/MolSnoo/Alter-Ego/blob/master/Modules/dialogHandler.js) modules, respectively.

### Number of Exits
* Spreadsheet label: **No. Exits**

This is an external attribute that Alter Ego doesn't store in the Room class. It is found on the spreadsheet and is only used by Alter Ego during the Room loading process so that it knows how many Exits to create for a given Room. It is crucial that this number matches the actual number of Exit rows making up a single room, or else Alter Ego will get stuck in an infinite loop and crash when it attempts to load the Rooms.

### Exits
* Spreadsheet labels: **Exits**, **X**, **Y**, **Z**, **Unlocked?**, **Leads To**, **From**, **Room Description**
* Class attribute: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[[Exit]]> `this.exit`

This is a list of Exits in the Room. All Rooms that can be accessed via a given Room's Exits are considered **adjacent** to the given Room, meaning a Player can freely travel to them. For more information, see the article on [[Exits|Exit]].

### Room Description
* Spreadsheet label: **Room Description**
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.description`

This is the default description of a Room. The default description will always be the description for the first Exit in the Room. See the article on [[writing descriptions|Tutorial:-Writing-descriptions]] for more information. Note that [[Items|Item]] can be listed in a Room description, however once they are taken, they cannot be put back, and they will be removed from all Exits in the Room simultaneously.

### Row
* Class attribute: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) `this.row`

This is an internal attribute, but it can also be found on the spreadsheet. This is the row number of the first Exit in a Room. Alter Ego uses this data to determine which row of the Rooms spreadsheet contains the default description for a Room.

### Occupants
* Class attribute: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[[Player]]> `this.occupants`

This is an internal attribute. It is an array of all Players currently in the Room, sorted by each Player's [[name|Player#name]] in alphabetical order.

### Occupants String
* Class attribute: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) `this.occupantsString`

This is an internal attribute. It is a string listing all of the Room's occupants' [[display names|Player#displayName]], however any Players with the `hidden` [[attribute|Attributes]] are omitted. This is sent to a Player with the `see occupants` attribute when they enter the Room, so long as they don't also have the `no sight` attribute.

## Methods
