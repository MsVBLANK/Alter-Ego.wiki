In the Neo World Program, all of the [[map|Map]] data is stored on a Google Sheet. There are a number of reasons for this:
1. It allows multiple [[moderators|Moderator]] to collaborate and develop the map together.
1. It requires the data be organized in a consistent way which is easily readable by a bot such as Alter Ego.
1. All edits to the spreadsheet are automatically saved, and the moderator(s) can revert the spreadsheet to any previous state they please if need be.
1. Data entered on the spreadsheet is persistent. If Alter Ego crashes, is restarted, or otherwise shuts off, all of the game data will be preserved in its most recent state.
1. Google Sheets allows for conditional formatting. This makes it possible and relatively simple to add data that changes based on the status of certain variables.

Alter Ego uses the [Google Sheets API](https://developers.google.com/sheets/api/) to load the data from the spreadsheet, as well as make edits to the spreadsheet. The data for each set of data structures in the map is kept in a separate sheet. This article explains how to write data for each data structure.

## Creation
In order to create a workable spreadsheet, the latest version template should be duplicated into a moderator's Google Drive by [accessing this link](https://docs.google.com/spreadsheets/d/1MqdWPqUmhR6qqJJsC5zMwyvIYmIwENEFcYENBd50Iwg/edit?usp=sharing), opening the **File** menu, and selecting **Make a copy**. At this point, they will have a copy that they can edit as they please.

> **WARNING:** The rest of this article is out of date.
## Rooms
![An ideal Rooms sheet](https://i.imgur.com/0M5aGpy.png)
The Rooms sheet contains all of the Rooms on the map. Each row is an individual Exit, and each column is a different characteristic of that Exit. A Room may have multiple Exits. To make it more clear which Exits belong to which Room, it is best to merge all of the rows in the first two columns for a given Room.

For more information on the Room data structure, see the article on [[Rooms|Room]].

### Column A: Room Name
This is the name of the Room. This must be in all lowercase letters, with no spaces or special characters. The reason for this is that the Room name must be exactly the same as the corresponding [[Discord]] channel.

### Column B: No. Exits
This is the number of Exits in the Room. This will be used by Alter Ego to determine how many rows to load as Exits before loading the next Room, so this _must_ be equal to the number of Exit rows which make up a given Room.

### Column C: Exits
This is the name of the Exit mentioned in the Room [description](#column-h-parsed-room-description). This must be in all uppercase letters and should generally match how the name of the Exit is written in the description.

### Column D: Unlocked?
This is a simple [Boolean value](https://en.wikipedia.org/wiki/Boolean_data_type) indicating whether the Exit can currently be used or not. This must be in all uppercase letters. If this is `TRUE`, then the player can move through this Exit into the corresponding Room. If this is `FALSE`, then the player will be told that the Exit is locked.

### Column E: Leads To
This is the actual name of the Room this Exit leads to. The same rules that apply to the Room Name apply to this column as well.

### Column F: From
This is the name of the Exit in the Room specified in Column E that the player will enter from if they move through this Exit. This must match the name of the Exit in the corresponding Room exactly.

### Column G: Formatted Room Description

### Column H: Parsed Room Description

## Objects
For more information on the Object data structure, see the article on [[Objects|Object]].

## Prefabs
For more information on the Prefab data structure, see the article on [[Prefabs|Prefab]].

## Items
For more information on the Item data structure, see the article on [[Items|Item]].

## Recipes
For more information on the Recipe data structure, see the article on [[Recipes|Recipe]].

## Puzzles
For more information on the Puzzle data structure, see the article on [[Puzzles|Puzzle]].

## Events
For more information on the Event data structure, see the article on [[Events|Event]].

## Status Effects
For more information on the Status Effect data structure, see the article on [[Status Effects|Status Effect]].

## Players
For more information on the Player data structure, see the article on [[Players|Player]].

## Inventory Items
For more information on the Inventory Item data structure, see the article on [[Inventory Items|Inventory Item]].

## Gestures
For more information on the Gesture data structure, see the article on [[Gestures|Gesture]].