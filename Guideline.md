⚠ **This Guideline should be applied to Version 3.0 and following**  

## Naming Rules
All EditorID's should get the prefix `MF_`.

That way they are easy to filter inside the creation kit:  
![How to filter in CK](https://lambda.sx/AEC.png)

In special cases it's good to add a second prefix, that gives some info about the special usage:  
attachment point keyword ➜ `MF_ap_`

## OMOD Priorities
OMODs need proper priorities, so the effect of an OMOD with higher priority will overwrite one with lower priority.

The following list shows how Priorities should be set:
```
  0 - mods not listed below
──────────────────────────────
 15 - Magazines
 30 - Ammo Conversions
 45 - Ammo Types
 60 - Suppressors
 75 - Underbarrel Weapons
 90 - Underbarrel Ammotypes
──────────────────────────────
100 - Legendariy Modifications 
      (we have to stay below)
```

## Formlists
Scripted parts will be configured by setting up Formlists and/or Keywords

### Toggle System
_soon_

### LL Injections
_soon_