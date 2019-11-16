> **WARNING:** This article is out of date.

A **Room** is a data structure in the [[Neo World Program]]. It represents a room that players can move to.

## Characteristics
Despite being the basis of the Neo World Program game, Rooms have relatively few characteristics.
### Name
This is the name of the Room. Unlike the name characteristic in most other data structures, this must be in all lowercase letters, with no spaces or special characters. The reason for this is that the Room name must be exactly the same as the corresponding [[Discord]] channel.

### Channel
This is an internal characteristic that can't be found on the [[spreadsheet|Spreadsheet]]. When the Room data is loaded, [[Alter Ego]] will attempt to find the channel whose name matches the name of the Room. By making the channel a persistent internal characteristic, Alter Ego can perform many operations more easily, such as adding a player to the Room's channel.

### Number of Exits
This is a strictly external characteristic that Alter Ego doesn't store directly. It is found on the spreadsheet and is only used by Alter Ego during the Room loading process so that it knows how many Exits to create for a given Room.

### Exits
This is a list of Exits in the Room. All Rooms that can be accessed via a given Room's Exits are considered **adjacent** to the given Room, meaning a player can freely travel to them. For more information, see the article on [[Exits|Exit]].

### Row
This is an internal characteristic that is only indirectly stored on the spreadsheet. This is the number of the first row in a given Room's spreadsheet entry. Alter Ego uses this data to determine which row of the Rooms spreadsheet contains the [formatted](#formatted-description) and [parsed](#parsed-description) descriptions for the given Room.

### Formatted description
This is an external characteristic that is only stored on the spreadsheet. This is the description of the Room (specifically that of the first listed Exit) with any [[formatting|Formatting]] characters that allow Alter Ego to edit it. However, this is rarely used by Alter Ego, as the only need for automatic editing in Room descriptions is to take [[Items|Item]] that have no sub-location. Since these Items cannot be replaced, most formatted descriptions for a Room will end up being exactly the same as their parsed counterparts.

### Parsed description
This is an external characteristic that is only stored on the spreadsheet. This is the description of the Room (specifically that of the first listed Exit) with any formatting characters removed. This is primarily only used when a player is moved to a non-adjacent Room by a moderator, in which case this description will be sent to the player.