# Editing Workshop Formulas

By rewriting many of the core Workshop Scripts, I was able to expose almost everything that makes up the Workshop formulas to control settlement operations.

You have three ways to alter any value, in order of simplicity:

**Global** - Default value that anyone can make an esp to edit that value and release as a mod with WorkshopFramework as a parent. Your change will then take effect across all settlements. See [New Global Setting](https://github.com/kinggath/WorkshopFramework/wiki/New-Global-Settings) page.  (Easy mode!)

**Workshop Resource** - You can [create a workshop object](https://github.com/kinggath/WorkshopFramework/wiki/New-Resources) that provides an addition or subtraction to the value. That way players can build your object to gain new bonuses (or penalties). If you've never built a workshop object, a basic explanation is included  in the [New Resources section](https://github.com/kinggath/WorkshopFramework/wiki/New-Resources).

**Settlement Level Option** - Most of the options can be overwritten at the settlement level which requires a very simple script. You essentially set the variable to whatever you want on the workshopRef, and then make a second call to turn off the equivalent bUseGlobal property. 

For example, let's say you want to change the max amount of water a settlement can store, you'd get your workshop reference and do:

int iMyNewMaxWaterBase = 10
workshopRef.maxStoredWaterBase = iMyNewMaxWaterBase
workshopRef.bUseGlobalmaxStoredWaterBase = false

For each value, the global flag has the exact same name but prefixed with "maxStoredWaterBase".



## List of Workshop Level Values

Each of the below is available as a Global with the prefix "WSFW_Workshop_", they are also available as resources for use on new workshop objects with the prefix "WSFW_WorkshopAV_", and finally they are available as workshop reference variables - see above explanation under Settlement Level Options for using those variables.

_Any marked in italics are not available as resource values._

TODO: Document how each of these works in the grand scheme of things.

* **minProductivity**
* **productivityHappinessMult**
* **maxHappinessNoFood**
* **maxHappinessNoWater**
* **maxHappinessNoShelter**
* **happinessBonusFood**
* **happinessBonusWater**
* **happinessBonusBed**
* **happinessBonusShelter**
* **happinessBonusSafety**
* **minHappinessChangePerUpdate**
* **happinessChangeMult**
* _minHappinessThreshold_
* _minHappinessWarningThreshold_
* _minHappinessClearWarningThreshold_
* **happinessBonusChangePerUpdate**
* **maxStoredFoodBase**
* **maxStoredFoodPerPopulation**
* **maxStoredWaterBase**
* **maxStoredWaterPerPopulation**
* **maxStoredScavengeBase**
* **maxStoredScavengePerPopulation**
* **brahminProductionBoost**
* **maxProductionPerBrahmin**
* **maxBrahminFertilizerProduction**
* **maxStoredFertilizerBase**
* **minVendorIncomePopulation**
* **maxVendorIncome**
* **vendorIncomePopulationMult**
* **vendorIncomeBaseMult**
* **iMaxSurplusNPCs**
* **attractNPCDailyChance**
* **iMaxBonusAttractChancePopulation**
* **iBaseMaxNPCs**
* **attractNPCHappinessMult**
* **attackChanceBase**
* **attackChanceResourceMult**
* **attackChanceSafetyMult**
* **attackChancePopulationMult**
* **minDaysSinceLastAttack**
* **damageDailyRepairBase**
* **damageDailyPopulationMult**

Brand New Controls: While the above settings could have been edited by someone altering the numbers in the vanilla scripts, the following controls were specifically added to the workshop scripts for this framework to expand what can be done.

* **iBaseMaxBrahmin**
* **iBaseMaxSynths**
* **bAllowLinkedConsumption**
* **RobotHappinessLevel**
* **recruitmentBrahminChance**
* **recruitmentSynthChance**
* **recruitmentGuardChance**
* **maxAttackStrength**
* **maxDefenseStrength**
* **actorDeathHappinessModifier**