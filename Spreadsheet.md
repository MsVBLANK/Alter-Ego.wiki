In the Neo World Program, all of the [[map|Map]] data is stored on a Google Sheet. There are a number of reasons for this:
1. It allows multiple [[moderators|Moderator]] to collaborate and develop the map together.
1. It requires the data be organized in a consistent way which is easily readable by a bot such as Alter Ego.
1. All edits to the spreadsheet are automatically saved, and the moderator(s) can revert the spreadsheet to any previous state they please if need be.
1. Data entered on the spreadsheet is persistent. If Alter Ego crashes, is restarted, or otherwise shuts off, all of the game data will be preserved in its most recent state.
1. Google Sheets allows for conditional formatting. This makes it possible and relatively simple to add data that changes based on the status of certain variables.

Alter Ego uses the [Google Sheets API](https://developers.google.com/sheets/api/) to load the data from the spreadsheet, as well as make edits to the spreadsheet. The data for each set of data structures in the map is kept in a separate sheet. This article explains how to write data for each data structure.

## Creation
In order to create a workable spreadsheet, the latest version template should be duplicated into a moderator's Google Drive by [accessing this link](https://docs.google.com/spreadsheets/d/1MqdWPqUmhR6qqJJsC5zMwyvIYmIwENEFcYENBd50Iwg/edit?usp=sharing), opening the **File** menu, and selecting **Make a copy**. At this point, they will have a copy that they can edit as they please.

## Rooms
For more information on the Object data structure, see the article on [[Rooms|Data-Structure:-Room]].

## Objects
For more information on the Object data structure, see the article on [[Objects|Data-Structure:-Object]].

## Prefabs
For more information on the Prefab data structure, see the article on [[Prefabs|Data-Structure:-Prefab]].

## Items
For more information on the Item data structure, see the article on [[Items|Data-Structure:-Item]].

## Recipes
For more information on the Recipe data structure, see the article on [[Recipes|Data-Structure:-Recipe]].

## Puzzles
For more information on the Puzzle data structure, see the article on [[Puzzles|Data-Structure:-Puzzle]].

## Events
For more information on the Event data structure, see the article on [[Events|Data-Structure:-Event]].

## Status Effects
For more information on the Status Effect data structure, see the article on [[Status Effects|Data-Structure:-Status]].

## Players
For more information on the Player data structure, see the article on [[Players|Data-Structure:-Player]].

## Inventory Items
For more information on the Inventory Item data structure, see the article on [[Inventory Items|Data-Structure:-InventoryItem]].

## Gestures
For more information on the Gesture data structure, see the article on [[Gestures|Data-Structure:-Gesture]].