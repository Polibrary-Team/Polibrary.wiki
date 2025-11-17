# Introduction
**pActions** allow advanced custom functionality within GLD. In a nutshell, pActions can be written in GLD, assigned to a trigger, and when that trigger event is reached, it will trigger the specified pAction, that will run the code. 

Coding pActions will be done in Polibrary's bare-bones scripting language: **PolibScript** (pScript for short). (Note: pScript will not have functionality that would allow malicious software, so it will be verification free!)

# PolibScript basics
## Ground-level pScript syntax
pScripts will be written in a string JArray:
```json
"myVeryCoolpAction":
[
  "set:myCoolVariable int 5",
  "log:@myCoolVariable"
]
```
Each entry will be read as 1 line, and the entries will be read in order. Let's analyze the first line.

```json
"set:myCoolVariable int 5"
```

The basic syntax is the command name, and then the parameters of the command, separated by a `:`. A command usually has multiple parameters, and parameters are separated with a ` ` (space).

```json
"commandname:parameter1 parameter2"
```

## Variables

Variables let you store values or hook commands into parameters of other commands.

All variables have to be created first. Creating variables can be done with the `set` command.
```json
"set:myVeryCoolVariableName int 6"
```

The `set` command has 3 parameters:
* name: The name of the variable. This is a unique identifier for the variable, which means 2 variables can not exist with the same name. (This only applies to within a pAction)
* type: The type of the variable. This tells Polibrary what type of variable you are initializig/setting. More on this later.
* value: The new value of the variable.

### Types and their syntax

Current list of value types and how to properly write them:
* string: Basic text. Simple: `ICannotHaveSpaces` Complex: `§But I can!§`
* int: Basic whole number (interger). `0`
* bool: Basic boolean, either true or false. `true`/`false`
* wcoords: Coordinates in the world. X comes first, then Y. `6;9`
* wcoords[]: Array of coordinates. This contains multiple coordinates, think of it as an 'area'. `6;9|6;7|4;20`
* unitType: A type of unit. Basically what you declare in unitData in GLD, will return an error if it doesn't find it. In PolibScript, we usually use the coordinates of units to specify actual units on the map. `myVeryCoolUnit`
* improvementType: A type of improvement. Same deal as with unitType. `myVeryCoolImprovement`

Once you created your variable, you can plug it into commands. However, using variables in commands require the `@` symbol in front of a variable name:
```json
"set:myCoolVariable int 5",
"log:@myCoolVariable"
```

## Conditional commands

Commands can be executed under conditions. Conditions are boolean values separated from the original command by `?`:
```json
"log?false:§I won't execute because the condition will always be false§"
```

Variables can be conditions too:
```json
"set:var bool false",
"isunit:@var 0;0 shaman",
"log?@var:§This will only execute if there is a shaman on the 0;0 tile.§"
```
Note: You have to have the `@` before the variable name in conditions aswell.

# Wiki under construction, please be patient! Thanks! -wasd_

