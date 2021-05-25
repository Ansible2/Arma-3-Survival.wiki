This will apply to any version below 0.8; you can still reuse any factions made in this format for the newer version, just need to copy-paste a bit.

## Files To Edit:
* `Headers\Faction Headers\Unit Tables\Master Unit Table.hpp`
* `Headers\Faction Headers\Define Factions.hpp`



## Create A Table File:
In this hypothetical, the faction I am adding will be called `MyFaction`.

1. Create a header (.hpp or .h) file in `Headers\Faction Headers\Unit Tables` folder. This is where you will put the information for the faction.
I will refer to my file as `MyFaction Unit Table.hpp`.

2. In the `Master Unit Table.hpp` file, put a `#include` with the filename that you just created. Mine will be `#include "MyFaction Unit Table.hpp"`

Ideally, this file you just created is where you should place all the faction tables for the specific addon you want to support.




## Adding Infantry To Your Table:
1. Begin by thinking of a name for your table to be used with `#define` **SEE NOTE 1**. I'll title mine `MY_FACTION_UNITS`. Then create an array for it as seen below:
```cpp
#define MY_FACTION_UNITS \
[\
]
```
2. Now add your infantry classnames to the list (don't forget `""` marks, **SEE NOTE 2**):
```cpp
#define MY_FACTION_UNITS \
[\
    "B_Soldier_A_F",\
    "B_soldier_AAR_F"\
]
```
## Adding Vehicles To Your Table (OPTIONAL):
It is important to note that these vehicles are optional. Any support that uses vehicles will default to vanilla vehicles most of the time if a problem is encountered such as a vehicle being undefined. If you do want a vehicle to be undefined and revert to vanilla, use `""` in its place in the vehicle array. If you want no vehicles at all, just don't even add a vehicle array to the faction table.
1. Start by adding an array within the table:
```cpp
#define MY_FACTION_UNITS \
[\
    "B_Soldier_A_F",\
    "B_soldier_AAR_F",\
    [\
    ]\
]
```
2. Read note 3 to understand the array context
3. I'm going to add a complete list to my vehicle array
```cpp
#define MY_FACTION_UNITS \
[\
    "B_Soldier_A_F",\
    "B_soldier_AAR_F",\
    [\
        "B_LSV_01_armed_F",\  // Light Car
        "B_MRAP_01_hmg_F",\   // Heavy Car
        "B_APC_Wheeled_01_cannon_F",\  // Light Armor
        "B_MBT_01_cannon_F",\   // Heavy Armor
        "B_Heli_Transport_01_F",\   // Transport Helicopter
        "B_T_VTOL_01_vehicle_F",\   // Cargo Aircraft
        "B_Plane_CAS_01_F",\   // CAS Plane
        "B_Heli_Attack_01_dynamicLoadout_F",\   // Attack Helicopter
        "B_T_VTOL_01_armed_F"\   // Heavy Gunship
    ]\
]
```

Alternate Syntax (**SEE NOTE 4**) for having multiple vehicle classes for a vehicle type section
```cpp
#define MY_FACTION_UNITS \
[\
    "B_Soldier_A_F",\
    "B_soldier_AAR_F",\
    [\
        ["B_LSV_01_armed_F","B_MRAP_01_hmg_F"],\ // Either one can spawn for a Light car
        ["B_MRAP_01_hmg_F","B_LSV_01_armed_F"],\ // Either one can spawn for a Heavy car
        "B_APC_Wheeled_01_cannon_F",\
        "B_MBT_01_cannon_F",\
        "B_Heli_Transport_01_F",\
        "B_T_VTOL_01_vehicle_F",\
        "B_Plane_CAS_01_F",\
        "B_Heli_Attack_01_dynamicLoadout_F",\
        "B_T_VTOL_01_armed_F"\
    ]\
]
```


## Implementing Your Faction:
Now begins the tedious part. All of the obtuse nature of this is because of limitations with Arma 3's Mission Parameter framework. Something that I will likely circumvent in the future, but for now...
1. Navigate to the `Headers\Faction Headers\Define Factions.hpp`. You'll find 3 #defines inside: `FACTION_COUNT`, `FACTION_STRINGS`, and `FACTION_VARS`. These defines need to remain synced to each other (particularly `FACTION_STRINGS` and `FACTION_VARS`) for proper operation (**SEE NOTE 5**). 
2. Start by adding a new number to the bottom of `FACTION_COUNT`:

**BEFORE:**
```cpp
...
62,\
63
```
**AFTER:**
```cpp
...
62,\
63,\
64
```
3. Now add a string name to the `FACTION_STRINGS` list. This is what will show up in the mission parameter selection list.

**BEFORE:**
```cpp
...
"Zombies & Demons - Spider Zombies", \
"Zombies & Demons - Walkers"
```

**AFTER:**
```cpp
...
"Zombies & Demons - Spider Zombies", \
"Zombies & Demons - Walkers",\
"My Faction Name"\
```
4. And lastly, add that #define you made earlier for your faction to the `FACTION_VARS` #define array.

**BEFORE:**
```cpp
#define FACTION_VARS \
[ \
    ...
    ...
    ZND_SPIDERS,\
    ZND_WALKERS
]
```

**AFTER:**
```cpp
#define FACTION_VARS \
[ \
    ...
    ...
    ZND_SPIDERS,\
    ZND_WALKERS,\
    MY_FACTION_UNITS \
]
```
5. Profit

## Notes:
1. Tables are separated between infantry classnames and a vehicle array filled with the vehicle classnames. The vehicle array can be anywhere in the table but I put it at the bottom for neatness sake. I also used multi-line #defines (read about it [here](https://community.bistudio.com/wiki/PreProcessor_Commands#Multi-line)) for this reason also. Basically, where you want the `#define` to end, don't add a `\`. Every other line you want to be a part of the `#define` needs one. If you understand none of that then just reference the vanilla tables I made in terms of where `\` are [placed](https://github.com/Ansible2/Arma-3-Survival/blob/4643539131b756c49ce00ca540fd0f6d4fe08fa1/Headers/Faction%20Headers/Unit%20Tables/vanillaUnitTables.hpp#L26)
2. The simplest way to get classnames is to load in the editor, find the units you want, drop them down, select those you want, and `right-click` -> `Log` -> `Log Classes To Clipboard`. [3den Enhanced](https://steamcommunity.com/sharedfiles/filedetails/?id=623475643) has a wonderful option to do this (in the same Log menu) and includes the `""` already.
3. The vehicle array within a table is divided into **9** possible sections. These are (in order): **Light Cars**, **Heavy Cars** (MRAPs), **Light Armor** (APCs & IFVs), **Heavy Armor** (Tanks), **Transport Helicopter** (Something to carry troops, preferably with door gunners to be used with supports, but not required), **Cargo/Transport Aircraft** (To be used for paratroopers and dropping off supplies, can be fixed wing or rotary, should have seats for troops), **CAS Plane** (should have rocket pods), **Attack Helicopter** (Only add helicopters with turrets that can rotate to a significant degree so that the helicopter gunner support can work as intended), **Heavy Gunship** (AC-130 type aircraft).
4. Lets say you want to use multiple classes for a vehicle type, such as wanting two different cars to be able to spawn for Light Cars, just change the vehicle array's entry for that section into an array and place all the classes into the sub-array.
5. When I say that the lists need to be synched, I mean that the count of `FACTION_COUNT` (which starts from 0) should match the number of entries in `FACTION_STRINGS` and `FACTION_VARS`. `FACTION_VARS` and `FACTION_STRINGS` should directly correlate. So for a given spot in the faction strings list, the faction var to use for that string needs to be at the same index in the faction vars array.