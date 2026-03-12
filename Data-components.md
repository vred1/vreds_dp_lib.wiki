**Data Components**!
These define information about the item. Which will be quite important for Behaviour Components!
Pretty similar to defining item id while creating with modding.

As general rule, every vred's DP lib component goes in the "..." part
<code>custom_data={vred_lib:{...}}</code>

## Component: <code>id</code>

  **string**

This one doesn't really do anything important, just defines the <code>id</code> of an item.
  **Example:**

<code>give @s stick[custom_data={vred_lib:{id:"example:cool_stick"}}]</code>
</details>

## Component: <code>weapon_id</code>

  **string**

This one very important, as it's required for upcoming components. <code>id</code> contains 2 parts, one of these is the <code>weapon_id</code>, which is the part after the ":".
It requires a folder named from <code>weapon_id</code> in the current datapack. As for the namespace, it will be taken from the next component, <code>namespace</code>.

**Example:**
<code>give @s stick[custom_data={vred_lib:{id:"example:cooler_stick",weapon_id:cooler_stick}}]</code>
This item won't do anything yet.


## Component: <code>namespace</code>

  **string**

This one is also very important, as it's required for upcoming components too. <code>id</code> contains 2 parts, one of these is the <code>namespace</code>, which is the part before the ":".
It requires a folder named from <code>namespace</code> in the current datapack. 

  **Example:**
<code>give @s stick[custom_data={vred_lib:{id:"example:very_cool_stick",weapon_id:very_cool_stick,namespace:example}}]</code>
This item won't do anything yet.