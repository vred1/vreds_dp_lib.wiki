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


## Custom Particles

You can add custom particles. These particles are very barebones and are just fancy item displays that move.
To spawn a custom projectile you first need to add the data function in this tag: #vred_lib:particle_load

```# data/example/function/particle_load.json
{
    "replace": false,
    "values": [
      "example:particle/load"
    ]
  }
  

# data/example/function/particle/load.mcfunction
## beetroot particle, hell yeah
item replace entity @s[tag=<particle.id>] contents with beetroot
```

In order to summon it:
```
function vred_lib:particle_system/test/1 {id:<particle.id>,count:<count>,dx:<dx>,dy:<dy>,dz:<dz>,scale:<scale>,\
speed:<speed> lifetime:<lifetime>,\
owner_id:<owner_id, vred_lib.id score of the particle owner>}
```

- `<particle.id>` is the particle id (**string**).
- `<dx>`,`<dy>`,`<dz>` indicate the area in which the particle will be spawned (**integer**).
- `<speed>` is used to calculate the speed of the particle (**integer**, max is 10).

Actual speed = (<speed> / 10 blocks )/ tick
- `<lifetime>` how long the particle will last (**integer**, arbitrary).
- `<owner_id>` is the vred_lib.id score of the owner of the particle (either can be "none" or **integer**). If it's none, the particle has just no owner.

Back to our example:
```
function vred_lib:particle_system/test/1 {id:<particle.id>,count:15,dx:0,dy:0,dz:0,scale:1,speed:1,lifetime:20,owner_id:none}
```