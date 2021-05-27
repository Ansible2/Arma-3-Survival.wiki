# Relevant Files:
https://github.com/Ansible2/Arma-3-Survival/blob/Release/Headers/descriptionEXT/GUI/shopGUICommonDefines.hpp
* `Headers\descriptionEXT\GUI\shopGUICommonDefines.hpp`

# Properties:












## `attachmentX`
**Type(s):** `NUMBER`

**Description:**
> This property handles how far in to the side of the player the item should be when they purchase it from the shop. For example, a value of `1` will place the item 1m to the **right** of the player. `-1` will place it 1m to the **left**.

**Example(s):**
> `attachmentX = 0;`



## `attachmentY`
**Type(s):** `NUMBER`

**Description:**
> This property handles how far in front of the player the item should be when they purchase it from the shop.

**Example(s):**
> `attachmentY = 1;`



## `attachmentZ`
**Type(s):** `NUMBER`

**Description:**
> This property handles how far above or below the player the item should be when they purchase it from the shop.

**Example(s):**
> `attachmentZ = 3;`


## `category`
**Type(s):** `STRING`

**Description:**
> Categories can be any string so you can make your own very easily. You can find some already made category macros in the `shopGUICommonDefines.hpp` file listed above.

**Example(s):**
> `category = OTHER_CATEGORY;`
> `category = "My Category";`



## `detectCollision`
**Type(s):** `NUMER or BOOL`

**Description:**
> A true value (either `true` or `1`) will register this item as an object that should register with the AI collision script. AI will try not to walk directly through the object.

**Example(s):**
> `detectCollision = false;`
> `detectCollision = 1;`


## `displayName`
**Type(s):** `STRING`

**Description:**
>The `DisplayName` property is only required if you would like a custom name for the item. Otherwise, the item's `CfgVehicles` class displayname will be used. This name will also show up in the object's actions when purchased.

**Example(s):**
> `displayName = "My Custom Name";`



## `hasAI`
**Type(s):** `NUMER or BOOL`

**Description:**
> If the item is intended to have AI, it will be spawned with `BIS_fnc_spawnVehicle` as opposed to just `createVehicle`. This is mostly intended for auto-turrets.

**Example(s):**
> `hasAI = false;`
> `hasAI = 1;`



## `invincible`
**Type(s):**  `NUMER or BOOL`

**Description:**
> Simply makes the item invincible or not.

**Example(s):**
> `invincible = 0;`
> `invincible = true;`



## `keepInventory`
**Type(s):** `NUMER or BOOL`

**Description:**
> If false, inventory will be cleared from item if it has any.

**Example(s):**
> `keepInventory = 0;`



## `onPickedUp`
**Type(s):** `STRING`

**Description:**
> This is uncompiled code that fires locally each time the player picks up an item of that type (also fires during purchase). 

**Parameters:**
> OBJECT: `_object` - The picked up object

**Example(s):**
> `onPickedUp = "hint str _object";`



## `onPlaced`
**Type(s):** `STRING`

**Description:**
> This is uncompiled code that fires locally each time the player places down an item of that type. 

**Parameters:**
> OBJECT: `_object` - The picked up object
> BOOL: `_wasSnapped` - Was the object snapped to the surface

**Example(s):**
> `onPlaced = "hint str [_object,_wasSnapped]";`



## `onPurchasedPrefix`
**Type(s):** `STRING`

**Description:**
> This is uncompiled code that fires locally each time the player purchases an object of this type.  Specifically this prefix function fires before

**Parameters:**
> OBJECT: `_object` - The picked up object
> BOOL: `_wasSnapped` - Was the object snapped to the surface

**Example(s):**
> `onPurchasedPrefix = "hint str [_object,_wasSnapped]";`






## ``
**Type(s):** ``

**Description:**
> 

**Parameters:**
> OBJECT: `_object` - The picked up object

**Example(s):**
> `onPickedUp = "hint str _object";`





## NOTES:
1. `NUMER or BOOL` means the property can accept either `0` or `false` or `1` or `true`
2. Currently as of version `0.9.0` the build events are _always_ compiled each time they are called. So keep the code within the actual string short and if a larger function is needed, place it into either a `CfgFunctions` entry or global variable for example.
