Here is a list of every commands and permissions of the plugin. permissions with wildcards `*` such as `nodewar.command.empire.*` are available too.

## Basic commands

| Syntax | permission | default | description | 
| ------ | ---------- | ------- | ----------- |
| `/nodewar` | nodewar.command | true | display the list of commands |
| `/nodewar admin` | nodewar.command.empire | OP | Displays a list of admin commands |
| `/nodewar empire` | nodewar.command.empire | true | Displays a list of empire commands |
| `/nodewar help` | nodewar.command.help | true | display the list of commands |

## Empire commands

| Syntax | permission | default | description | 
| ------ | ---------- | ------- | ----------- |
| `/nodewar empire create [empire]` | nodewar.command.empire.create | true | (Empireless only) Creates an empire and the creator become owner of it.|
| `/nodewar empire edit` | nodewar.command.empire.edit | true | (Owner only) Display the commands of empire edition commands |
| `/nodewar empire disband` | nodewar.command.empire.disband | true |(Owner only) disband the empire.|
| `/nodewar empire join [empire]` | nodewar.command.empire.join | true | Joins an empire|
| `/nodewar empire leave` | nodewar.command.empire.leave | true | Leave current empire|

### Empire edition commands

| Syntax | permission | default | description | 
| ------ | ---------- | ------- | ----------- |
| `/nodewar empire edit display [value] ... ` | nodewar.command.empire.edit.display | true | (Owner only) Changes the displayed name, spaces are allowed |
| `/nodewar empire edit friendlyfire [boolean]` | nodewar.command.empire.edit.friendlyfire | true | (Owner only) Allow allied player to beat eachothers |
| `/nodewar empire edit bossbarcolor [value]` | nodewar.command.empire.edit.bossbarcolor | true | (Owner only) Changes the bossbar color of the empire on advantages and owns - RED, BLUE, YELLOW, GREEN, WHITE, PURPLE, PINK |
| `/nodewar empire edit color [value]` | nodewar.command.empire.edit.color | true | (Owner only) Changes the color displayed on the dynmap on territory owns. #RRGGBB (hexadecimal) |

## Admin commands

| Syntax | permission | default | description | 
| ------ | ---------- | ------- | ----------- |
| `/nodewar admin empire` | nodewar.command.admin.empire | OP | displays list of commands for empires |
| `/nodewar admin player` | nodewar.command.admin.player | OP | displays list of commands for players |
| `/nodewar admin territory` | nodewar.command.admin.territory | OP | displays list of commands for territory |


### Admin Empire commands

| Syntax | permission | default | description | 
| ------ | ---------- | ------- | ----------- |
| `/nodewar admin empire create [empire]` | nodewar.command.admin.empire.create | OP | Create a new empty empire. |
| `/nodewar admin empire edit [empire] [option] [value]` | nodewar.command.admin.empire.edit | OP | Changes some options of the selected empire (like the Empire edit commands) |
| `/nodewar admin empire disband [empire]` | nodewar.admin.empire.disband | OP | Disband the selected empire. |

### Admin player commands

| Syntax | permission | default | description | 
| ------ | ---------- | ------- | ----------- |
| `/nodewar admin player setempire [player] [empire]` | nodewar.command.admin.player.setempire | OP | Set empire to player |
| `/nodewar admin player removeempire [player]` | nodewar.command.admin.player.removeempire | OP | Remove empire to player |

### Admin territory commands

The location must be a duo of World/Territory (such as `Earth/France`, `Earth/US` or `Earth/*`). Use a `*` behind a world will affect every territories inside.

| Syntax | permission | default | description | 
| ------ | ---------- | ------- | ----------- |
| `/nodewar admin territory setowner [world]/[territory] [value]` | nodewar.command.admin.territory.setowner | OP | Sets the empire as owner of the selected territory |
| `/nodewar admin territory neutralize [world]/[territory]` | nodewar.command.admin.territory.neutralize | OP | Removes all owners of a territory |
| `/nodewar admin territory vulnerable [world]/[territory] [value]` | nodewar.command.admin.territory.vulnerable | OP | Toggle vulnerability of territory |