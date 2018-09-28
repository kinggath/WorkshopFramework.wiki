# Editing Workshop Formulas

By rewriting many of the core Workshop Scripts, I was able to expose almost everything that makes up the Workshop formulas to control settlement operations.

You have three ways to alter any value, in order of simplicity:

**Global** - Default value that anyone can make an esp to edit that value and release as a mod with WorkshopFramework as a parent. Your change will then take effect across all settlements.    (Easy mode!)

**Workshop Resource** - You can [create a workshop object](https://github.com/kinggath/WorkshopFramework/wiki/New-Resources) that provides an addition or subtraction to the value. That way players can build your object to gain new bonuses (or penalties). If you've never built a workshop object, a basic explanation is included  in the [New Resources section](https://github.com/kinggath/WorkshopFramework/wiki/New-Resources).

**Settlement Level Option** - Most of the options can be overwritten at the settlement level which requires a very simple script. You essentially set the variable to whatever you want on the workshopRef, and then make a second call to turn off the equivalent bUseGlobal property. 

For example, let's say you want to change the max amount of water a settlement can store, you'd get your workshop reference and do:

int iMyNewMaxWaterBase = 10
workshopRef.maxStoredWaterBase = iMyNewMaxWaterBase
workshopRef.bUseGlobalmaxStoredWaterBase = false

For each value, the global flag has the exact same name but prefixed with "maxStoredWaterBase".

## List of Globals
The following settings are global only and cannot be controlled at the settlement level.

* WSFW_Setting_TradeCaravanMinimumPopulation - The number of settlers a settlement must have before caravans will start visiting them.
* WSFW_Setting_recruitmentMinPopulationForSynth - The number of settlers a settlement must have before Synths might start invading the population.
* WSFW_Setting_startingHappiness - The default happiness settlements start at.
* WSFW_Setting_startingHappinessMin - The minimum happiness a settlement can start at after settlers move in.
* WSFW_Setting_startingHappinessTarget - The happiness goal the settlement will be climbing to after settlers move in. This one is a little confusing.. You know the little up/down arrow next to happiness? This controls it. For example, if the starting happiness is 50 and the starting happiness target is 80, happiness will start at 50 with an up arrow trying to climb to 80. Of course each day the happiness target is recalculated, so there's little benefit to making this much happiness than startingHappiness.
* WSFW_Setting_resolveAttackMaxAttackRoll - When a settlement attack occurs while the player is away, and they don't go back to help defend, a die roll will be made in the background for the attackers and the settlement to decide whether the settlement defended itself. Whoever has the highest roll wins. This allows you to control the max possible roll the attackers can make. 
* WSFW_Setting_resolveAttackAllowedDamageMin - When a settlement loses an attack that the player doesn't come back to, some number of items will be damaged and some amount of resources will be stolen from the workbench. This is a number between 0 and 100 that decides the minimum percentage of damage/theft to cause.
* WSFW_Setting_

## List of Workshop Level Values