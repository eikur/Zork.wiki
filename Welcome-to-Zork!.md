Here you will find basic description of the games objectives, a helpful map and the commands to navigate through the world.

Hope you enjoy playing as much as I did creating it :)

Jordi

## Theming
You are a - novice - treasure hunter. You always hoped of obtaining some rare discoveries, but so far the only think you've done is spending your little income in worthless trips.  
This time, however, maybe luck is in your side. You've come to an isolated countryside where technology hasn't arrived yet, to find a rare gem that once belonged to a ruthless beast, or so the stories tell.   
And so, your next adventure begins...

## Map
Map here <<>>

## Gameplay
### Time progression
In this game, time _does not advance_ until you input a command. You can take as much time as you need to consider the situation and decide what to do.  
_However_, inputting a command with wrong syntax _does_ count. You have been warned.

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
* **_drop_** (also **_d_**): Drop an item from your inventory. You **need** to specify which item you want to drop, and you **need** to have it stored in your inventory.  
   * Syntax: `drop <item>`  
   * Usage example:  i.e. having a pencil in your inventory  
   `drop pencil`  (correct)  
   `drop rubber`  (correct, but unsuccessful)  
   `drop` (not correct, needs an argument)
* **_throw_** (also **_th_**): Throw an item from your inventory at something. You **need** to specify which item you want to throw, and optionally the target.  
   * Syntax: `throw <item>` / `throw <item> at <target>`    
   * Usage example:  
   `throw pencil` is equivalent to `drop pencil`  
   `throw pencil at direwolf` throws an object at direwolf. Depending on the object and the target the results may vary.
* **_use_** (also **_u_**): Use an item. You **need** to specify the item, and you can optionally specify the target.   
   * Syntax: `use <item>` \ `use <item> with <target>`  
   * Usage example:  
   `use umbrella` Use the item, because it can be used by itself  
   `use key with chest` Because the key by itself can't be used, and chests are usually opened with keys.
* **_inventory_** (also **_i_**): List your belongings. Useful to know what you are carrying around.  
   * Syntax: `inventory`  
* **_status_** (also **_s_**): Check how well (or bad) you are doing.
   * Syntax: `status`  
* **_attack_** (also **_a_**): Attack something/somebody, and you can use an item. You **need** to specify what/who to attack, and if you use an item, you should have it in your inventory.  
   * Syntax: `attack <target>` \ `attack <target> with <item>`  
   * Usage example:  
   `attack direwolf` Attack direwolf with your bare hands - Use under your responsibility  
   `attack direwolf with umbrella` Much better attack option :)



