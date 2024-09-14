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

### treaty Selectors
- `ALLIANCES:ALLIANCES`: A treaty between two sets of alliances or coalitions (direction agnostic)
Example: `Rose:Eclipse`, `Rose,Eclipse:~allies`
- `ALLIANCES>ALLIANCES`: A treaty from one alliance or coalition to another
Example: `Rose>Eclipse`
- `ALLIANCES<ALLIANCES`: A treaty from one alliance or coalition to another
Example: `Rose<Eclipse`
- `*`: All treaties


### Sheet Columns
A google sheet url with one of the following columns is accepted: `treaty`

---

# Placeholders

---


## \#getDate - [long](arguments#long)
`This command is public`

Date this treaty was signed

`This command has no arguments`


---

## \#getEndTime - [long](arguments#long)
`This command is public`

Absolute turns (since unix epoch) this treaty ends

`This command has no arguments`


---

## \#getFrom - [DBAlliance](arguments#DBAlliance)
`This command is public`

Get the alliance that sent this treaty

`This command has no arguments`


---

## \#getFromId - [int](arguments#int)
`This command is public`

id of the alliance that sent this treaty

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

## \#getTimeRemaining - [long](arguments#long)
`This command is public`

Number of turns until this treaty ends

`This command has no arguments`


---

## \#getTo - [DBAlliance](arguments#DBAlliance)
`This command is public`

Get the alliance that received this treaty

`This command has no arguments`


---

## \#getToId - [int](arguments#int)
`This command is public`

id of the alliance that received this treaty

`This command has no arguments`


---

## \#getType - [TreatyType](arguments#TreatyType)
`This command is public`

Type of this treaty

`This command has no arguments`


---

## \#isAlliance - [boolean](arguments#boolean)
`This command is public`

If this treaty is between the given alliances

**Arguments:**

`<fromOrTo>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

---

## \#toLineString - [String](arguments#String)
`This command is public`

`No description provided`

`This command has no arguments`


---