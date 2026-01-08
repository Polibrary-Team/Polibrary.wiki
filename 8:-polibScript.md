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
            "trainUnit : egg_unit, @origin, false"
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

# Parameters, Values, Types
Parameters are values that you assign to a command. Each parameter has a `type`. Types define what kind of value the parameter/variable is.

List of all the current types:
- `int`: An interger. Its basically a number. eg: `10`
- `string`: Simple text.
  - Simple: `thisTextWontPreserveSpaces` This way you just write your text out. Spaces will be deleted, and signs could interfere with logic. Good for simple variable names.
  - Pretty: `§These can have anything!§` Pretty text means you can write anything and it'll show up properly! Good for in-game stuff or log messages.
- `bool`: True or false. `true/false`
- `wcoords`: Set of coordinates on the map. `0;0`
  - This is type is incredibly important. We use coordinates to refer to units, improvements and tiles on the map.
- `area`: An array of coordinates. An `area` refers to multiple tiles on the map. `0;0 | 0;0`
- ``: 
- ``: 
- ``: 
- ``: 

