# Improvement Abilities
Polibrary has some built in Improvement Abilities.

## Constant

* polib_block: “Impassable obstacle.” (No units can move to this tile, not even yours)
* polib_indestructible: ”Can not be crushed.” (Nature Bunny can still crush it, only units with polib_crush can’t)
* polib_isolated: "Can not be built next to itself." (Including diagonals)
* polib_native: "Can only be built in your own terrain." (In your own climate/biome)
* polib_foreign: "Can not be built in your own terrain." (On tiles that are different from your home biome)
* polib_cleanse: "Removes all effect from the unit stepping on this improvement."
* polib_demolishable: "Can be demolished even without the necessary tech requirements."
* polib_healall: "Heals all units that step on this tile."
* polib_healfriendly: "Heals units belonging to the owner of this improvement, once they step unto this tile." (Same as healall, but only heals your units)
* polib_preventagent: "Prevents agent units from being trained on neighbouring tiles." (Apparently agents originally couldn’t spawn near temples so if you want to recreate that here you go)

## One-Off

(Triggers only upon building the improvement, pairs well with Manual-Discrete improvements) (Doing this = Building the improvement)
* polib_healonce: "Heals unit on the tile upon doing this." 
* polib_cleanseonce: "Removes all effect from the unit on the tile upon doing this."
* polib_killunit: "Kills the unit on the tile upon doing this." (In exchange for the building being built)
* polib_gainxp: "The unit on the tile gains 3 xp upon doing this." (Usually enough to promote to a veteran, will be displayed as ’kills’ though)
* polib_research: ”Gain a random technology upon doing this”

## Situational Requirements for manual-discrete improvements

Manual-Discrete(-Freelance) improvements can act as abilities or actions that a unit can do, such as the mind bender’s heal all ability. With Polibrary 2.0 you can restrict these abilities to certain units (See GLD Tools) and specify when they can be triggered.
* polib_fullhealthbuilder: "The unit on this tile must have full health to do this." (For manual improvements this means the unit doing the action)
* polib_woundedbuilder: "The unit on this tile must not have full health to do this." (Useful if maybe a healing ability should be only present when the unit needs it)



