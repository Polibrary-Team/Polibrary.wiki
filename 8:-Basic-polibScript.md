# Hi!
As you can see, this wiki page is under construction. Sorry!

-Signed, wasd_

# polibScript Ultra-Basics for dummies
`polibScript` is a scripting language, and it is written in the `patch.json` file, currently only in `pAction` definitions. `polibScript` is  written in a string array, like so:
```json
"spawnegg_action": [
            "log : spawnegg",
            "set : origin, wcoords, 0;0",
            "getOrigin : @origin",
            "trainUnit : egg, @origin, false"
        ]
```
Each string entry is kinda like "a line of code". `polibScript` reads the first line first, then the second, then the third, so on.

Each line consist of 2 parts: the command, and the parameters

The command is what defines the code that you run. It basically tells Polibrary **what** to do. 

The parameters are the values that that code will use in its execution. Parameters basically tell Polibrary **how** to do what the command says.
# Basic Syntax
Lets get a simple example: of a line
```json
"set : origin, wcoords, 0;0"
```

`polibScript` is **space-insensitive**, but **case-sensitive**. That means it doesn't care about spaces, but it does care about upper/lower case differences. Visually:
```json
"s et : o ri gin, wco ords, 0; 0", //works fine!
"SET : origin, wcoords, 0;0" //hell no!
```

In `polibScript`, the command and the parameters are separated by a colon `:`. There is always only one command. However, as you can see in this example, there can (and will) be multiple parameters. Parameters are separated from each other by commas `,`.

So in our simple example, `set` is the command, and `origin`, `wcoords` and `0;0` are our parameters.

# Types
Parameters are values that you assign to a command. Each parameter has a `type`. Types define what kind of value the parameter/variable is.

List of all the current types:
- `int`: An interger. Its basically a number. eg: `10`
- `string`: Simple text.
  - Simple: `thisTextWontPreserveSpaces` This way you just write your text out. Spaces will be deleted, and signs could interfere with logic. Good for simple variable names.
  - Pretty: `§These can have anything!§` Pretty text means you can write anything and it'll show up properly! Good for in-game stuff or log messages.
- `bool`: True or false. `true/false`
- `wcoords`: Set of coordinates on the map. `0;0`
  - This is type is incredibly important. We use coordinates to refer to units, improvements and tiles on the map.
- `area`: A list of coordinates. An `area` refers to multiple tiles on the map. `0;0 | 0;0`
- `unitType`: A unit's type, used to specify which unit to train, check for, etc. Not to be confused with a unit on the map, for that, use wcoords!
- `improvementType`: An improvement's type, used to specify what to build, check for, etc.
- `techType`: A technology.
- `tribeType`: A tribe's type. Not to be confused with a player!
- `cityRewardType`: A city reward.
- `unitEffectType`: A unit effect.
- `tileEffectType`: A tile effect. Eg: flooded, algae.

Each command has different required parameters. One command may only need a `string`, but another one may require an `int`, a `wcoords`, and an `int @variable`

# Variables
We differentiate between 3 different types of variables. Local (Regular) variables, disposable variables and global variables.

Variables store data. They can also transfer an output from a `function`/`flag` to a command.

## Local variables
These variables are stored per `pAction`. If the `pAction` ends, the variable is destroyed.

We create local variables with the `set : variableName, type, value` command. This will create the variable and give it a value if it does not exist, and if it already exists, it just sets the value.

We can plug these variables into commands using the `@` symbol.

An example showcasing local variables:
```json
"spawnegg_action": [
            "set : origin, wcoords, 0;0",
            "getOrigin : @origin",
            "trainUnit : egg, @origin, false"
        ]
```
## Disposable variables
These work the same as local variables, with a few notable exceptions.

Creation is done through the `setd : name, type, value` command.

Referring is done with `#`.

But the main difference is, that you can dispose of all disposable variables currently in the pAction using the `autodispose : ` command. You can also call `ad : `, which is the same thing but its shorter! If you dispose of a variable, you can re-use the same name later on!
```json
"spawnegg_action": [
            "setd : origin, wcoords, 0;0",
            "getOrigin : #origin",
            "trainUnit : egg, #origin, false",
            "ad : ",
        ]
```

These variables are more niche but certainly have their use-cases!

(Advanced) Note: `backPer`'s are disposable, so use autodispose with care. If you dispose of `backPer`'s loopIndex variable, it may lead to unexpected behavior, but it may also be just what you need.
## Global variables
These variables are stored per game. That means, it can be read and set by any pAction and are saved between sessions.

We create global variables with the `setg : variableName, type, value` command. Same as the other `set` commands.

Referring is done with `&`.

An example showcasing global variables:
```json
"action1": [
            "setg : target, wcoords, 0;0"
        ]
"action2": [
            "trainUnit : nuclearstrike, &target, false"
        ]
```
This variable is more advanced, and has _really_ few use cases. But I have use polib saving system _somehow_.
## Bonus: Auto-exposed variables
Auto-exposed variables are local variables that are exposed automatically by the `pAction`'s trigger. Different triggers have different auto exposed variables, but there is 1 common auto-exposed variable: `origin_auto`

The example we used in the beginning can be simplified with this:
```json
"spawnegg_shitty": [
            "log : spawnegg",
            "set : origin, wcoords, 0;0",
            "getOrigin : @origin",
            "trainUnit : egg, @origin, false"
        ],
"spawnegg_simplified": [
            "log : spawnegg",
            "trainUnit : egg, @origin_auto, false" //we don't have to get origin manually!
        ]
```
# Operators
Operators allow manipulation of variables and values. Basic syntax of this is: `A+B` or `A==B`, A and B are values/variables, and the symbol(s) dictate the relation between A and B.

Example showcasing operators:
```json
"set: var, int, 1",
"log: @var + 1"
```
When triggered, this will output "2" in logs.

List of operators:
- `+`: Adds 2 ints together. Result is int.
- `-`: Subtracts 1 int from another. Result is int.
- `*`: Multiplies 2 ints. Result is int.
- `/`: Divides 1 int by another. Result is int.
- `==`: Compares 2 ints and returns `true` if they are equal. Result is bool.
- `>`: Compares 2 ints and returns `true` if A is greater than B. Result is bool.
- `<`: Compares 2 ints and returns `true` if A is lesser than B. Result is bool.
- `>=`: Compares 2 ints and returns `true` if A is greater than or equal to B. Result is bool.
- `<=`: Compares 2 ints and returns `true` if A is lesser than or equal to B. Result is bool.
- `=w=`: Compares 2 world coordinates and returns `true` if they are equal. Result is bool.
- `~`: This lets you select a coordinate from an `area`. A is the `area`, and B is an `int`. Result is `wcoords`
# Conditions


