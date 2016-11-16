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
* **_talk_** (also **_k_**): Talk to something/somebody. You **need** to specify the target.
   * Syntax: `talk <target>`
   * Usage Example:  
   `talk rabbit` Good luck with that though!
* **_duel_** (also **_x_**): Engage in an insult duel with somebody. You **need** to specify the target, AND you **need** to own a sword. It is a duel, after all! Since this is a big "Monkey Island" series easter egg, it has its own section.
   * Syntax: `duel <character>`
   * Usage Example:  
   `duel jack` Good luck against jack! I heard he's tough!

