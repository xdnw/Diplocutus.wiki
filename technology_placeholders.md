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

### technology Selectors
- `TECHNOLOGY`: One of the entity values
Example: `SCIENTIFIC_THEORY`, `ESPIONAGE`, `COUNTER_INTELLIGENCE`, `EDUCATION_TECHNOLOGY`, `ENTERTAINMENT_TECHNOLOGY`, `COMPUTER_TECHNOLOGY`, `VIRTUAL_REALITY`, `ARTIFICIAL_INTELLIGENCE`, `NUCLEAR_TECHNOLOGY`, `ROCKETRY`, `SPACE_EXPLORATION`, `ORBITAL_CONSTRUCTION`, `SPACE_COLONIZATION`, `PRECURSOR_TECHNOLOGY`, `COMMERCIAL_TECHNOLOGY`, `MINING_TECHNOLOGY`, `FACTORY_TECHNOLOGY`, `FUEL_EXTRACTION_TECHNOLOGY`, `ENERGY_TECHNOLOGY`, `TRANSPORTATION_TECHNOLOGY`, `CIVIL_ENGINEERING`, `LAND_RECLAMATION`, `SKYSCRAPER_TECHNOLOGY`, `ROBOTICS`, `URBAN_PLANNING`, `RENEWABLE_ENERGY`, `RARE_METAL_MINING`, `MILITARY_ORGANIZATION`, `INFANTRY_EQUIPMENT`, `ORDNANCE_DEVELOPMENT`, `STEALTH_TECHNOLOGY`, `NAVAL_TECHNOLOGY`, `ARMOR_IMPROVEMENT`, `TANK_TECHNOLOGY`, `MECH_DEVELOPMENT`, `SENSOR_TECHNOLOGY`, `AEROSPACE_DEVELOPMENT`, `CYBER_DEFENSE`, `ELECTRONIC_WARFARE`


### Sheet Columns
A google sheet url with one of the following columns is accepted: `technology`

---

# Placeholders

---


## \#getBaseTechCost - [int](arguments#int)
`This command is public`

Calculate the base tech cost based on acquired technologies, scientific theory level, and artificial intelligence level

**Arguments:**

`<numberOfAquiredTechnologies>` - [int](arguments#int)
A whole number
`<sciTheoryLevel>` - [int](arguments#int)
`<artificialIntelligence>` - [int](arguments#int)

---

## \#getCost - [long](arguments#long)
`This command is public`

Calculate the cost of the technology based on tech cost reduction, base tech cost, and tech level

**Arguments:**

`<techCostReduction>` - [double](arguments#double)
A decimal number
`<numberOfAquiredTechnologies>` - [int](arguments#int)
A whole number
`<sciTheoryLevel>` - [int](arguments#int)
`<artificialIntelligence>` - [int](arguments#int)
`<techLevel>` - [int](arguments#int)

---

## \#getInitialCost - [int](arguments#int)
`This command is public`

Get the initial cost of the technology

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

Get the name of the technology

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