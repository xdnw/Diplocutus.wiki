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

### timedpolicy Selectors
- `TIMEDPOLICY`: One of the entity values
Example: `TEMPORARY_TAX_INCREASE`, `EMERGENCY_CONSCRIPTION`, `FUND_RESEARCH_PROJECT`, `REQUIRE_FACTORY_OVERTIME`, `REQUIRE_MINE_OVERTIME`, `PRIORITIZE_MAJOR_PROJECTS`, `PRIORITIZE_NEW_DEVELOPMENT`, `PRIORITIZE_LAND_ACQUISITION`, `PRIORITIZE_RECONSTRUCTION`, `FUND_LAND_PURCHASE`, `FUND_NEW_DEVELOPMENT`, `PURCHASE_FOREIGN_TECHNOLOGY`, `IMPORT_MINERALS`, `CONTRACT_FOREIGN_FACTORIES`, `IMPORT_URANIUM`, `IMPORT_RARE_METALS`, `ARCHAEOLOGY_SURVEY`, `GEOLOGICAL_SURVEY`, `EXPEDITE_PROJECTS`, `RENEGOTIATE_BUDGET`, `HOST_PRESS_CONFERENCE`, `BROADCAST_PROPAGANDA`, `LEASE_RESOURCE_AREA`, `DISMANTLE_PRECURSOR_SITE`, `FOREIGN_INVESTMENT_AGREEMENT`, `IMPORT_FUEL`, `VR_PROPAGANDA`, `EXPAND_NATION_PARKS`, `RESEARCH_BUDGET`, `EDUCATION_BUDGET`, `TRANSPORTATION_BUDGET`, `POWER_BUDGET`, `WELFARE_BUDGET`, `MILITARY_BUDGET`, `BUSINESS_SUBSIDIZATION`, `FUEL_EXTRACTION_SUBSIDIZATION`, `MINING_SUBSIDIZATION`, `FACTORY_SUBSIDIZATION`, `RESEARCH_LAB_SUBSIDIZATION`, `INFRASTRUCTURE_BUDGET`, `LAND_RECLAMATION_BUDGET`, `PROJECT_BUDGET`, `ESPIONAGE_BUDGET`, `DIRECT_OPERATIONS`


### Sheet Columns
A google sheet url with one of the following columns is accepted: `policy`

---

# Placeholders

---


## \#getName - [String](arguments#String)
`This command is public`

Get the name of the policy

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