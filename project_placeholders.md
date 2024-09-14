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

### project Selectors
- `PROJECT`: One of the entity values
Example: `NATIONAL_HIGHWAY_SYSTEM`, `CAPITAL_SUBWAY_SYSTEM`, `CIVIL_ENGINEERING_COLLEGE`, `HIGH_SPEED_RAIL_NETWORK`, `HYPERLOOP_NETWORK`, `MAJOR_HYDRO_DAM`, `GREEN_ENERGY_GRID`, `ENERGY_EFFICIENT_BUILDING_STANDARDS`, `POWER_STORAGE_DAM_NETWORK`, `GENERATION_III_REACTORS`, `PRECURSOR_REACTOR_ACTIVATION`, `CAPITAL_UNIVERSITY`, `NATIONAL_EDUCATION_SYSTEM`, `VIRTUAL_REALITY_LEARNING_CENTER`, `ORBITAL_RESEARCH_STATION`, `SPORTS_STADIUM`, `DEEPWATER_PORT`, `INTERNATIONAL_AIRPORT`, `NATIONAL_PARK`, `ORBITAL_POSITIONING_SATELLITE`, `ORBITAL_COMMUNICATION_SATELLITE`, `ORBITAL_INTERNET_SATELLITE_NETWORK`, `NATIONAL_OBSERVATORY`, `NATIONAL_SPACE_AGENCY`, `ORBITAL_TELESCOPE`, `ORBITAL_SENSOR_ARRAY`, `EXPERIMENTAL_FUEL_LAB`, `ADVANCED_ROCKET_FUELS`, `REUSABLE_ROCKET_PROGRAM`, `ARMY_ENGINEER_CORPS`, `BORDER_FORTIFICATIONS`, `CRUISE_MISSILE_PROGRAM`, `MISSILE_DEFENSE_SYSTEM`, `STEALTH_FRAME_DEVELOPMENT`, `PRECURSOR_MECH_EXPERIMENTAL_REPLICATION`, `EXPERIMENTAL_STEALTH_FIELD`, `SPY_SATELLITE`, `INTELLIGENCE_AGENCY`, `NATIONAL_SECURITY_AGENCY`, `COLLEGE_OF_GEOLOGY`, `COLLEGE_OF_ARCHAEOLOGY`, `DEPARTMENT_OF_GEOLOGY`, `DEPARTMENT_OF_ARCHAEOLOGY`, `TRANSPORTATION_INVESTMENT`, `POWER_INVESTMENT`, `EDUCATION_INVESTMENT`, `COMMERCIAL_INVESTMENT`, `MILITARY_INVESTMENT`, `CITY_INVESTMENT`, `RESIDENTIAL_INVESTMENT`, `TECHNOLOGY_INVESTMENT`, `HEALTHCARE_INVESTMENT`


### Sheet Columns
A google sheet url with one of the following columns is accepted: `project`

---

# Placeholders

---


## \#getBaseCost - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getCategory - [ProjectCategory](arguments#ProjectCategory)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

`No description provided`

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