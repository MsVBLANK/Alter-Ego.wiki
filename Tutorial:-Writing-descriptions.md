Writing for the [[spreadsheet]] is somewhat complex, but thanks to [[Alter Ego]]'s custom parser module, it is incredibly flexible. Alter Ego makes use of [XML](https://en.wikipedia.org/wiki/XML) formatting to understand what the [[moderator]] has written so that it can make changes as necessary.

## Basic concepts of XML
XML, short for eXtensible Markup Language, was designed to store and transport data, and to be relatively simple to understand. In XML, data is wrapped in **tags**, like so: `<tag>data</tag>`.

In XML, you can nest tags. For example, you can write:

```
<tag>
    <text>
        data
    </text>
</tag>
```
Note that when nesting tags, you must close them in the same order you opened them. Therefore, you cannot write something like this:
```
<tag>
    <text>
        data
</tag>
    </text>
```

Additionally, you can add **attributes** to tags to give them more information. In order to assign an attribute, use the following format: `<tag attribute="something">data</tag>`.

XML is similar to [HTML](https://en.wikipedia.org/wiki/HTML). However, the primary difference between the two is that unlike HTML, XML doesn't *do* anything. XML is used to carry data, but unless a program was designed to interpret that specific data, the XML won't do anything. HTML, on the other hand, is used to modify how data looks. Additionally, XML tags are not predefined like HTML tags are. For example, entering `<b>text</b>` in an HTML document will display **text** in a bold font. Entering that in an XML document, however, will have no effect because XML tags have no inherent meaning.

## Tags
Alter Ego gives certain XML tags meaning. This is a list of all tags Alter Ego uses.
### desc
Example: `<desc>This is the simplest description you can write.</desc>`

The **desc** tag is used to mark the beginning and ending of a description. It *must* be included in every single description.

***

### s
Example: `<desc><s>After leaving the PARK, you come to a crossroads.</s> <s>To your left is PATH 2.</s> <s>Straight ahead is PATH 3.</s> <s>To your right is PATH 4.</s> <s>It seems all of these roads lead you to the north side of the island.</s></desc>`

The **s** tag, short for **sentence**, is used to mark the beginning and ending of a sentence. The closing tag should always go after the final punctuation mark of the sentence. There should generally be a space between the closing tag of one sentence and the opening tag of another sentence. It isn't *technically* required that every sentence be in its own **s** tag. For the most part, unless a single sentence contains other tags, such as [item lists](#il), the **s** tag can go around multiple sentences. For example, this would be perfectly acceptable:

`<desc><s>You inspect the couches. They are soft and comfortable, and each is lined with a few pillows.</s> <s>Looking underneath the cushions, you find <il><item>a GUN</item></il>.</s></desc>`

***

### br
The **br** tag, short for **break**, is used to divide text into multiple lines. In general, you should _never_ split the contents of a cell on the spreadsheet into multiple lines. Instead, use the **br** tag. Note that the **br** tag cannot surround text, so it must be closed in the same tag that it is opened with, like so: `<br />`. An example of the **br** tag is in this Item description: `<desc><s>You flip through the diary.</s> <s>Most of the pages are blacked out.</s> <s>A few things remain:</s><br /><s>-"my husband's birthday is on the 4th Monday of the month this year,"</s><br /><s>-"anniversary dinner went great, but my husband's birthday is in just 3 days and I don't know what to get him!"</s></desc>`. When a player inspects this Item, it will be divided into multiple lines, displaying like so:
```
You flip through the diary. Most of the pages are blacked out. A few things remain:
-"my husband's birthday is on the 4th Monday of the month this year,"
-"anniversary dinner went great, but my husband's birthday is in just 3 days and I don't know what to get him!"
```

***

### item
Example: `<desc><s>You open the locker.</s> <s>Inside, you find <il><item>a SWIMSUIT</item></il>.</s></desc>`

The **item** tag is used to mark the beginning and ending of [[Items|Item]]. In almost all cases, it must go inside an [il tag](#il) and contain only the Item's entire [[single containing phrase|Item#Containing-Phrase]] or a quantity plus its plural containing phrase. For example:

`<desc><s>You open the dresser.</s> <s>There are a few drawers with nothing of interest in them.</s> <s>In the bottom drawer, you find <il><item>a pair of NEEDLES</item></il>.</s></desc>`

In this example, the Item, `NEEDLES`, has the single containing phrase `a pair of NEEDLES`. If a player dropped another `NEEDLES` Item into this Object, Alter Ego would change the contents of the **item** tag to the quantity 2 plus the `NEEDLES` Item's plural containing phrase, which is `pairs of NEEDLES`. The description would become:

`<desc><s>You open the dresser.</s> <s>There are a few drawers with nothing of interest in them.</s> <s>In the bottom drawer, you find <il><item>2 pairs of NEEDLES</item></il>.</s></desc>`

Likewise, if the player then removed a `NEEDLES` Item from this Object, Alter Ego would revert the description to use the Item's single containing phrase.

There are rare examples where this format is not followed. For example, when placing an Item in a [[Room]] description, you can essentially wrap the entire sentence in an **item** tag. This is because Items cannot be dropped into Rooms directly. Once the `TARP` item in the following example is taken by a player, the entire sentence containing it will be permanently removed from the description of all [[Exits|Exit]] in that Room. It is not possible to return it to its original location.

`<desc><s>You enter from DOOR 1 into some kind of art room.</s> <s><item>There's a rather large TARP covering the FLOOR</item>.</s> <s>A number of easels dot the room, holding various PAINTINGS.</s> <s>In the middle of the room is a TABLE.</s> <s>On the other side of the room is DOOR 2.</s></desc>`

***

### il
Example: `<desc><s>The floor beneath you is soft and earthy.</s> <s>You find <il></il> haphazardly placed on it.</s></desc>`

The **il** tag, short for **item list**, is used to mark the beginning and ending of a list of Items, though it can include non-Items as well. In the example above, the set of **il** tags contains nothing. In this case, when this description is sent to a player, the entire sentence containing the pair of **il** tags will be removed. That is, the player will be sent: `The floor beneath you is soft and earthy.`

The primary function of the **il** tag is so Alter Ego can remove and add Items to descriptions as players take and drop them, while making sentences that are grammatically correct. For that to be possible, the grammar within an item list must be correct to begin with. In order to do that, several rules should be followed:
* **item** tags should be wrapped around either the entire single containing phrase or plural containing phrase around that item
* If there are two items, the item list should follow this format: `<il><item>ITEM 1</item> and <item>ITEM 2</item></il>`. That is, the word "and" should be between the two item tags.
* If there are three or more items, the items should be comma separated, and an Oxford comma should be used before the "and" preceding the last item. That is, it should follow this format: `<il><item>ITEM 1</item>, <item>ITEM 2</item>, and <item>ITEM 3</item></il>`.
* Periods and other sentence-ending punctuation should not placed within **il** tags.
* If the word "is" or the word "are" is in the clause just before or just after an item list, it should be the final word or first word of the clause, respectively. This is so that Alter Ego can change them if the plurality of items changes. For example, if you have a sentence like this: `<s>There is <il><item>a PENCIL</item></il> on the desk.</s>` and a player drops another `PENCIL` Item on the desk, the sentence will become: `<s>There are <il><item>2 PENCILS</item></il> on the desk.</s>`. The same will happen if a different item is added as well. For example, if an `ERASER` Item was dropped on the desk, the sentence would become: `<s>There are <il><item>a PENCIL</item> and <item>an ERASER</item></il> on the desk.</s>`. The same happens in reverse, as well. If the second Item, whatever it may be, is removed from the desk, "are" will be changed to "is".
* Though non-Items can be placed within **il** tags, they should follow the same grammatical rules that Items would have. For example, in the sentence `<s>The shelves are lined with <il><item>2 bags of RICE</item>, different ingredients for baking, and dough mixes</il>.</s>`, if the `RICE` Items were removed, Alter Ego would remove the Oxford comma before "dough mixes", making the sentence `<s>The shelves are lined with <il>different ingredients for baking and dough mixes</il>.</s>`.

Lastly, `il` tags can only be used in an [[Object]] description or a [[Puzzle]]'s "Already Solved" text. If they are inserted anywhere else, the contents will never be updated.

For examples of how the contents of **il** tags are edited when Items are added or removed, see the test functions in [Tests/test_add_item.js](https://github.com/MolSnoo/Alter-Ego/blob/master/Tests/test_add_item.js) and [Tests/test_remove_item.js](https://github.com/MolSnoo/Alter-Ego/blob/master/Tests/test_remove_item.js). In each function, the `text` variable contains the original item list, and the `result` variable contains what the item list should become.

To test that you've formatted item lists correctly, use the `add` and `remove` functions of the [testparser command](https://github.com/MolSnoo/Alter-Ego/blob/master/Commands/testparser_moderator.js).

***

### if
Example: `<desc><s>You take a look at the seaberry plant.</s> <s>Growing on it are <il><item>SEABERRIES</item></il>.</s> <if cond="player.talent === 'Ultimate Herbalist'"><s>You think you've heard that it can cure nausea.</s></if></desc>`

> **WARNING:** This tag has the ability to run code. In order to determine if the condition in the `cond` attribute is true, Alter Ego uses the [JavaScript eval function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval), which most programmers agree is a massive security risk. Given that the only way to run this code is to write it on the spreadsheet, write access should be given to as few people as possible. Possible malicious uses of this feature include, but are not limited to:
> * Sending Alter Ego's authentication token to the server
> * Killing a player in the game
> * Shutting down Alter Ego

The **if** tag is used to modify the contents of a description before it is sent to a player. If the condition in the `cond` (condition) attribute is true, then the contents of the **if** tag will be kept in the description. If it is false, the contents will be removed. In the above example, there are two outcomes:
* If the player inspecting this Object has the talent "Ultimate Herbalist", the condition is true, and they will be sent `You take a look at the seaberry plant. Growing on it are SEABERRIES. You think you've heard that it can cure nausea.`
* If the player inspecting this Object doesn't have the talent "Ultimate Herbalist", the condition is false, and they will be sent `You take a look at the seaberry plant. Growing on it are SEABERRIES.`

You can chain multiple `if` tags together for different outcomes. For example, in this Object description: `<desc><s>The window covers most of the wall, <if cond="let hour = new Date().getHours(); hour >= 7 && hour < 20">filling the room with sunlight.</if><if cond="let hour = new Date().getHours(); hour < 7 || hour >= 20">filling the room with moonlight.</if></s></desc>`
* If the current time is after (or exactly) 7 AM and before 8 PM, the player inspecting this Object will be sent: `The window covers most of the wall, filling the room with sunlight.`
* If the current time is before 7 AM or after (or exactly) 8 PM, the player inspecting this Object will be sent: `The window covers most of the wall, filling the room with moonlight.`

#### Player conditionals
The function which parses descriptions (and thus, **if** tags) has access to the player inspecting it. As a result, you can easily write descriptions that change based on a number of the player's attributes:
* Based on the player's name: `<if cond="player.name === 'Makoto'">Your name is Makoto.</if>`
* Based on the player's talent: `<if cond="player.talent === 'Ultimate Lucky Student'">You are the Ultimate Lucky Student.</if>`
* Based on the player's [[intelligence stat|Player#Intelligence]]: `<if cond="player.intelligence > 7">You notice something your classmates didn't notice.</if>`
* Based on whether a player has a given [[Status Effect]]: `<if cond="player.statusString.includes('hungry')">This food looks delicious.</if>`
* Based on whether a player has a given [[attribute|Attributes]]: `<if cond="player.hasAttribute('no hearing')">It looks like it would make a noise, but you can't hear it.</if>`

#### Container conditionals
The function which parses descriptions also has access to the entire _container_ of the description, which is accessible with the `this` keyword. That is, if the description belongs to a [[Room]], you can write descriptions that change:
* Based on the number of players in the room: `<if cond="this.occupants.length > 6">It's a little cramped with so many people in a room this small.</if>`

If the description belongs to an [[Object]], you can write descriptions that change:
* Based on whether the Object's child Puzzle has been solved: `<desc><if cond="this.childPuzzle.solved === true"><s>You examine the poster.</s> <s>It looks like this: https://i.imgur.com/wtUujam.png</s></if><if cond="this.childPuzzle.solved === false"><s>It is too dark to see anything.</s></if></desc>`

If the description belongs to an [[Item]], you can write descriptions that change:
* Based on the number of uses the Item has left: `<desc><if cond="this.uses > 0"><s>It's a bottle of water.</s> <s>You feel thirsty just looking at it.</s></if><if cond="this.uses === 0"><s>It's an empty plastic water bottle.</s></if></desc>`

Note that the examples given above are not the only things you can do with the description's container; they are simply the most helpful and commonly used.

#### Game conditionals
The function which parses descriptions also has access to the entire game. This is most useful when descriptions should change based on the status of a [[Puzzle]]. Because all of the game's data is stored in arrays defined in [game.json](https://github.com/MolSnoo/Alter-Ego/blob/master/game.json), it is easiest to use the [JavaScript find method](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find). Here are just a few examples of ways to use `game` in **if** tags:
* Indicate if a Puzzle is solved or not: `<desc><s>This is a table for praying.</s> <s>On it there are two CANDLES.</s> <if cond="game.puzzles.find(puzzle => puzzle.name === 'CANDLES').solved === true"><s>They are currently lit.</s></if><if cond="game.puzzles.find(puzzle => puzzle.name === 'CANDLES').solved === false"><s>If you lit them, maybe you'd be able to pray for something.</s></if></desc>`
* Indicate if a Puzzle is solved or not when there are several Puzzles with the desired name in different rooms: `<desc><s>You step onto the bridge from the BOTANICAL GARDEN.</s> <if cond="game.puzzles.find(puzzle => puzzle.name === 'LOCK' && puzzle.location.name === 'bridge').solved === true"><s>A mysterious CAVE is behind where the waterfall used to be.</s></if><if cond="game.puzzles.find(puzzle => puzzle.name === 'LOCK' && puzzle.location.name === 'bridge').solved === false"><s>A WATERFALL roars right next to the bridge as you enter, spraying you with a cool mist.</s></if> <s>The bridge arches up slightly over a beautiful lake, and in the middle of the bridge is a GAZEBO.</s> <s>The other end leads to a GREENHOUSE.</s></desc>`
* Indicate which Puzzle of a pair is currently solved: `<desc><s>The terminal appears to control the heat sensor for the freezer.</s> <s>It has two buttons: the OFF BUTTON and the ON BUTTON.</s> <if cond="game.puzzles.find(puzzle => puzzle.name === 'OFF BUTTON').solved === true"><s>The sensor is already off.</s></if><if cond="game.puzzles.find(puzzle => puzzle.name === 'ON BUTTON').solved === true"><s>The sensor is currently on.</s></if></desc>`
* Indicate if there are players in a given Room: `<desc><s>You look through the peephole.</s> <if cond="let room = game.rooms.find(room => room.name === 'hall-1'); room.occupants.length > 0"><s>There's someone in the hall outside.</s></if><if cond="let room = game.rooms.find(room => room.name === 'hall-1'); room.occupants.length === 0"><s>You don't see anyone in the hall.</s></if></desc>`