Creating an empire is really simple and there is multiple ways.

You can create and manage as a player or OP with commands:

ADMIN:
* Create with : /nodewar admin empire create [Name]
* Manage with : /nodewar admin empire edit [Name] [Option] [value]
* Disband with: /nodewar admin empire disband [name]

Player:
* Create with : /nodewar empire create [Name]
* Manage with : /nodewar empire edit [Name] [Option] [value]
* Disband with: /nodewar empire disband [name]


You just have this file in plugins/Nodewar/empires/ structure to follow:

```yaml
#plugins/Nodewar/empires/empirefileexample.yml
<String>: #id
  display: <String>
  boss-bar-color: <RED, BLUE, YELLOW, GREEN, WHITE, PURPLE, PINK>
  friendly-fire: <Boolean>
  owner-uuid: <String>
```

The ID of an empire must be unique no matter the file, please do not use special characters such as quotes or spaces.
* display: Compatible with Minecraft format and hex colors, it determines the usually displayed name of the empire.
* boss-bar-color: Compatible only with RED, BLUE, YELLOW, GREEN, WHITE, PURPLE or PINK, it displays the bar for every players on a vulnerable territory or point when their empire are conquering a point or defending an area.
* friendly-fire: true or false. Whether if the players of a same empire can deal damage eachother.
* owner-uuid: The owner of the empire, if needed.