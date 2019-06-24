In the Neo World Program, all of the [[map|Map]] data is stored on a Google Sheet. There are a number of reasons for this:
1. It allows multiple [[moderators|Moderator]] to collaborate and develop the map together.
1. It requires the data be organized in a consistent way which is easily readable by a bot such as Alter Ego.
1. All edits to the spreadsheet are automatically saved, and the moderator(s) can revert the spreadsheet to any previous state they please if need be.
1. Data entered on the spreadsheet is persistent. If Alter Ego crashes, is restarted, or otherwise shuts off, all of the game data will be preserved in its most recent state.
1. Google Sheets allows for conditional formatting. This makes it possible and relatively simple to add data that changes based on the status of certain variables.

Alter Ego uses the [Google Sheets API](https://developers.google.com/sheets/api/) to load the data from the spreadsheet, as well as make edits to the spreadsheet. The data for each set of data structures in the map is kept in a separate sheet. This article explains how to write data for each data structure.

## Rooms

## Objects

## Items

## Clues

## Puzzles

## Status Effects

## Players