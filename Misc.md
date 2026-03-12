> **Misc**
Contains various miscellaneous, but useful stuff.


## Predicate: <code>vred_lib:stuff</code>
This predicate includes entities that shouldn't be targeted.
It includes:

- Display entities;
- Entities being ridden;
- Dropped items;
- Arrows.





## Predicate: <code>vred_lib:id_check</code>
Simple <code>id</code> system. Each player gets a <code>vred_lib.id</code> score.  

You can use a predicate to check if the player has the same ID as the specified ID (stored in a fake player on a scoreboard). 
In this case, this predicate will only trigger if the player’s <code>vred_lib.id</code> score is equal to the <code>vred_lib.id</code> score of the fake player (#temp). 




## Score: <code>vred_lib.config</code>

This score will be used for different mod compats. The mod name is stored with acronym. The main and only example at the moment is **Iron's Spells and Spellbooks**.

To check if the mod is present, check the <code>vred_lib.config</code> score of the fake player <code>#iss_compat</code>. 
If the score is 1, that means the mod is present. **The detection works by using a command from the mod.**
There's also the <code>vred_lib.iss.mana</code> score, which can be used to check the amount of mana of the player.

The compatibilies will be expanded in the future with more mods, be sure to send some suggestions!


## Tag: <code>1slot_tag</code>
This tag checks if the player has at least 1 free inventory and hotbar slot. If it has one, the player will have the tag.


## Custom Projectiles

You can add custom projectiles. These projectiles are very barebones and don't even have gravity (will changed in the future).

To add a custom projectile, 
```
scoreboard players operation #test vred_lib.id = @s vred_lib.id
execute rotated as @s anchored eyes positioned ~ ~-1 ~ run function vred_lib:projectile/summon {id:"<projectile_id>"}
function vred_lib:projectile/throw {id:"<projectile_id>"}
```
This will spawn the projectile with the <code><projectile_id></code>. 
To change the behaviour and data of said projectile, target it back in the tick function. It has a built-in timer, called <code>rayAge</code>.

The <code>throw</code> function will save a copy of the item and reduce the amount of the item in the main hand.

Later then use <code>function vred_lib:projectile/return {id:"<projectile_id>"}</code> as the projectile to make the item return to the owner.