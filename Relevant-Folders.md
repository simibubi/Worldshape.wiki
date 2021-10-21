Worldshape operates on modpack-level, this means that the `worldshape` directory to control worldgen in your game will be located inside the instance folder. Other folders you might know from the instance folder are `screenshots`, `logs` or the `mods` folder, too.

* Worldshape creates this folder automatically once it's launched with the game.
<br>
Inside the worldshape folder can be the following:  

* The `data` folder, containing namespaced datapacks. This is where your structures, template pools, and other vanilla-type worldgen elements are placed. most changes here can be reloaded in game simply by re-joining.

  * The `data/<datapack_name>/structure_spawners` folder, containing structure placement configurations. Changes in this folder will require re-launching your game.  
See [[Custom Structures]] for more information.