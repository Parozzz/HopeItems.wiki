Examples can be good to show the capabilities of the plugin, in addition to, helping you understand how it works.

There were some previous examples in the earlier sections, but many of them were providing all the features to show how they would look. These examples will not be focusing on showing all the features. Instead, provide some creative ideas of how the plugin could be used.


First Example:
* This setup will create a "Hunger Log"
* It will feed a player 6 food when the player walks over it
* The cooldown is for 10 seconds for players without a permission
  - Please note: the cooldown is for all blocks of the same type. For example, if a player steps on one hunger log then it will have that cooldown for any other hunger logs the player steps on too.
* For players with the stated permissions, the cooldown takes less time.
* Has many uses, such as helping players travel, level up acrobatics from the McMMO plugin, create AFK machines, and so much more!
* Is crafted using this recipe: ![](http://cubeupload.com/im/KIo0f2.png)
<pre><code>Item:
  id: log
  name: "&6Hunger Log"
  lore:
    - "&7Useful for all"
    - "&7kinds of things!"
  flag:
    - hide_enchants
  enchant:
    - durability: 1
Cooldown:
  default: 10 # 10 seconds
  message: “&cYou must wait &d{time} &cbefore you can use this block again.”
  permissions: 
    hopeitems.hungerlog.rank1.cooldown: 5 # 5 seconds
    hopeitems.hungerlog.rank2.cooldown: 3 # 3 seconds
    hopeitems.hungerlog.rank3.cooldown: 0 # no cooldown
blockStep:
  Action:
    player:
      - addFood: 6
      - message: “&dYou have been fed a bit.”
Crafting:
  type: shaped
  shape:
    - opo # Log, Stone Pressure plate, Log
    - odo # Log, Diamond, Log
    - oro # Log, Redstone, Log
  material:
    p: stone_plate
    o: log:0
    d: diamond:0
    r: redstone:0</code></pre>