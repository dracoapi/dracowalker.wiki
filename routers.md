## Config
There are 4 routers
* `human`: get the first thing around (creature, chest or stop) and go there.
* `stand`: stand still, don't move
* `stops`: go from stop to stop (loot!=
* `creatures`: go from creature to creature, or stop of no creature around

You can also modify behavior in config to make it follow roads or not.  
By default (`behavior.followroads` = `true`), the walker follow roads as defined by Google maps. If you set it to `false`, it will go straight from object to object. It will be less human but more effective.

## Examples
### Human, following roads
![](https://github.com/dracoapi/dracowalker/raw/screenshots/human%20following%20roads.png)

### Human, not following roads
![](https://github.com/dracoapi/dracowalker/raw/screenshots/human%20not%20following%20roads.png)

### Stops router, follow roads
![](https://github.com/dracoapi/dracowalker/blob/screenshots/stops%20router%20-%20follow%20roads.png?raw=true)

### Stops router, don't follow roads
![](https://github.com/dracoapi/dracowalker/blob/screenshots/stops%20router%20-%20do%20not%20follow%20roads.png?raw=true)

## Creature router, don't follow roads
![](https://github.com/dracoapi/dracowalker/blob/screenshots/creature%20-%20do%20not%20follow%20roads.png?raw=true)
