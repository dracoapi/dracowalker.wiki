There are 3 routes
* `stand`: stand still, don't move
* `stops`: go from stop to stop
* `creatures`: go from creature to creature, or stop of no creature around

You can also modify behavior in config to make it follow roads or not.  
By default (`behavior.followroads` = `true`), the walker follow roads as defined by Google maps. If you set it to `false`, it will go straight from object to object. It will be less human but more effective.