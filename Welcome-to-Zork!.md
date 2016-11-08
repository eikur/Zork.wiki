Here you will find basic description of the games objectives, a helpful map and the commands to navigate through the world.

Hope you enjoy playing as much as I did creating it :)

Jordi

## Theming
You are a hunter 


## Map
Map here <<>>

## Gameplay + Useful commands
In this game, time _does not advance_ until you input a command. You can take as much time as you need to consider the situation and decide what to do.  
_However_, inputting a command with wrong syntax _does_ count. You have been warned.

Below you can find the commands recognized which you can use to advance. Note that all of them have a shortcut and you can use any of them indistinctly. For the syntax example, however, only full commands are specified:
* **_go_** (also **_g_**): Move your character around. You **need** to specify a direction (north / south / east / west) to know _where to go_. Also, consider that an exit must exist for you to move.  
   Syntax: `go <direction>`  
   * Usage example:  
   `go north`  (correct)  
   `go outside` (correct usage, bad direction, will be unsuccessful )  
   `go`(not correct, needs an argument)
* **_look_** (also **_l_**): Look at something. You can specify or not what you want to look at:
  1. If nothing is specified, check your room and surroundings: `look`
  2. If something is specified, inspect it: `look name_to_inspect` i.e. `look table`

  You can look at anything inside the room where you are located and any item inside your inventory.
* **_take_** (also **_t_**): Take an item and add it to your inventory. You **need** to specify which item you want to take. If your inventory is full you won't be able to take anything _before_ you free some inventory space.  
   Usage example:  
   `take apple` (correct)  
   `take house` (correct, but unsuccessful, because you can't carry it)  
   `take`(not correct, needs an argument)  
* **_drop_** (also **_d_**): Drop an item from your inventory. You **need** to specify which item you want to drop, and you **need** to have it stored in your inventory.  
   Usage example:  i.e. having a pencil in your inventory  
   `drop pencil`  (correct)  
   `drop rubber`  (correct, but unsuccessful)  
   `drop` (not correct, needs an argument)
* **_throw_** (also **_th_**): Throw an item from your inventory at something. You **need** to specify which item you want to throw, and optionally the target.  
   Syntax: `throw <object_name>` / `throw <object_name> at <target>`    
   1. If no target is specified, the command is equivalent to drop: `throw pencil`  
   2. If 
* **_inventory_** (also **_i_**): Print your belongings. Useful to know what you are carrying around.
* **_status_** (also **_s_**): Check how well (or bad) you are doing.
* **_attack_** (also **_a_**): Attack something/somebody. You **need** to specify what/who to attack.  
   Usage example:  
   `attack direwolf` (correct)  
   `attack tree`(correct, but why would you want to attack the tree?)  
   `attack`(not correct, missing target)

