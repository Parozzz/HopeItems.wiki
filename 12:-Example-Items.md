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
* It will apply a slowness II potion effect for 5 seconds on a player or mob upon impact.
  - Please note: If it doesn't work, make sure overridePvP is set to true in the config.
<pre><code>Item:
  id: snow_ball
  name: "&bIcy Snowball"
  lore:
    - "&7Icy fun for"
    - "&7the whole family"
projectile:
  removeOnUse: true
  projectileDamageType: damaged
  Action:
    mob:
      - addPotion: type:slow,duration:5,level:2
    player:
      - addPotion: type:slow,duration:5,level:2</code></pre>

**Third Example**
* This setup will create a "Strawberry".
* The food uses a skull item to make it look like an actual strawberry, rather than a carrot named strawberry.
* Players cannot place the food.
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

**Fourth Example**
* This example will create a "Flower of Restoration"
* It gives level 1 regeneration for 8 seconds when right clicked.
  - Please note that in the code it says "level:0". For programming, everything generally starts at 0 not 1. Meaning level 1 would be "level:0", level 2 would be "level:1", etc.
* An important thing to note is the data will change the sub-type of the item. In this case, there are multiple flowers called "red_rose" so to choose an orange tulip, for example, the data needs to be 5. This is because the item id of orange tulips is 38:5.
<pre><code>Item:
  id: RED_ROSE
  data: 5
  name: "&cFlower of Restoration"
  lore:
    - "&7A flower grown by"
    - "&7earth elementals"
  flag:
    - hide_enchants
  enchant:
    - durability: 1
rightinteract:
  removeOnUse: true
  Action:
    player:
      - addPotion: type:regeneration,duration:8,level:0</code></pre>

**Fifth Example**
* This example will create a "One Shot Wonder" arrow.
* If it hits a mob, it will kill the mob instantly.
* If it hits a player, it will kill the player with that single shot.
* If it misses, it will kill the player that shot the arrow. It's a strong arrow, but with great power comes great ~~responsibility~~ risk.
* Requires a plugin that has the /kill command. Essentials and EssentialsX both provide this.
<pre><code>Item:
  id: arrow
  name: "&6One Shot Wonder"
  lore:
    - "&7Ultimate power."
    - "&7Just don't miss."
  amount: 1
  flag:
    - hide_enchants
  enchant:
    - arrow_fire: 1
projectile:
  removeOnUse: true 
  projectileDamageType: Mutual
  Action:
    player:
      - opcommand: kill {player}
    mob:
      - addPotion: type:HARM,duration:10,level:20</code></pre>