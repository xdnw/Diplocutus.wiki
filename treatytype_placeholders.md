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

### treatytype Selectors
- `TREATYTYPE`: One of the entity values
Example: `NONE`, `MDPAP`, `MDAP`, `MDOAP`, `MNDAP`, `MNDOAP`, `MDP`, `MNDP`, `PROTECTORATE`, `ODOAP`, `ODP`, `PIAT`, `TOA`, `NAP`


### Sheet Columns
A google sheet url with one of the following columns is accepted: `treaty_type`

---

# Placeholders

---


## \#getColor - [String](arguments#String)
`This command is public`

Hex Color of treaty

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

Get the name of the treaty.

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

## \#getStrength - [int](arguments#int)
`This command is public`

Get the numeric strength of the treaty

`This command has no arguments`


---

## \#isDefensive - [boolean](arguments#boolean)
`This command is public`

If this is a defensive treaty

`This command has no arguments`


---

## \#isMandatoryDefensive - [boolean](arguments#boolean)
`This command is public`

If this is a defensive treaty

`This command has no arguments`


---

## \#isOffensive - [boolean](arguments#boolean)
`This command is public`

If this is an offensive treaty

`This command has no arguments`


---