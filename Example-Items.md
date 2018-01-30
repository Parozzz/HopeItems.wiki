Examples can be good to show the capabilities of the plugin, in addition to, helping you understand how it works.

There were some previous examples in the earlier sections, but many of them were providing all the features to show how they would look. These examples will not be focusing on showing all the features. Instead, provide some creative ideas of how the plugin could be used.


**First Example:**
* This setup will create a "Hunger Log"
* It will feed a player 6 food when the player walks over it
* The cooldown is for 10 seconds for players without a permission
  - Please note: the cooldown is for all blocks of the same type. For example, if a player steps on one hunger log then it will have that cooldown for any other hunger logs the player steps on too.
* For players with the stated permissions, the cooldown takes less time.
* Has many uses such as helping players travel, level up acrobatics from the McMMO plugin, create AFK machines, and so much more!
* Is crafted using this recipe: https://tinyurl.com/y75elj5w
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
  message: '&c You must wait &d{time} &cbefore you can use this block again.'
  permissions: 
    - hopeitems.hungerlog.rank1.cooldown: 5 # 5 seconds
    - hopeitems.hungerlog.rank2.cooldown: 3 # 3 seconds
    - hopeitems.hungerlog.rank3.cooldown: 0 # no cooldown
blockStep:
  Action:
    player:
      - addFood: 6
      - message: '&d You have been fed a bit.'
  Condition:
    player:
      - food: value:<20,message:&cYou are not hungry.
Crafting:
  type: shaped
  shape:
    - opo # Log, Stone Pressure plate, Log
    - odo # Log, Diamond, Log
    - oro # Log, Redstone, Log
  material:
    p: stone_plate:0
    o: log:0
    d: diamond:0
    r: redstone:0</code></pre>

**Second Example**
* This setup will create an "Icy Snowball"
* It will apply a slowness II potion effect for 5 seconds on a player upon impact.
  - Please note: PvP must be enabled for this to work.
* Please note that in the current version of this post (V2_3.2):
  - It does not support giving slowness to mobs.
  - If the snowball does not hit a player when thrown, it will give the potion effect to the player that threw the snowball.
<pre><code>Item:
  id: snow_ball
  name: "&bIcy Snowball"
  lore:
    - "&7Icy fun for"
    - "&7the whole family"
projectile:
  Action:
    player:
      - addPotion: type:slow,duration:5,level:20</code></pre>

**Third Example**
* This setup will create a "Strawberry".
* The food uses a skull item to make it look like an actual strawberry, rather than a carrot named strawberry for example.
* Players cannot place the food. If you want that, it is possible if you used a different setup.
* The item will be removed when right clicked and will add either 3 or 4 food to the player.
* If the player is not hungry, it will not allow the player to eat it and tell them they are not hungry.
<pre><code>Item:
  id: skull_item
  data: 3
  url: "http://textures.minecraft.net/texture/ebcd63ba973f616e8a1bfa427818e6f713df19614be1c50a546d4c67aeeaf"
  name: "&cStrawberry"
  lore:
    - "&7A small"
    - "&7red fruit"
rightInteract:
  removeOnUse: true
  Action:
    player:
      - addFood: 3~4
  Condition:
    player:
      - food: value:<20,message:&cYou are not hungry.</code></pre>