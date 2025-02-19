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

### alliance Selectors
- `aa:ALLIANCE_NAME`: A qualified alliance name
Example: `aa:Rose`
- `alliance:ALLIANCE_NAME`: A qualified alliance name
Example: `alliance:Eclipse`
- `alliance/ALLIANCE_ID`: An alliance url
Example: `alliance/1411`
- `ALLIANCE_ID`: An alliance id
Example: `790`
- `coalition:COALITION`: A qualified coalition name
Example: `coalition:allies`
- `~COALITION`: A coalition name
Example: `~enemies`
- `*`: All alliances


### Sheet Columns
A google sheet url with one of the following columns is accepted: `alliance`

---

# Placeholders

---


## \#countNations - [int](arguments#int)
`This command is public`

Count of nations in alliance matching a filter

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getAlliance_id - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAverage - [double](arguments#double)
`This command is public`

Average of nation attribute for specific nations in alliance

**Arguments:**

`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getAveragePer - [double](arguments#double)
`This command is public`

Returns the average value of the given attribute per another attribute (such as cities)

**Arguments:**

`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
`<per>` - [NationAttributeDouble](arguments#nationattributedouble)
`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getDateCreated - [long](arguments#long)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getDef - [int](arguments#int)
`This command is public`

Defensive wars

`This command has no arguments`


---

## \#getExpectedWars - [int](arguments#int)
`This command is public`

Total number of active wars

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getNumWars - [int](arguments#int)
`This command is public`

Total number of active wars

`This command has no arguments`


---

## \#getNumWarsSince - [int](arguments#int)
`This command is public`

Number of offensive and defensive wars since date

**Arguments:**

`<date>` - [long](arguments#long)
A whole number

---

## \#getOff - [int](arguments#int)
`This command is public`

Offensive wars

`This command has no arguments`


---

## \#getRank - [int](arguments#int)
`This command is public`

Rank by score

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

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

## \#getRevenue - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

Alliance revenue

`This command has no arguments`


---

## \#getScore - [double](arguments#double)
`This command is public`

`No description provided`

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getSheetUrl - [String](arguments#String)
`This command is public`

Google sheet named url

`This command has no arguments`


---

## \#getTotal - [double](arguments#double)
`This command is public`

Sum of nation attribute for specific nations in alliance

**Arguments:**

`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getTreatiedAllies - [Set\<DBAlliance\>](arguments#Set\<DBAlliance\>)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getTreatyOrdinal - [int](arguments#int)
`This command is public`

Get the treaty level number with another alliance

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url

---

## \#getTreatyType - [TreatyType](arguments#TreatyType)
`This command is public`

Get the treaty type with another alliance

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url

---

## \#getUrl - [String](arguments#String)
`This command is public`

Get the alliance's in-game link

`This command has no arguments`


---

## \#hasDefensiveTreaty - [boolean](arguments#boolean)
`This command is public`

Is allied with another alliance

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

---