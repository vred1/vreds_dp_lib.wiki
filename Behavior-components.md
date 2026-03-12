> Let's switch to the **Behaviour Components**!
These will run functions in a specific condition.
These require a certain slot to work with:

<code>mainhand:{...}</code> in mainhand.

<code>offhand:{...}</code> in offhand.

<code>head:{...}</code> head slot.

<code>chest:{...}</code> chest slot.

<code>legs:{...}</code> chest slot.

<code>feet:{...}</code> chest slot.

<code>all:{...}</code> all the previous slots.

<code>hand:{...}</code> either hand.

<code>armor:{...}</code> any armor slot.


## Component: <code>on_hit_effect</code>

**boolean**

This will run a command on hit.
The function that will be run is this:

```
data/<namespace>/function/<weapon_id>/on_hit.mcfunction
```

  **Example:**

```give @s bow[custom_data={vred_lib:{id:"example:fast_bow",weapon_id:fast_bow,namespace:example,hand:{on_hit_effect:true}}}]```

```
# data/example/function/fast_bow/on_hit.mcfunction
give @s arrow
say I hit an entity!
```

When hitting an entity (either arrow or hand) it will give an arrow to the player.



## Component: <code>entity_hit_effect</code>

**boolean**

This will run a command when recieving a hit.
The function that will be run is this:

```
data/<namespace>/function/<weapon_id>/entity_hit.mcfunction
```


  **Example:**

```give @s stick[custom_data={vred_lib:{id:"example:strong_shield",weapon_id:strong_shield,namespace:example,offhand:{entity_hit_effect:true}}}]```

```
# data/example/function/strong_shield/entity_hit.mcfunction
effect give @s resistance 4 1 true
execute rotated as @s on attacker run tp @s ^ ^ ^2
```

While holding the shield in offhand, recieving a hit from an entity will push it away by 2 blocks.



## Component: <code>on_kill</code>

**boolean**

This will run a command when kiling an entity.
The function that will be run is this:

```
data/<namespace>/function/<weapon_id>/on_kill.mcfunction
```

  **Example:**

```give @s iron_sword[custom_data={vred_lib:{id:"example:bloodlust",weapon_id:bloodlust,namespace:example,mainhand:{on_kill_effect:true}}}]```

``` 
# data/example/function/bloodlust/on_kill.mcfunction

effect give @s strength 10 1 true
```

After killing an entity, the user will get strength 2 for a few seconds.




## Component: <code>double_sneak_effect</code>

  **boolean**


This will run a command when pressing the sneak button twice in a small amount of time. 
The command will be run as such:

```
data/<namespace>/function/<weapon_id>/double_sneak.mcfunction
```

  **Example:**

```give @s stick[custom_data={vred_lib:{id:"example:very_cool_stick",weapon_id:very_cool_stick,namespace:example,hand:{double_sneak:true}}}]```

<code> 
# data/example/function/very_cool_stick/double_sneak.mcfunction

effect give @s speed 2 2
</code>

This will make the stick give speed 3 when tapping the sneak button twice in quick succession(while holding the item in either hand).



## Component: <code>tap_sneak_effect</code>

  **boolean**


This will run a command when sneaking once (tapping). 
The command will be run as such:

```
data/<namespace>/function/<weapon_id>/tap_sneak.mcfunction
```

  **Example:**

```give @s diamond_boots[custom_data={vred_lib:{id:"example:jumping_boots",weapon_id:jumping_boots,namespace:example,feet:{tap_sneak:true}}}]```

```
# data/example/function/jumping_boots/tap_sneak.mcfunction
effect give @s jump_boost 3 1
particle cloud ^ ^ ^ 0 0 0 0.2 30
```

This will make the boots give jump boost and emit particles when tapping sneak.



## Component: <code>interaction</code>

  **string**


This component will spawn an interaction entity in front of the player while the player is holding the item in the main hand. The interaction entity can be used for both right and left click and the functions will be ran like this: 
```
data/<namespace>/function/<weapon_id>/left_click.mcfunction
data/<namespace>/function/<weapon_id>/right_click.mcfunction
```

