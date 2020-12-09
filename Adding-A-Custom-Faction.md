## Files To Edit:
* `Headers\Faction Headers\Unit Tables\Master Unit Table.hpp`
* `Headers\Faction Headers\Define Factions.hpp`



## Create A Table File:
In this hypothetical, the faction I am adding will be called `MyFaction`.

1. Create a header (.hpp or .h) file in `Headers\Faction Headers\Unit Tables` folder. This is where you will put the information for the faction.
I will refer to my file as `MyFaction Unit Table.hpp`.

2. In the `Master Unit Table.hpp` file, put a `#include` with the filename that you just created. Mine will be `#include "MyFaction Unit Table.hpp"`




## Adding Infantry To Your Table:
1. Begin by thinking of a name for your table to be used with `#define` **SEE NOTE 1**. I'll title mine `MY_FACTION_UNITS`:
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
2. 


## Notes:
1. Tables are separated between infantry classnames and a vehicle array filled with the vehicle classnames. The vehicle array can be anywhere in the table but I put it at the bottom for neatness sake. I also used multi-line #defines (read about it [here](https://community.bistudio.com/wiki/PreProcessor_Commands#Multi-line)) for this reason also. Basically, where you want the `#define` to end, don't add a `\`. Every other line you want to be a part of the `#define` needs one. If you understand none of that then just reference the vanilla tables I made in terms of where `\` are [placed](https://github.com/Ansible2/Arma-3-Survival/blob/4643539131b756c49ce00ca540fd0f6d4fe08fa1/Headers/Faction%20Headers/Unit%20Tables/vanillaUnitTables.hpp#L26)
2. The simplest way to get classnames is to load in the editor, find the units you want, drop them down, select those you want, and `right-click` -> `Log` -> `Log Classes To Clipboard`. [3den Enhanced](https://steamcommunity.com/sharedfiles/filedetails/?id=623475643) has a wonderful option to do this (in the same Log menu) and includes the `""` already.
3. The vehicle array within a table is divided into **9** possible sections. These are (in order): **Light Cars**, **Heavy Cars** (MRAPs), **Light Armor** (APCs & IFVs), **Heavy Armor** (Tanks), **Transport Helicopter** (Something to carry troops, preferably with door gunners to be used with supports, but not required), **Cargo/Transport Aircraft** (To be used for paratroopers and dropping off supplies, can be fixed wing or rotary, should have seats for troops), **CAS Plane** (should have rocket pods), **Attack Helicopter** (Only add helicopters with turrets that can rotate to a significant degree so that the helicopter gunner support can work as intended), **Heavy Gunship** (AC-130 type aircraft).