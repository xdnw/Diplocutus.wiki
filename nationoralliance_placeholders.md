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

### nationoralliance Selectors
- `nation:NATION_NAME`: A qualified nation name
Example: `nation:Borg`
- `leader:NATION_NAME`: A qualified leader name
Example: `leader:Danzek`
- `aa:ALLIANCE_NAME`: A qualified alliance name
Example: `aa:Rose`
- `alliance:ALLIANCE_NAME`: A qualified alliance name
Example: `alliance:Eclipse`
- `nation/NATION_ID`: A nation url
Example: `nation/2163`
- `alliance/ALLIANCE_ID`: An alliance url
Example: `alliance/1411`
- `coalition:COALITION`: A qualified coalition name
Example: `coalition:allies`
- `~COALITION`: A coalition name
Example: `~enemies`
- `NATION_NAME`: An unqualified nation name
Example: `Borg`
- `LEADER_NAME`: An unqualified leader name
Example: `Danzek`
- `NATION_ID`: A nation id
Example: `189573`
- `ALLIANCE_ID`: An alliance id
Example: `790`
- `@ROLE_MENTION`: A discord role mention or name
Example: `@Member`
- `ROLE_ID`: A discord role id
Example: `123456789012345678`
- `@USER_MENTION`: A discord user mention or name
Example: `@xdnw`
- `USER_ID`: A discord user id
Example: `123456789012345678`
- `*`: All nations


### Sheet Columns
A google sheet url with one of the following columns is accepted: `nation`, `alliance`

---

# Placeholders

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

## \#isValid - [boolean](arguments#boolean)
`This command is public`

If this exists in game

`This command has no arguments`


---