## SIMPLE COMMANDS

`/nodewar`                                          : nodewar (default)                : Displays help

`/nodewar help`                                     : nodewar.help (default)           : Displays help

`/nodewar empire`                                   : nodewar.empire (default)         : Displays empire help commands

`/nodewar empire create [empire]`                   : nodewar.empire.create (default)  : (Empireless only) Creates an empire and the creator become owner of it.

`/nodewar empire edit [option] [value]`             : nodewar.empire (default)         : (Owner only) Changes the display, friendly fire, bossbar color of the empire or the owner.

`/nodewar empire disband`                           : nodewar.empire.disband (default) : (Owner only) disband the empire.

`/nodewar empire join [empire]`                     : nodewar.empire.join (default)    : Join an empire. Player only

`/nodewar empire leave`                             : nodewar.empire.leave (default)   : Leave current empire. Player only

`/nodewar admin`                                    : nodewar.admin (OP)               : Displays admin help

`/nodewar admin player [player]`                    : nodewar.admin.player (OP)        : displays gui for player management. Player only

`/nodewar admin territory`                          : nodewar.admin.territory (OP)     : displays gui for world/territory/point management. Player only

`/nodewar admin empire create [empire]`             : nodewar.admin.empire.set (OP)    : Create a new empty empire.

`/nodewar admin empire edit [empire] [option] [value]` : nodewar.admin.empire.set (OP)    : Changes some options of the selected empire (owner, friendly fire, bossbar color, display)

`/nodewar admin empire disband [empire]`            : nodewar.admin.empire.disband (OP)    : Disband the selected empire.

`/nodewar admin empire set [player] [empire]`       : nodewar.admin.empire.set (OP)    : Set empire to player

`/nodewar admin empire remove [player]`             : nodewar.admin.empire.remove (OP) : Remove empire from player


***


## NODEWAR TERRITORY COMMANDS

Territory commands uses the location as a cascade like this `world/territory/point`.
* Use the world only will affect every territories (and points) in the selected world. 
`ex: /nodewar territory earth setempire RED` -> In the world earth, all territories and points are now owned by RED 
* Use only the world/territory will affect the territory AND his points.
`ex: /nodewar territory earth/europe setempire BLU` -> In the territory europe in world earth, all points are now owned by BLU
* Use only the world/territory/point will affect the point.
`ex: /nodewar territory earth/europe/france setempire GRAY` -> The point france inside the territory europe in world earth is now owned by GRAY empire.

`/nodewar territory`                    : nodewar.territory (OP)            : Displays help for territory commands

`/nodewar territory [[world]/[territory]] vulnerability [true/false]`  : nodewar.territory.vulnerability (OP)      : Enable or disable territory vulnerability to assaults

`/nodewar territory [[world]/(territory)/(point)] setempire [empire]`  : nodewar.territory.setempire (OP)  : Set the empire as owner of location

`/nodewar territory [[world]/(territory)/(point)] neutralize`          : nodewar.territory.neutralize (OP)            : Remove current empire owner from location