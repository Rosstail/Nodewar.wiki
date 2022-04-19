## WORLDS

To enable the conquest system in a world, you just have to add a folder with the name of your world in `plugins/Nodewar/worlds/`
* Example for the world `Earth` : `plugins/Nodewar/worlds/Earth/`

Inside, you can create every .yml files you want to organize your territories.

## TERRITORIES

You can put unlimited amount of file on the world folder.
You can put unlimited amount of territories on a single file.

```yaml
#plugins/Nodewar.worlds/worldname/filename.yml

<territoryName>:
  options:
    display: <String>
    region: <String>
    max-resistance: <int>
    must-connect-to-node: <boolean>
    is-vulnerable: <boolean>
    is-node: <boolean>
  can-attack:
    - <String>
    - <String>
  capture-points:
    point1: #Check the point system below
```

* <territoryName> : The identifier of the territory. Must be unique per world and contains simple characters, please avoid quotes or spaces.
* <territoryName>.options.display : The displayed name of territory in commands, messages, GUI and bossbar. Compatible with Minecraft text format and hexadecimals.
* <territoryName>.options.region: : set the worldguard region name you want as a territory. Should be unique per world.
* <territoryName>.options.max-resistance : The score that a territory can take before cancelling an assault or being captured.
* <territoryName>.options.must-connect-to-node : Default on True: if set, an attacker empire must have a node linked to this territory in order to capture it.
* <territoryName>.options.is-vulnerable : Set the territory as vulnerable or not by default. Useful to create an empire spawn and losing everything.
* <territoryName>.options.is-node: False by default. If set to true, an empire without territory can capture this territory if this node does not need another node linked to this territoryto be captured.
* <territoryName>.options.must-connect-to-node: If set to true, The attacking empire must have at least one node linked to this territory to engage. If unset, it is read by default as FALSE if territory is a node. If not a node, the default value will be TRUE.
* <territoryName>.can-attack: a list of territories identifier this territory can attack.


## CAPTURE POINTS

You can put unlimited amount of points in a territory. Points can be outside the territory region. You can put no point to avoid conquest even with a vulnerable territory.

```yaml
#same file
<territoryName>:
    options:
        #hp, vulnerability, display, region, etc...
        capture-points:
            <pointRegionName>:
                display: <String>
                bonus-conquer-point: <int>
                max-capture-time: <int>
                attacker-ratio-needed: <float>
            <point2RegionName>:
                #here we go again
```

* <territoryName>.options.capture-points.<pointRegionName>: Set the worldguard region name used as capture point. Should be unique per world.
* <territoryName>.options.capture-points.display: The displayed name of point in commands, messages, GUI and bossbar. Compatible with Minecraft text format and hexadecimal colours.
* <territoryName>.options.capture-points.bonus-conquer-point: the amount of points inflicted or restored to the territory it belongs, depending if the owner is attacker or defender.
* <territoryName>.options.capture-points.max-capture-time: The time needed to change the point status. For an entire capture, must be done twice: neutral then capture.
* <territoryName>.options.capture-points.attacker-ratio-needed: The ratio of player of the stronger attacker empire (multiple empire attacking the same point are just struggling unless an * empire is way stronger) against the defender empire. 1 means that all players must be from a unique attacker nation, when 0.5 means that 50% percent of players on point must be from the strongest attacking empire against the defenders.

***


Some datas will be writed on the territory/point files, such as health, territory owner and vulnerability inside `<territoryName>.data`. Be careful upon edition if the server changes territory or points data.
