⚠ **This Guideline should be applied to Version 3.0 and following** ⚠

## Naming Rules
All EditorID's should get the prefix `MF_`.

That way they are easy to filter inside the creation kit:  
![How to filter in CK](https://lambda.sx/AEC.png)

In special cases it's good to add a second prefix, that gives some info about the special usage:  
attach point keyword ➜ `MF_ap_`

## OMOD Priorities
OMODs need proper priorities, so the effect of an OMOD with higher priority will overwrite one with lower priority.

Weapon (loud) ➜ Suppressor (quiet) ➜ Masterkey UBW (loud)

To set those priorities open up the OMOD entry in CK  
![OMOD Priority](https://lambda.sx/6Ug.png)

The following list shows how Priorities should be set:
```
  0 mods not listed below
────────────────────────────
 15 Magazines
 30 Ammo Conversions
 45 Ammo Types
 60 Suppressors
 75 Underbarrel Weapons
 90 Underbarrel Ammotypes
────────────────────────────
100 Legendary Modifications 
    (we have to stay below)
```

## Scripts, Quests and Formlists
Scripted parts will be configured by setting up Formlists, Keywords and Quest properties

### Toggle System
The Controller Quest has properties which contain lists of so called ModSets.  
![Modset Editing](https://lambda.sx/gRC.png)

These ModSets again contain three properties.  
![Modset Editing](https://lambda.sx/bGa.png)

1. 🔤 **UI_Descriptor:** String, which describes the UI Setup ([[More Info|CK-HowTo#UI-Descriptor]])
2. 🔑 **KW_Selector:** Keyword to recognize this modset
3. 📜 **FL_ModOptions:** The specific Toggle FormList

Every Specific Toggle Formlist contains then Keywords and OMODs to control the specific Toggle. They are used on the second step of the weapon scan, to find out in which state those Togglables are.
```
📜 MF_Toggle_Specific_Scope
────────────────────────────
🔑 MF_Magnifier_On
🔩 MF_Specific_Scope_Mag_On
🔑 MF_Magnifier_Off
🔩 MF_Specific_Scope_Mag_Off
```
This way ANY Toggle can be set up by using only Formlists.


### LL Injections
_soon_