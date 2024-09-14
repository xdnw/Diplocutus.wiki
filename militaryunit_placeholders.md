This page contains a list of functions that can be used as PLACEHOLDERS and FILTERS

### About Arguments
Some functions here may accept an argument. The brackets imply argument type, you do NOT include them when using the function.
 - `<arg>` - A required parameter
 - `[arg]` - An optional parameter
 - `<arg1|arg2>` - Multiple parameters options
 - `<arg=value>` - Default or suggested value
 - `[-f flag]` - A optional command argument flag

### About Placeholders
Placeholders in a text, such as in a spreadsheet or message, are replaced with actual values.

#### Examples:
- `{myFunction}`
- `{functionWithArgs(123)}`
- `{withNamedArgs(myArg: 123 otherArg: 456)}`
- `({conditional}?{ifTrue}:{ifFalse})`
- `9-({numericalFunction}+5)*3`

### About filters
Filters are used to modify a selection. i.e. When you are choosing which things to act upon or display, you use filters to narrow down the selection to ones that meet a certain requirement.
When the return type is a string, the filter can be compared using regex to the value.
When the return type is boolean (true/false), it will be resolved to either 1 or 0

#### Examples:
- `#myBoolean,#myOtherTrueFalseFunction`
- `(#myFunction=5||#myOtherFunction<10)`
- `#textFunction=abc123,#regexFunction=efg.*`
- `(#myFunction<(#myOtherFunction+5)`


### Operators
- TERNARY: `?`
- GREATER_EQUAL: `>=`
- GREATER: `>`
- LESS_EQUAL: `<=`
- LESS: `<`
- NOT_EQUAL: `!=`
- EQUAL: `=`
- PLUS: `+`
- MINUS: `-`
- MULTIPLY: `*`
- DIVIDE: `/`
- POWER: `^`

### militaryunit Selectors
- `MILITARYUNIT`: One of the entity values
Example: `INFANTRY`, `SUPPORT_EQUIPMENT`, `LIGHT_TANKS`, `MEDIUM_TANKS`, `HEAVY_TANKS`, `LIGHT_MECHS`, `HEAVY_MECHS`, `PRECURSOR_MECHS`, `ARTILLERY`, `MISSILE_LAUNCHERS`, `FIGHTERS`, `BOMBERS`, `HELICOPTERS`, `DRONES`, `STEALTH_FIGHTERS`, `STEALTH_BOMBERS`, `DESTROYERS`, `SUBMARINES`, `CRUISERS`, `BATTLESHIPS`, `CARRIERS`


### Sheet Columns
A google sheet url with one of the following columns is accepted: `unit`

---

# Placeholders

---


## \#getAttackPerCapacity - [double](arguments#double)
`This command is public`

Get the attack per capacity of the military unit

`This command has no arguments`


---

## \#getBaseAttack - [double](arguments#double)
`This command is public`

Get the base attack of the military unit

`This command has no arguments`


---

## \#getBaseDefense - [int](arguments#int)
`This command is public`

Get the base defense of the military unit

`This command has no arguments`


---

## \#getBaseMobility - [int](arguments#int)
`This command is public`

Get the base mobility of the military unit

`This command has no arguments`


---

## \#getCapacityType - [MilitaryUnitType](arguments#MilitaryUnitType)
`This command is public`

Get the type of the military unit

`This command has no arguments`


---

## \#getCapacityUsage - [double](arguments#double)
`This command is public`

Get the capacity usage of the military unit

`This command has no arguments`


---

## \#getCombatType - [CombatType](arguments#CombatType)
`This command is public`

Get the combat type of the military unit

`This command has no arguments`


---

## \#getDefensePerCapacity - [double](arguments#double)
`This command is public`

Get the defense per capacity of the military unit

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

Get the name of the military unit

`This command has no arguments`


---

## \#getResource - [double](arguments#double)
`This command is public`

Gets a resource amount from a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts
`<resource>` - [ResourceType](arguments#resourcetype)
The name of a resource

---

## \#getResourceValue - [double](arguments#double)
`This command is public`

Gets the total resource value for a map of resources

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts

---