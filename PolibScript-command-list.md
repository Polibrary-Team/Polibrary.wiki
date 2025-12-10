# List of commands
Here you can find a list of all the commands that are in polibScript.

## Generic
These are miscellanious primitive commands that do very basic stuff.
* `set:variableName object value`: Initializes or if variable already exists, sets, a variable.
* `log:message(string)`: Logs a message. Useful for testing.
* `alert:message(string)`: UNFINISHED!

## Flags
Flags are commands that set boolean variables.
* `isunit:variableName location(wcoords) unit(unitType)`: Checks if the unit on given coordinates matches the specified unit.
* `containsunit:variableName area(wcoords[]) unit(unitType)`: Checks if the area contains a unit of the specified type.

## Functions
Functions are commands that set variables.
* `getradius:variableName origin(wcoords) radius(int) allowCenter(bool)`: Gets the surrounding area of `origin` with a radius of `radius`. `allowCenter` specifies if the output wcoods[] should include `origin`.
* `getorigin:variableName`: Gets the coordinates where the pAction was executed. Vital for most pAction logic.

## Commands
Commands execute code.
* `setimprovement:`

# WIKI UNDER CONSTRUCTION
Sorry, I havent finished this wiki page yet!

-wasd_