This will show how to add in a callable support to the shop.

## Files To Edit:
* `Headers\descriptionEXT\supports.hpp`

https://github.com/Ansible2/Arma-3-Survival/blob/Release/Headers/descriptionEXT/supports.hpp
* `Headers\descriptionEXT\GUI\shopGUICommonDefines.hpp`(optional)

https://github.com/Ansible2/Arma-3-Survival/blob/Release/Headers/descriptionEXT/shopGUICommonDefines.hpp
* `Headers\descriptionEXT\supportDefines.hpp` (optional)

https://github.com/Ansible2/Arma-3-Survival/blob/Release/Headers/descriptionEXT/supportDefines.hpp
* `Functions\Supports\fn_callingForSupportMaster.sqf`

https://github.com/Ansible2/Arma-3-Survival/blob/Release/Functions/Supports/fn_callingForSupportMaster.sqf
* `Headers\descriptionEXT\functions.hpp` (optional)

https://github.com/Ansible2/Arma-3-Survival/blob/Release/Headers/descriptionEXT/functions.hpp

## Define Support Class & Text (optional)
Here we are going to come up with a classname and the text (that shows up in the shop) for the support item.

1. Open `Headers\descriptionEXT\supportDefines.hpp`
2. Find a spot to define your stuff in the file; you can just go to the bottom if you don't care about being neat.
3. Come up with a shorthand means of referring to your support. Here, I will just use `MY_SUPPORT`. (**SEE NOTE 1**) You will want two #defines for the text and the class such as below. 
```cpp
   // CAS Gun Run
   #define MY_SUPPORT_CLASS 
   #define MY_SUPPORT_TEXT 
```
4. Now add the actual text to these entries. Remember, the TEXT is what will show up in the shop. DO NOT put quotations around the class name as this is not a string. 
```cpp
   // CAS Gun Run
   #define MY_SUPPORT_CLASS mySupport_commMenu
   #define MY_SUPPORT_TEXT "My - Support"
```

## Create CfgCommunicationMenu Entry
1. Open `Headers\descriptionEXT\supports.hpp`
2. Create a class for your support. If you made a `#define` in the previous section, use that in place of a class name. Also have the class inherit from the `basicSupport_baseClass` like below.
```cpp
class MY_SUPPORT_CLASS : basicSupport_baseClass
{
   
};
```
3. Now we will add in the required properties to the class:
3a. Add `price` which is how much it will cost in the shop.
```cpp
class MY_SUPPORT_CLASS : basicSupport_baseClass
{
   price = 1;
};
```

3b. Add `category` which determines what section in the shop that the item will be under. This will be a string entry. (**SEE NOTE 2**)
```cpp
class MY_SUPPORT_CLASS : basicSupport_baseClass
{
   price = 1;
   category = OTHER_CATEGORY;
};
```

3c. Add the `text` property which will be what the item's name is in the shop. If you create a #defines for the TEXT in the step above, use it here.






## NOTES:
1. You are of course free to ignore my naming scheme and come up with something else. These defines are for convince sake.
2. Shop categories are taken straight from the config. What this means is that you can put any string into the `category` section and it will be added to the shop. To create a new `#define` category or to see the already defined ones, go to `Headers\descriptionEXT\GUI\shopGUICommonDefines.hpp`.