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

### building Selectors
- `BUILDING`: One of the entity values
Example: `RESEARCH_CENTERS`, `ANCIENT_RUIN`, `PRECURSOR_MATRIX`, `UNIVERSITIES`, `SCHOOL_DISTRICTS`, `TRADE_SCHOOLS`, `COMMERCIAL_DISTRICTS`, `TRADITIONAL_POWER_PLANTS`, `SOLAR_PLANTS`, `WIND_PLANTS`, `NUCLEAR_PLANTS`, `PRECURSOR_ZERO_POINT_REACTORS`, `FACTORY_DISTRICTS`, `PRECURSOR_FABRICATORS`, `MINING_DISTRICTS`, `PRECURSOR_CORE_EXTRACTOR`, `ENTERTAINMENT_DISTRICTS`, `FUEL_EXTRACTORS`, `RICH_FUEL_FIELD`, `URANIUM_MINES`, `RARE_METAL_MINES`, `ROADS`, `RAIL_NETWORKS`, `AIRPORTS`, `PORTS`, `SUBWAY`, `PRECURSOR_TELEPORTATION_HUBS`, `ARMY_BASES`, `NAVAL_BASES`, `AIR_BASES`, `RESIDENTIAL_DISTRICTS`, `RICH_MINING_AREA`


### Sheet Columns
A google sheet url with one of the following columns is accepted: `building`

---

# Placeholders

---


## \#getBaseCost - [int](arguments#int)
`This command is public`

Get the base cost of the building

`This command has no arguments`


---

## \#getCorporationIncomePerLevel - [int](arguments#int)
`This command is public`

Get the corporation income per level of the building

`This command has no arguments`


---

## \#getDailyProductionPerLevel - [int](arguments#int)
`This command is public`

Get the daily production per level of the building

`This command has no arguments`


---

## \#getJobsPerLevel - [int](arguments#int)
`This command is public`

Get the jobs per level of the building

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

Get the name of the building

`This command has no arguments`


---

## \#getRequiredProject - [Project](arguments#Project)
`This command is public`

Get the required project of the building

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

## \#getScaleFactor - [double](arguments#double)
`This command is public`

Get the scale factor of the building

`This command has no arguments`


---

## \#getTechLevel - [int](arguments#int)
`This command is public`

Get the level of the building

`This command has no arguments`


---

## \#getUnlockRequirement - [Technology](arguments#Technology)
`This command is public`

Get the unlock requirement of the building

`This command has no arguments`


---