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

In the meantime, here's some AI generated shit that I'll replace when I have time:
# 🎮 Action Scripting Reference

---

## 🔹 Variables & Control Flow

- `set: varName, type, value` → Set **local** variable (`@varName`)
- `setg: varName, type, value` → Set **global** variable (`&varName`)
- `setd: varName, type, value` → Set **disposable** variable (`#varName`)
- `dispose: variable` → Remove local variable
- `disposeGlobal: variable` → Remove global variable
- `autoDispose / ad` → Clear all disposable (`#`) variables

---

## 🧠 Debug & Utility

- `log: message` → Log to console
- `alert: title, message` → Show popup

---

## 📍 Coordinates

- `wcoords++: variable, x, y` → Increment coordinates

---

## 🔁 Function Calls

- `call: actionName` → New scope
- `callChild: actionName` → Inherit scope
- `callAt: actionName, wcoords` → Call at tile
- `return` → Abort action

---

## 🔄 Loops

- `loop: id` → Start loop
- `back: id` → Jump back (infinite unless controlled)
- `backPer: id, area` → Loop per tile (`#id_loopIndex` auto)

---

## 🚩 Flags (Booleans)

- `isUnit: variable, wcoords, unitType`
- `containsUnit: variable, area, unitType`
- `isTribe: variable, tribeType`
- `hasEffect: variable, wcoords, unitEffectType`
- `unitExists: variable, wcoords`
- `not: variable` → Invert boolean

---

## 📊 State Functions

- `getRadius: variable, origin, radius, allowCenter`
- `getOrigin: variable`
- `getX: variable, wcoords`
- `getY: variable, wcoords`
- `getMember: variable, area, index`
- `getCount: variable, area`
- `getCapital: variable`

---

## ⚔️ Commands

### 💰 Economy
- `addStars: amount, wcoords, delay`

### 🏗️ Tiles
- `build: wcoords, improvementType, deductCost`
- `destroy: wcoords`

### 🌍 Tile Effects
- `addTileEffect: tileEffectType, wcoords`
- `removeTileEffect: tileEffectType, wcoords`

### 🧬 Unit Effects
- `addUnitEffect: unitEffectType, wcoords`
- `removeUnitEffect: unitEffectType, wcoords`

### 💤 Unit State
- `unitExhaustion: wcoords, moved, attacked`

### 🪖 Units
- `trainUnit: unitType, wcoords, deductCost`
- `attackUnit: origin, target, shouldMove`
- `damageUnit: origin, target, shouldMove`
- `damageUnitManual: origin, target, amount, shouldMove`
- `healUnit: wcoords, amount`
- `convertUnit: origin, target`
- `explore: origin`
- `promote: origin`
- `upgrade: origin, unitType`
- `reveal: origin, showPopup`
- `kill: origin`
- `recover: origin`

### 🧠 Progression
- `research: techType, cost`

### 🏙️ City
- `ruleArea: origin`
- `addCityReward: origin, cityRewardType`
- `unfound: wcoords`

### 📈 Score
- `increaseScore: amount, origin`
- `decreaseScore: amount`

---

## 🔊 Effects

- `sfx: sfxType`
- `vfx: vfxType, wcoords`

**VFX Types:**  
`darkpuff, embers, explosion, green, halo, heal, love, poison, puff, shine, sparkles, startfire, stopfire, startfoam, stopfoam, startrainbowfire, stoprainbowfire`

---

## 📳 Screen

- `screenShake: duration, amount`  
  → Values ÷10 internally (10 = 1s / 1 intensity)

---