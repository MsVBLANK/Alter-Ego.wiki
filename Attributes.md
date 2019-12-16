This page details all attributes that can be applied to a status effect and what its exact effect is on a player.

* `disable all`
   * Disables all commands.
* `disable [command]`
   * Disables the given command.
* `enable [command]`
   * Enables the given command when the player has a Status Effect with the `disable all` attribute.
* `enable say`
   * Enables the say command, which is disabled by default.
* `no channel`
   * Removes the player from the channel of the room they're in.
* `hear room`
   * All messages from other players in the room will be sent to the player via DM.
* `see room`
   * All Narrations (including those from the moderators) that are sent to the room the player is in will be sent to the player via DM, unless the player has the `no sight` attribute.
* `see occupants`
   * When this player moves to a new room, they will be sent the list of other players in that room via DM, unless they have the `no sight` attribute.
* `hidden`
   * Narrations regarding the player will not be sent to the room channel they inhabit. Player cannot be whispered to or stolen from. Player will not appear in the list of occupants when a player with the `see occupants` attribute enters the room.
* `concealed`
   * Replaces the player's display name with "A masked figure". Player cannot be whispered to or stolen from.
* `no speech`
   * Any message the player sends to a room or whisper channel will be deleted.
* `no hearing`
   * All messages from other players in the room will be deleted.
* `no sight`
   * Player will not receive a description of the room they enter. Overrides `see room` and `see occupants` attributes.
* `acute hearing`
   * All messages from other players in adjacent rooms will be sent to the player via DM. All whisper messages from other players in the same room will be sent to the player via DM.
* `low intelligence`
   * Reduces the player's clue level during an investigation.
* `high intelligence`
   * Raises the player's clue level during an investigation.
* `all or nothing`
   * All die rolls when the player is the attacker will be the minimum or maximum possible for the die before modifiers are applied. For example, if the die is a d20, all of the player's rolls will be 1 or 20 before modifiers.
* `coin flipper`
   * All die rolls when the player is the attacker will have a 50% chance of having a modifier of +1 applied if the player has a coin in their inventory.
* `unconscious`
   * Player will not be notified if an item is stolen from them. Player cannot be whispered to.
