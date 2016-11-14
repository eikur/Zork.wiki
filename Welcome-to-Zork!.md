Here you will find basic description of the games objectives, a helpful map and the commands to navigate through the world.

Hope you enjoy playing as much as I did creating it :)

Jordi

## Theming
You are a - novice - treasure hunter. You always hoped of obtaining some rare discoveries, but so far the only think you've done is spending your little income in worthless trips.  
This time, however, maybe luck is in your side. You've come to an isolated countryside where technology hasn't arrived yet, to find a rare gem that once belonged to a mythological beast, or so the stories tell.   
And so, your next adventure begins...

## Map
This is the map of the game:
![zork map no spoiler](https://github.com/eikur/Zork/blob/master/map_nospoiler.png)

For a spoiler version click here: https://github.com/eikur/Zork/blob/master/map_spoiler.png

**Warning!** It shows how to exit the _Forest maze_ part of the game!

## Gameplay
### Time progression
In this game, time _does not advance_ until you input a command. You can take as much time as you need to consider the situation and decide what to do.  

### Commands
Below you can find the commands recognized which you can use to advance. Note that all of them have a shortcut and you can use any of them indistinctly. For the syntax example, however, only full commands are specified:
* **_go_** (also **_g_**): Move your character around. You **need** to specify a direction (north / south / east / west / up / down) to know _where to go_. Also, consider that an exit must exist for you to move.  
   * Syntax: `go <direction>`  
   * Usage example:  
   `go north`  (correct)  
   `go outside` (correct usage, bad direction, will be unsuccessful )  
   `go`(not correct, needs an argument)
* **_look_** (also **_l_**): Look at something. You can specify or not what you want to look at:  
   * Syntax: `look` \ `look <target>`  
   * Usage example:  
   `look` No target is specified, check your room and surroundings  
   `look table` Target "table" is specified, inspect it

  You can look at anything inside the room where you are located and any item inside your inventory.
* **_take_** (also **_t_**): Take an item and add it to your inventory. You **need** to specify which item you want to take. If your inventory is full you won't be able to take anything _before_ you free some inventory space.  
   * Syntax: `take <item>`  
   * Usage example:  
   `take apple` (correct)  
   `take house` (correct, but unsuccessful, because you can't carry it)  
   `take`(not correct, needs an argument)  
* **_drop_** (also **_d_**): Drop an item from your inventory. You **need** to specify which item you want to drop, and you **need** to have it stored in your inventory. By default you drop it to the floor, but you can also specify the destination.
   * Syntax: `drop <item>`  / `drop <item> into <destination>
   * Usage example:  
   `drop pencil`  Drop pencil to the floor  
   `drop pencil into chest`  Drop pencil into the chest
* **_use_** (also **_u_**): Use an item. You **need** to specify the item.   
   * Syntax: `use <item>`  
   * Usage example:  
   `use umbrella` Use it so you don't get wet when it rains 
* **_read_** (also **_r_**): Read a written note. You **need** to specify the note, and you must have it in your _inventory_.   
   * Syntax: `read <note_name>`
   * Usage example:  
   `read newspaper` And discover what happens around the world  
* **_open_** (also **_o_**): Open closed items. You **need** to specify the closed item.  
   * Syntax: `open <target>`
   * Usage example:  
   `open mailbox` It will be successful if and only if the trunk is closed
* **_inventory_** (also **_i_**): List your belongings. Useful to know what you are carrying around.  
   * Syntax: `inventory`  
* **_talk_** (also **_tk_**): Talk to something/somebody. You **need** to specify the target.
   * Syntax: `talk <target>`
   * Usage Example:  
   `talk rabbit` Good luck with that though!
* **_duel_** (also **_x_**): Engage in an insult duel with somebody. You **need** to specify the target, AND you **need** to own a sword. It is a duel, after all! Since this is a big "Monkey Island" series easter egg, it has its own section.
   * Syntax: `duel <character>`
   * Usage Example:  
   `duel jack` Good luck against jack! I heard he's tough!

## Dueling
This is the only way of fighting in the game. It is a clear reference to _Monkey Island_ series, and it works in a similar fashion. This is a sword-insult fight like the good old days.
To start a duel you need:  
   * **An adversary**: This one was easy
   * **A sword**: Go find one, caress it, duel with it flawlessly
   * **Your wit**: Be smarter than your rival!

You will be able to duel as much times as you want the same adversary, until you win.  
   * The duel will not be available anymore
   * You will receive a duel prize!

### Duel Flow
A duel is split into turns:  
   * You can either be on the _OFFENSE_, or on the _DEFENSE_  
   * In each turn you either win advantage, or you lose it to your opponent.

The way of getting the advantage depends if you have the initiative or not:  
   * _OFFENSE_: You tell your adversary a creative insult that they don't know how to answer to.  
   * _DEFFENSE_: You answer your adversary's _OFFENSE_ with the correct comeback.

Of course, there is reciprocity: your adversary can get advantage in the same way.

**Key points**  
   1. The one that gets the advantage gets the _OFFENSE_ for next turn, and the one that loses it the _DEFENSE_  
   2. Nobody can repeat any insult, the list will grow thin during the duel. 

**Victory condition**: Get an advantage 3 times over your adversary.  
**Defeat condition**: Your adversary gets an advantage 3 times. 



