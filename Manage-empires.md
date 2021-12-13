Creating an empire is really simple. Actually you just have this structure to follow:

```yaml
#plugins/Nodewar/empires/empirefileexample.yml
<String>: #id
  display: <String>
  boss-bar-color: <RED, BLUE, YELLOW, GREEN, WHITE, PURPLE, PINK>
  friendly-fire: <Boolean>
```

The ID of an empire must be unique no matter the file, please do not use special characters such as quotes or spaces.
* display: Compatible with Minecraft format and hex colors, it determines the usually displayed name of the empire.
* boss-bar-color: Compatible only with RED, BLUE, YELLOW, GREEN, WHITE, PURPLE or PINK, it displays the bar for every players on a vulnerable territory or point when their empire are conquering a point or defending an area.
* friendly-fire: true or false. Whether if the players of a same empire can deal damage eachother.