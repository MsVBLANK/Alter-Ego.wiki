[[Alter Ego]] has various **settings** that can be configured in the file `settings.json`. This page details each setting and what it does.

## Bot settings
### commandPrefix
This is what users must begin their messages with in order to run a command. If Alter Ego detects that a message begins with this string, it will pass the message into its command handler module to determine if it was a command or not, and run it if it was.

### debug
This is a simple [Boolean value](https://en.wikipedia.org/wiki/Boolean_data_type). If this is `true`, Alter Ego will start in [[debug mode|Debug mode]]. If this is `false`, it will start normally.

### testing
This is another Boolean value. If this is `true`, Alter Ego will run all functions in the [tests directory](#testsDir) when it starts up. If this is `false`, it won't. This is primarily used during development, so unless you're coding new functionality, this should be false.

## Directories
### commandsDir
This is the name of the folder that contains all of Alter Ego's commands. This generally shouldn't be changed.

### dataDir
This is the name of the folder that contains all of the data structures that make up the game. This generally shouldn't be changed.

### modulesDir
This is the name of the folder that contains functions that aren't exclusive to a command or data structure. This generally shouldn't be changed.

### testsDir
This is the name of the folder that contains all of Alter Ego's test functions. This generally shouldn't be changed.

## Movement data
These two settings affect player movement.

### metersPerPixel
This is how many meters are represented by a single pixel on your [[Map]]. When calculating the amount of time it takes a player to move from one room to another, Alter Ego needs to convert the distance between the two rooms from pixels to meters. In order to set this properly, find a part of your map with a standard size (for example, a basketball court must be 28 x 15 meters according to the International Basketball Federation). Divide its length in meters by the number of pixels making up that length. The result should go here.

### staminaUseRate
This is used to calculate how much stamina a player will lose every 1/10th of a second they are moving. You can change this to be higher or lower, depending on how quickly you want players to lose stamina, but it should always be a negative number.

## Default player data
All of the settings in this section will be uploaded to the [[Players sheet|Spreadsheet#Players]] when the startgame timer ends. They can be changed to suit each individual player on the spreadsheet itself before all game data is loaded for the first time. 

### defaultStats
These are the default [[stats|Player#Stats]] a player will have. These should generally be changed on the spreadsheet to suit each individual player before the game is officially started.

#### strength
The [[strength stat|Player#Strength]] currently has no use.

#### intelligence
The [[intelligence stat|Player#Intelligence]] isn't used by Alter Ego's internal code, however it can be used in [[if conditionals|Tutorial:-Writing-descriptions#if]] to alter what a player sees when inspecting various things. This is most helpful for investigations.

#### dexterity
The [[dexterity stat|Player#Dexterity]] currently has no use.

#### speed
The [[speed stat|Player#Speed]] is used to calculate how quickly a player can move from one room to another. The base formula for calculating their rate of movement (without factoring in slope) is:

`Rate (m/ms) = 0.0183 * speed^2 + 0.005 * speed + 0.916`

#### stamina
The [[stamina stat|Player#Stamina]] is used to determine how long a player can move before being inflicted with the `weary` [[Status Effect]]. 

### defaultLocation
This is the name of the [[Room]] that all players will start in at the beginning of the game.

### defaultStatusEffects
This is a comma-separated list of [[Status Effects|Status Effect]] that will be inflicted on all players at the beginning of the game.

### emptyPlayerRow
This is an [array](https://en.wikipedia.org/wiki/Array_data_structure) of strings that creates an empty player row on the spreadsheet. This is used to initialize the Players sheet when the startgame timer ends. This generally shouldn't be changed.

### emptyInventoryItem
This is an array of strings that creates an empty [[Inventory Item]] on the spreadsheet. This is used to initialize the Players sheet when the startgame timer ends, as well as when an [[Item]] is removed from a player's inventory. This generally shouldn't be changed.

## Other game data
### diceMin
This is an integer that indicates the lowest possible number for a standard die roll. This should usually be set to `1`.

### diceMax
This is an integer that indicates the highest possible number for a standard die roll. The default is `6`, but it can be changed to any number higher than diceMin.

### defaultDropObject
This is the name of the [[Object]] in each room that players will drop Items on if they don't specify one themselves. Every Room must have an Object with this name capable of holding Items.

### autoDeleteWhisperChannels
This is a Boolean value that determines whether or not [[Whisper]] channels will be automatically deleted when all players have left the room. If this is `true`, they will be deleted. If this is `false`, they will be renamed "archived-(Room name)". Because [[Discord]] only allows a single category to have up to 50 channels, this should be `true` unless you plan on manually deleting Whisper channels when you no longer need to see them.

### queueInterval
This is how often, in seconds, Alter Ego should update the spreadsheet with any necessary changes. The default is `30`.

## Bot activities
These are Discord user activities that Alter Ego will set for itself at certain times. They each have two options:
* **type**: This is the verb that will be used. This is a [Discord ActivityType](https://discord.js.org/#/docs/main/stable/typedef/ActivityType), so valid strings are:
    * PLAYING
    * STREAMING
    * LISTENING
    * WATCHING
* **string**: This is the name of the activity that will be used after the verb.

### onlineActivity
This is the activity that Alter Ego will set for itself when it comes online. Its default activity will display as `Listening to Future Foundation HQ`. Alter Ego will set its status to Online.

### debugModeActivity
This is the activity that Alter Ego will set for itself when it comes online in debug mode. Its default activity will display as `Playing NWP Debugger.exe`. Alter Ego will set its status to Do Not Disturb.

### gameInProgressActivity
This is the activity that Alter Ego will set for itself when a game has begun. Its default activity will display as `Streaming Neo World Program`. Alter Ego's status will be set to Online, however if a valid URL is set, it will appear to be streaming.

## Role IDs
In order to copy a role ID, make sure your Discord account has [[Developer Mode|Tutorial:-Installation-and-setup#enable-developer-mode]] enabled. Mention a role by typing `@(Role name)` on Discord, but place a `\` before the `@` symbol. When you send the message, the role will display its ID, which is a string of numbers.

### testerRole
This should be the ID of the [[Tester role|Tutorial:-Installation-and-setup#tester]] in quotes.

### eligibleRole
This should be the ID of the [[Eligible role|Tutorial:-Installation-and-setup#eligible]] in quotes.

### playerRole
This should be the ID of the [[Player role|Tutorial:-Installation-and-setup#player]] in quotes.

### headmasterRole
This should be the ID of the [[Headmaster role|Tutorial:-Installation-and-setup#headmaster]] in quotes.

### moderatorRole
This should be the ID of the [[Moderator role|Tutorial:-Installation-and-setup#moderator]] in quotes.

### deadRole
This should be the ID of the [[Dead role|Tutorial:-Installation-and-setup#dead]] in quotes.

### spectatorRole
This should be the ID of the [[Spectator role|Tutorial:-Installation-and-setup#spectator]] in quotes.

## Category and channel IDs
In order to copy a category or channel ID, right click on it in the channel list and click **Copy ID**.

### roomCategories
This is a list of all [[room category IDs|Tutorial:-Installation-and-setup#category-rooms]]. They can be separated by commas, spaces, or anything else, but it should all be a single string.

### whisperCategory
This should be the ID of the [[Whisper category|Tutorial:-Installation-and-setup#category-whispers]] in quotes.

### testingChannel
This should be the ID of the [[testing channel|Tutorial:-Installation-and-setup#channel-testing]] in quotes.

### generalChannel
This should be the ID of the [[general channel|Tutorial:-Installation-and-setup#channel-general]] in quotes.

### announcementChannel
This should be the ID of the [[announcements channel|Tutorial:-Installation-and-setup#channel-announcements]] in quotes.

### commandChannel
This should be the ID of the [[bot-commands channel|Tutorial:-Installation-and-setup#channel-bot-commands]] in quotes.

### logChannel
This should be the ID of the [[bot-log channel|Tutorial:-Installation-and-setup#channel-bot-log]] in quotes.

## Spreadsheet IDs
A Google Sheets URL contains two IDs. The first is the ID of the entire spreadsheet itself. The second is the ID of the individual sheet currently open in the spreadsheet. You can retrieve the ID of either by copying them from the URL. The format is as follows:

`https://docs.google.com/spreadsheets/d/(entire spreadsheet ID)/edit#gid=(individual sheet ID)`

### spreadsheetID
This should be the ID of the spreadsheet Alter Ego will use in quotes.

### roomSheetID
This should be the ID of the Rooms sheet, without quotes.

### objectSheetID
This should be the ID of the Objects sheet, without quotes.

### clueSheetID
This should be the ID of the Clues sheet, without quotes.

### itemSheetID
This should be the ID of the Items sheet, without quotes.

### puzzleSheetID
This should be the ID of the Puzzles sheet, without quotes.

### statusEffectSheetID
This should be the ID of the Status Effects sheet, without quotes.

### playerSheetID
This should be the ID of the Players sheet, without quotes.

## Cell constants
These are all cell constants used by Alter Ego to retrieve data. These generally shouldn't be changed.
