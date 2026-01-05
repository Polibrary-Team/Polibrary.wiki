# Introduction
`pActions` allow advanced custom functionality within GLD. In a nutshell, `pActions` can be written in GLD, assigned to a trigger, and when that trigger event is reached, it will trigger the specified `pAction`, that will run the code. `pActions` are always executed at certain coordinates on the map, this is referred to as the `origin`.

Coding `pActions` will be done in Polibrary's bare-bones scripting language: `polibscript` ([[8: polibScript]]). 

(Note: `polibScript` will not have functionality that would allow malicious software, so it will be verification free!)

Define pActions in the patch.json file like so:

```json
{
  "pActions": {
          "spawnegg_action": [
              "log : spawnegg",
              "set : origin, wcoords, 0;0",
              "getOrigin : @origin",
              "trainUnit : egg_unit, @origin, false"
          ]
      }
}
```

Then, add it to a trigger (also in patch.json):
```json
{
    "unitAbility": {
        "spawnegg_ability": {
            "idx": -1,
            "triggers": {
                "onKilled": "spawnegg_action"
            }
        }
    },
}
```

# List of possible triggers for pActions:
## Improvements
- `onBuild`: Triggers when the improvement is built.
- `onStep`: Triggers when a unit steps on the improvement. This also takes going through them (through the animation) into account.
- `onLand`: Triggers when a unit lands on the improvement. This does not take going through them into account.
- `onExpand`: Triggers when the improvement gets expanded to from a nearby city through border growth or similar things.
## Units/UnitAbilities
These work both for units, and unit abilities.
- `onMove`: Triggers when the unit moves. This counts all movement, including pushes.
- `onMove_AtOrigin`: Triggers when the unit moves. This executes the `pAction` at the original position of the unit.
- `onMove_Path`: Triggers when the unit moves, but for each tile it passes. Similar to the living island and its algae placement logic.
- `onMove_Trail`: NOT YET RELEASED, DOES NOTHING!!! Basically same as `onMove_Path` but it ignores the current position of the unit.
- `onAttack_AtDefender`: Triggers when the unit attacks. Action's origin will be at the attacked unit.
- `onAttack_AtAttacker`: Triggers when the unit attacks. Action's origin will be at the attacker unit.
- `onAttacked_AtDefender`: Triggers when the unit gets attacked. Action's origin will be at the attacked unit.
- `onAttacked_AtAttacker`: Triggers when the unit gets attacked. Action's origin will be at the attacker unit.
- `onKilled`: Triggers when the unit gets killed.
- `onMoveCommand`: Triggers when the unit is commanded to move by the player. This does not count "accidental" movements (eg. push).
- `onCapture`: Triggers when the unit captures a city. This 
- `onCapture_Override`: Same as `onCapture`, except the capture will be cancelled.
## CityRewards
- `onRewardChosen`: Triggers when a city reward is chosen/recieved (eg. through pActions).
