# Relevant Files:
https://github.com/Ansible2/Arma-3-Survival/blob/Release/Headers/descriptionEXT/GUI/shopGUICommonDefines.hpp
* `Headers\descriptionEXT\GUI\shopGUICommonDefines.hpp`

# Properties:
`NUMER or BOOL` means the property can accept either `0` or `false` or `1` or `true`



## ``
**Type(s):** ``

**Description:**






## `attachmentX`
**Type(s):** `NUMBER`

**Description:**
This property handles how far in to the side of the player the item should be when they purchase it from the shop. For example, a value of `1` will place the item 1m to the **right** of the player. `-1` will place it 1m to the **left**.


## `attachmentY`
**Type(s):** `NUMBER`

**Description:**
This property handles how far in front of the player the item should be when they purchase it from the shop.


## `attachmentZ`
**Type(s):** `NUMBER`

**Description:**
This property handles how far above or below the player the item should be when they purchase it from the shop.


## `category`
**Type(s):** `STRING`

**Description:**
Categories can be any string so you can make your own very easily. You can find some already made category macros in the `shopGUICommonDefines.hpp` file listed above.


## `detectCollision`
**Type(s):** `NUMER or BOOL`

**Description:**
A true value (either `true` or `1`) will register this item as an object that should register with the AI collision script. AI will try not to walk directly through the object.


## `displayName`
**Type(s):** `STRING`

**Description:**
The `DisplayName` property is only required if you would like a custom name for the item. Otherwise, the item's `CfgVehicles` class displayname will be used. This name will also show up in the object's actions when purchased.


## `hasAI`
**Type(s):** `NUMER or BOOL`

**Description:**
If the item is intended to have AI, it will be spawned with `BIS_fnc_spawnVehicle` as opposed to just `createVehicle`. This is mostly intended for auto-turrets.



## `invincible`
**Type(s):** `NUMER or BOOL`

**Description:**
Simply makes the item invincible or not.


## `keepInventory`
**Type(s):** `NUMER or BOOL`

**Description:**
If false, inventory will be cleared from item if it has any.


## `onPickedUp`
**Type(s):** `STRING`

**Description:**
This is a build event. It fires locally each time the player picks up an item of that type (also fires during purchase).
