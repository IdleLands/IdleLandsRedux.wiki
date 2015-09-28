## Why?
As the stats calculation is an important part of the game and touches upon pretty much every class/personality/achievement/etc, it most certainly warrants its own page. On this page, I'll do my best to explain the calculation as well as the possibilities of the javascript.

## Overview
`Base character ==> (hooks for basic) ==> basic stats bonuses ==> (hooks for dependent) ==> dependent bonuses ==> overruling bonuses`

Above you see the 4 stages laid out. Aside from the first stage, a script can "subscribe" to any of the three stages, all of them are optional, though a script without any subscriptions is quite useless.

### Base player
While this is technically a stage, it doesn't really count since it is just the base stats that are inherent to the character/creature that the system will calculate the stats of. An example would be a level 1 human, with 10 hitpoints and 5 strength and so forth. This will serve as the input.

### Basic stats bonuses
In this stage, for any class/personality/achievement/etc that is subscribed to this stage, the system will loop through them and just give the base character as input to the script. First, all the static bonuses get summed, like a +10 bonus to strength. Then all percentage bonuses get summed, like +10% to dex. Once done, the final result of a stat will be `y = (base + sum(static_bonus)) * (1 + sum(percentage_bonus)/100)`. Since this stage has no dependencies on other scripts, the scripts are looped through in a random order.

For example, if a character has 10 hitpoints, an item which grants +10 hitpoints and a personality which grants +10 hitpoints AND +100% hitpoints (balanced weapon much?) the outcome of this stage will be `y = (10 + 20) * (1 + 100/100) = 60 hitpoints`.

This stage has no access to the base character's stats. For that, we go to section:

### dependent bonuses
This stage is where the first bit of fun starts. In here, we can say "I want to add half of the character's strength to his dexterity". The script has access to the final result outputs of the previous stage, such as our previously calculated 60 hitpoints example, changed by whatever script has executed in this stage previously. This means that the order matters and so, the system goes through scripts in the following order:

`Items ==> Personalities ==> Achievements ==> Classes ==> Buffs`.

However! Individual scripts of the same category can still be looped through randomly. Although it is guaranteed that this order is consistent, this order is not known beforehand. It is therefore encouraged to use the static bonuses for stat modifying where possible.

Example: Our Base character just had 60 hitpoints calculated from the previous stage. This character also has a personality that adds 10 hitpoints and -10% hitpoints and an achievement that converts 5% hitpoints into dexterity. This results in:
`hitpoints after item = (60 + 10) * (1 + -10/100) = 63 hitpoints`
`hitpoints after achievement: (63 + 0) * (1 + -5/100) = 60 hitpoints` (rounded)
`dexterity after achievement: (0 + (63-60)) * (1 + 0/100) = 3 dexterity` (rounded)`

But what if you want to have a class that compliments a personality and doubles that personalities power? Or disable a personality entirely? NEXT!

### Hooks
This is where stuff gets complicated but also Fun(tm). This stage has hooks into both the static bonus section as well as the dependent bonus section. These hooks apply before both those stages are activated, giving you some control over their actions. You can, for example, disable an items' static bonusses but double their dependent bonusses, by hooking into both stages.

### Overruling bonuses
This stage also implements the same system as the dependent bonus stage, for if you want to make god-tier items or achievements, that set a characters' dex to 0 and adds 200% of his lost dex into wisdom. Unlike the basic and dependent stages, this stage has no hooks and can thus not be altered.