This page details all puzzle types and how they work.

* `password`
   * Requires the player to enter a password. The password is case sensitive. Once a password puzzle is solved, it can never be unsolved without moderator intervention.
* `interact`
   * Only requires the player to use the puzzle/parent object in order to solve it. If the puzzle requires an item, the player will have to use the specified item on the puzzle in order to solve it.
* `toggle`
   * Behaves nearly the same as an interact puzzle, however using the puzzle/parent object again will unsolve it. The message in the "Puzzle Already Solved" cell will be sent to the player when the puzzle is unsolved. This puzzle type is useful for switches, levers, etc.
* `combination lock`
   * Requires the player to enter a combination to open the lock. The puzzle can be unsolved and thus locked again by using the wrong combination.
* `key lock`
   * Requires the player use the required item in order to open the lock. Nearly the same as an interact puzzle with an item requirement, but can be unsolved and thus locked by using the required item again. If no required item is given, behaves almost identically to a toggle puzzle, but the unsolved message sent to the player's DMs cannot be specified.
