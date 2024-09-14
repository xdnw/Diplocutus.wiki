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

### user Selectors
- `USER`: Discord user name
Example: `Borg`
- `USER_ID`: Discord user id
Example: `123456789012345678`
- `@ROLE`: All users with a discord role by a given name or mention
Example: `@Member`
- `ROLE_ID`: All users with the discord role by a given id
Example: `123456789012345678`
- `NATION`: Nation name, id, leader, url, user id or mention (see nation type) - only if registered with Locutus
Example: `Borg`
- `ALLIANCE`: Alliance id, name, url or mention (see alliance type), resolves to the users registered with Locutus
Example: `AA:Rose`
- `*`: All shared users


### Sheet Columns
A google sheet url with one of the following columns is accepted: `user`

---

# Placeholders

---


## \#getAgeMs - [long](arguments#long)
`This command is public`

Get user age in milliseconds

`This command has no arguments`


---

## \#getAvatarUrl - [String](arguments#String)
`This command is public`

Get user avatar url

`This command has no arguments`


---

## \#getColor - [int](arguments#int)
`This command is public`

Get user color

`This command has no arguments`


---

## \#getColorRaw - [int](arguments#int)
`This command is public`

Get user color raw

`This command has no arguments`


---

## \#getCreatedMs - [long](arguments#long)
`This command is public`

Get user date ceated in milliseconds

`This command has no arguments`


---

## \#getEffectiveAvatarUrl - [String](arguments#String)
`This command is public`

Get user effective avatar url

`This command has no arguments`


---

## \#getEffectiveName - [String](arguments#String)
`This command is public`

Get user effective name

`This command has no arguments`


---

## \#getMention - [String](arguments#String)
`This command is public`

Get user mention

`This command has no arguments`


---

## \#getNation - [DBNation](arguments#DBNation)
`This command is public`

Nation class corresponding to this user
If no nation is found, returns null

`This command has no arguments`


---

## \#getNickname - [String](arguments#String)
`This command is public`

Get user nickname

`This command has no arguments`


---

## \#getOnlineStatus - [OnlineStatus](arguments#OnlineStatus)
`This command is public`

Get user online status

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

## \#getServerAgeMs - [long](arguments#long)
`This command is public`

Get time since user join in milliseconds

`This command has no arguments`


---

## \#getTimeJoinedMs - [long](arguments#long)
`This command is public`

Get user time joined in milliseconds

`This command has no arguments`


---

## \#getUrl - [String](arguments#String)
`This command is public`

Get user url

`This command has no arguments`


---

## \#getUserId - [long](arguments#long)
`This command is public`

Discord user id

`This command has no arguments`


---

## \#getUserName - [String](arguments#String)
`This command is public`

Discord user name

`This command has no arguments`


---

## \#hasAccess - [boolean](arguments#boolean)
`This command is public`

If this member has access to a channel

**Arguments:**

`<channel>` - [TextChannel](arguments#textchannel)
A discord guild channel name or mention

---

## \#hasAllRoles - [boolean](arguments#boolean)
`This command is public`

If this member has all roles

**Arguments:**

`<roles>` - [Set&lt;Role&gt;](arguments#setrole)
A comma separated list of discord role names or mentions

---

## \#hasAnyRoles - [boolean](arguments#boolean)
`This command is public`

If this member has any roles

**Arguments:**

`<roles>` - [Set&lt;Role&gt;](arguments#setrole)
A comma separated list of discord role names or mentions

---

## \#hasPermission - [boolean](arguments#boolean)
`This command is public`

If this member has a permission

**Arguments:**

`<permission>` - [Permission](arguments#permission)
A discord role permission

---

## \#hasPermissionChannel - [boolean](arguments#boolean)
`This command is public`

If this member has a permission in a channel

**Arguments:**

`<channel>` - [TextChannel](arguments#textchannel)
A discord guild channel name or mention
`<permission>` - [Permission](arguments#permission)
A discord role permission

---

## \#hasRole - [boolean](arguments#boolean)
`This command is public`

If this member has a role

**Arguments:**

`<role>` - [Role](arguments#role)
A discord role name or mention

---

## \#matches - [boolean](arguments#boolean)
`This command is public`

Matches a nation filter
If no nation is found, returns false

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---