If it's "interaction:no_shift", the interaction entity will always be there.
If it's "interaction:shift", the interaction entity will only appear while the player is shifting.

**Example:**
```
give @s netherite_shovel[custom_data={vred_lib:{id:"example:offbrand_spear",weapon_id:offbrand_spear,interaction:no_shift}}]
```

``` 
# data/example/function/offbrand_spear/left_click.mcfunction
say left click
```

``` 
# data/example/function/offbrand_spear/right_click.mcfunction
say right click
```



## Component: <code>no_interaction_right_click</code>

  **boolean**


This will run a command while holding right click. It requires the food component:  <code>minecraft:food={nutrition:0,saturation:0,can_always_eat:1b,eat_seconds:1000000}</code>
The function will be ran constantly while holding right click.

```
data/<namespace>/function/<weapon_id>/right_click.mcfunction
```

  **Example:**

```give @s blaze_rod[custom_data={vred_lib:{id:"example:hot_rod",weapon_id:hot_rod,namespace:example,no_interaction_right_click:1b}},food={nutrition:0,saturation:0,can_always_eat:1b,eat_seconds:1000000}]```


```
# data/example/function/hot_rod/right_click.mcfunction
execute anchored eyes run particle flame ^ ^ ^1
execute anchored eyes run particle flame ^ ^ ^2
execute anchored eyes run particle flame ^ ^ ^3
```



## Component: <code>weapon_type:bow</code>

  **string**

This will create a custom item like a bow that doesn't require arrows. To make the effect look better, use matching custom model data between base item and bow.
The component requires the food component:  <code>minecraft:food={nutrition:0,saturation:0,can_always_eat:1b,eat_seconds:1000000}</code>
And will require a base item: <code>{vred_lib:{base_item:"<item_id"}}</code>

It can run a function when shooting the "arrow":

```
data/<namespace>/function/<weapon_id>/shot.mcfunction
```

  **Example:**

<code>give @s breeze_rod[custom_data={vred_lib:{id:"example:tnt_wand",weapon_id:tnt_wand,namespace:example,weapon_type:bow,base_item:"minecraft:breeze_rod"}}]</code>

```
# data/example/function/tnt_wand/shot.mcfunction
execute if score @s component.bow.timer matches 21.. run summon tnt ^ ^ ^5 {Fuse:0s}
```

If the bow-like item has been in use more than 21 ticks, it will summon a tnt 5 blocks foward.  **This will only work in the main hand**.



## Component: <code>scrollable</code>

  **boolean**

When dropping the item from the main hand, it reference an item modifier based on the <code>map_id</code> component.
This is a brand new system I made for displaying item descriptions, as each item modifier can reference a different lore page and change the <code>map_id</code> to go on the next page.


```
data/<namespace>/item_modifier/page/<weapon_id>/<n>.json
```

  **Example:**

```give @s diamond_sword[custom_data={vred_lib:{id:"example:multitool",weapon_id:multitool,namespace:example,scrollable:1b}},map_id=1,unbreakable={}]```


```
# data/example/item_modifier/page/multitool/1.json (you can't have comments in json)
[{function:"set_item",item:"minecraft:netherite_axe"},{function:"set_components",components:{map_id:2}}]

# data/example/item_modifier/page/multitool/2.json 
[{function:"set_item",item:"minecraft:diamond_pickaxe"},{function:"set_components",components:{map_id:3}}]

# data/example/item_modifier/page/multitool/2.json 
[{function:"set_item",item:"minecraft:diamond_pickaxe"},{function:"set_components",components:{map_id:3}}]

# data/example/item_modifier/page/multitool/3.json 
[{function:"set_item",item:"minecraft:diamond_shovel"},{function:"set_components",components:{map_id:4}}]

# data/example/item_modifier/page/multitool/4.json 
[{function:"set_item",item:"minecraft:diamond_hoe"},{function:"set_components",components:{map_id:1}}]
```

The example is a pretty simple multitool, where each "page" switches the multitool to a different item. An important thing to mention is that each item modifier changes the <code>map_id</code> for next item modifier to use.