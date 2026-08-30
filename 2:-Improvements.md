# Improvement Abilities
Polibrary has some built-in Improvement Abilities.

## Constant

* `polib_block`: “Impassable obstacle.” (No units can move to this tile, not even yours)
* `polib_indestructible`: ”Can not be crushed.” (Nature Bunny can still crush it, only units with polib_crush can’t)
* `polib_isolated`: "Can not be built next to itself." (Including diagonals)
* `polib_native`: "Can only be built in your own terrain." (In your own climate/biome)
* `polib_foreign`: "Can not be built in your own terrain." (On tiles that are different from your home biome)
* `polib_nobuilder`: "There must be no units on this tile to do this."
* `polib_cleanse`: "Removes all effect from the unit stepping on this improvement."
* `polib_demolishable`: "Can be demolished even without the necessary tech requirements."
* `polib_healall`: "Heals all units that step on this tile."
* `polib_healfriendly`: "Heals units belonging to the owner of this improvement, once they step unto this tile." (Same as healall, but only heals your units)
* `polib_preventagent`: "Prevents agent units from being trained on neighbouring tiles." (Apparently agents originally couldn’t spawn near temples so if you want to recreate that here you go)

## One-Off

Triggers only upon building the improvement, pairs well with Manual-Discrete improvements (Doing this = Building the improvement)
* `polib_healonce`: "Heals unit on the tile upon doing this." 
* `polib_cleanseonce`: "Removes all effect from the unit on the tile upon doing this."
* `polib_killunit`: "Kills the unit on the tile upon doing this." (In exchange for the building being built)
* `polib_gainxp`: "The unit on the tile gains 3 xp upon doing this." (Usually enough to promote to a veteran, will be displayed as ’kills’ though)
* `polib_research`: ”Gain a random technology upon doing this”
* `polib_reveal`: "Reveals surrounding tiles in a 5x5 area when done."

## Situational Requirements for manual-discrete improvements

Manual-Discrete(-Freelance) improvements can act as abilities or actions that a unit can do, such as the mind bender’s heal all ability. With Polibrary 2.0 you can restrict these abilities to certain units (See GLD Tools) and specify when they can be triggered.
* `polib_fullhealthbuilder`: "The unit on this tile must have full health to do this." (For manual improvements this means the unit doing the action)
* `polib_woundedbuilder`: "The unit on this tile must not have full health to do this." (Useful if maybe a healing ability should be only present when the unit needs it)
* `polib_veteranbuilder`: "The unit on this tile must be a veteran to do this."
* `polib_needsfriendly`: "Must have at least one of your units nearby to do this." (surrounding tiles)
* `polib_needsenemy`: "Must have at least one foreign unit nearby to do this."

# GLD Tools

Polibrary has several miscellanious GLD tools that aren't Improvement Abilities, but are values that you can edit directly in the definition of your Improvement.

Example that we will be working with:
```json
"fertilityrite":{
	"idx": -1,
	"cost": 5,
	"improvementAbilities": [
		"manual", "freelance", "discrete"
	],
	"unitAbilityWhitelist": [ "magician", "holy" ],
	"unitAbilityBlacklist": [ "dash" ],
	"unitWhitelist": [ "priestess" ],
	"unitBlacklist": [ "swordsman" ],
	"builtOnSpecific": "ritebuilding",
	"defenceBoost": 20,
	"aiScore": 30,
	"maxLevel": 0,
        "infoOverride": "fertilityritekey"
},
```
 

## `unitAbilityWhitelist` and `unitWhitelist`
Allows you to specify which units can place your manual improvement. `unitAbilityWhitelist` is for UnitAbilities, and `unitWhitelist` is for units. You can specify multiple units/unitAbilities.

You can define abilities in ”unitAbility”: part of your `patch.json`:
```json
"unitAbility":{
	"magician":{
		"idx": -1
	}
},
```
## `unitAbilityBlacklist` and `unitBlacklist`
Allows you to specify which units can't place your manual improvement. `unitAbilityBlacklist` is for UnitAbilities, and `unitBlacklist` is for units. You can specify multiple units/unitAbilities.

This will always override the whitelist, so if you want to only allow eg. units with `Dash` to place your manual improvement, except the rider specifically, you can do this:

```json
"noridersallowed":{
	"idx": -1,
	"cost": 5,
	"improvementAbilities": [
		"manual", "freelance", "discrete"
	],

	"unitAbilityWhitelist": [ "dash" ], //every unit that has dash
	"unitBlacklist": [ "rider" ], //but we dont like riders!
},
```

## `builtOnSpecific`
Works similar to `unitAbilityWhitelist`, `builtOnSpecific` allows you to specify an improvement ability that this discrete improvement can be built on. The discrete improvement can only be built on improvements with the specified improvement ability.

You can define dummy improvement abilities in improvementAbility part of `patch.json`. 
```json
"improvementAbility":{
	"ritebuilding":{
		"idx": -1
	}
}
```

## `unblock`
You can specify this inside improvement fields that have the `polib_block` ability. Specify the unitAbility that if applied, the unit can move onto this improvement. If multiple improvements have the `polib_block` and you want your unit to be able to traverse all of them, apply Unblock to all of those improvements.

## `defenceBoost`
Specifies a defence bonus multiplier units get when standing on this improvement. Keep in mind that this value is later divided by 10 in the calculations, so make sure to multiply your desired value by 10. Only applies this bonus if the owner of the tile is the same as the owner of the unit, so you can't use enemy improvements to your advantage.

## `aiScore`
Requires a real number as input. Some improvements that have custom rewards that are not registered with the ai will be never built by the AI. `aiScore` adds a simple number to the score when the AI evaluates the building, the higher the score the more likely it is to be built each turn.

## `infoOverride` (deprecated)
Requires a localization key, which is then furhter translated in localization.json. This overrides the entire improvement info with a custom text in case the game-generated one looks off. PolyMod already has this feature by now (with the same name), will remove from polib next update.

## `canTrain`
Boolean field. Allows units to be trained on said improvement. The population will count towards the city the unit is in.
