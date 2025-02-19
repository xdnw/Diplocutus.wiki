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

### nation Selectors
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
A google sheet url with one of the following columns is accepted: `nation`, `leader`

---

# Placeholders

---


## \#active_m - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#allianceSeniority - [double](arguments#double)
`This command is public`

Days since joining the alliance

`This command has no arguments`


---

## \#allianceSeniorityApplicant - [double](arguments#double)
`This command is public`

Days since joining the alliance

`This command has no arguments`


---

## \#allianceSeniorityApplicantMs - [long](arguments#long)
`This command is public`

Milliseconds since joining the alliance

`This command has no arguments`


---

## \#allianceSeniorityMs - [long](arguments#long)
`This command is public`

Milliseconds since joining the alliance

`This command has no arguments`


---

## \#allianceSeniorityNoneMs - [long](arguments#long)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#avg_daily_login - [double](arguments#double)
`This command is public`

Decimal pct of days they login

`This command has no arguments`


---

## \#avg_daily_login_turns - [double](arguments#double)
`This command is public`

Decimal pct of turns they login

`This command has no arguments`


---

## \#avg_daily_login_week - [double](arguments#double)
`This command is public`

Decimal pct of days they login in the past week

`This command has no arguments`


---

## \#canBeDeclaredOnByScore - [boolean](arguments#boolean)
`This command is public`

Can be declared on by a nation of score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#canBeSpiedByScore - [boolean](arguments#boolean)
`This command is public`

Can be spied by a nation of score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#canDeclareOnScore - [boolean](arguments#boolean)
`This command is public`

Can declare war on a nation of score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#canSpyOnScore - [boolean](arguments#boolean)
`This command is public`

Can perform a spy attack against a nation of score

**Arguments:**

`<score>` - [double](arguments#double)
A decimal number

---

## \#cellLookup - [Object](arguments#Object)
Sheet lookup

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`<tabName>` - [String](arguments#string)
A single line of text
`<columnSearch>` - [String](arguments#string)
`<columnOutput>` - [String](arguments#string)
`<search>` - [String](arguments#string)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## \#correctAllianceMMR - [boolean](arguments#boolean)
If on the correct MMR for their alliance (if one is set)

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## \#countWars - [int](arguments#int)
`This command is public`

Number of wars matching a filter

**Arguments:**

`<warFilter>` - [Predicate&lt;DBWar&gt;](arguments#predicatedbwar)

---

## \#daysSince3ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last three consecutive daily logins

`This command has no arguments`


---

## \#daysSince4ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last four consecutive daily logins

`This command has no arguments`


---

## \#daysSince5ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last five consecutive daily logins

`This command has no arguments`


---

## \#daysSince6ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last six consecutive daily logins

`This command has no arguments`


---

## \#daysSince7ConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since the last seven consecutive daily logins

`This command has no arguments`


---

## \#daysSinceConsecutiveLogins - [long](arguments#long)
`This command is public`

Days since last specified consecutive daily logins

**Arguments:**

`<checkPastXDays>` - [long](arguments#long)
A whole number
`<sequentialDays>` - [int](arguments#int)

---

## \#daysSinceLastBankDeposit - [double](arguments#double)
`This command is public`

Days since last bank deposit

`This command has no arguments`


---

## \#daysSinceLastDefensiveWarLoss - [double](arguments#double)
`This command is public`

Days since last defensive war

`This command has no arguments`


---

## \#daysSinceLastOffensive - [double](arguments#double)
`This command is public`

Days since their last offensive war

`This command has no arguments`


---

## \#daysSinceLastSelfWithdrawal - [double](arguments#double)
`This command is public`

Days since they last withdrew from their own deposits

`This command has no arguments`


---

## \#daysSinceLastWar - [double](arguments#double)
`This command is public`

Days since last war

`This command has no arguments`


---

## \#equilibriumTaxRate - [double](arguments#double)
The alliance tax rate necessary to break even when distributing raw resources

`This command has no arguments`


**Permission:**
- [Role(ECON)](permissions#role)

---

## \#getActiveWarsWith - [int](arguments#int)
`This command is public`

Get the number of wars with nations matching a filter

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getAgeDays - [int](arguments#int)
`This command is public`

Days since creation

`This command has no arguments`


---

## \#getAllTimeDefensiveWars - [int](arguments#int)
`This command is public`

All time defensive wars involved in

`This command has no arguments`


---

## \#getAllTimeOffDefWars - [Entry\<Integer,Integer\>](arguments#Entry\<Integer,Integer\>)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getAllTimeOffensiveWars - [int](arguments#int)
`This command is public`

All time offensive wars involved in

`This command has no arguments`


---

## \#getAllTimeWars - [int](arguments#int)
`This command is public`

All time wars involved in

`This command has no arguments`


---

## \#getAlliance - [DBAlliance](arguments#DBAlliance)
`This command is public`

The alliance class

`This command has no arguments`


---

## \#getAllianceName - [String](arguments#String)
`This command is public`

Alliance Name

`This command has no arguments`


---

## \#getAllianceRank - [int](arguments#int)
`This command is public`

Alliance rank by score

**Arguments:**

`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

---

## \#getAllianceUrl - [String](arguments#String)
`This command is public`

Game url for alliance

`This command has no arguments`


---

## \#getAlliance_id - [int](arguments#int)
`This command is public`

Alliance ID

`This command has no arguments`


---

## \#getAttacking - [int](arguments#int)
`This command is public`

Get the number of active offensive wars with a list of nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#getAuditResult - [Object](arguments#Object)
Get the Audit result raw value

**Arguments:**

`<audit>` - [AuditType](arguments#audittype)
An audit type

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#getAuditResultString - [String](arguments#String)
Get the Audit result message

**Arguments:**

`<audit>` - [AuditType](arguments#audittype)
An audit type

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## \#getBaseIndex - [double](arguments#double)
`This command is public`

War index without infra, land and tech modifiers

`This command has no arguments`


---

## \#getBuilding - [int](arguments#int)
`This command is public`

Get number of a project or investment

**Arguments:**

`<building>` - [Building](arguments#building)
A city building type
`[-e includeEffects]` - [boolean](arguments#boolean)

---

## \#getCashOutput - [double](arguments#double)
`This command is public`

Cash output

`This command has no arguments`


---

## \#getCommerceIndex - [double](arguments#double)
`This command is public`

Commerce index

`This command has no arguments`


---

## \#getCorporationIncome - [double](arguments#double)
`This command is public`

Corporate income

`This command has no arguments`


---

## \#getDate - [long](arguments#long)
`This command is public`

Unix timestamp of date created

`This command has no arguments`


---

## \#getDef - [int](arguments#int)
`This command is public`

Number of active defensive wars

`This command has no arguments`


---

## \#getDefending - [int](arguments#int)
`This command is public`

Get the number of active defensive wars with a list of nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#getDeposits - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
Get nation deposits

**Arguments:**

`[start]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-o ignoreOffsets]` - [boolean](arguments#boolean)
Do NOT include any manual deposit offesets
`[-e includeExpired]` - [boolean](arguments#boolean)
`[-i includeIgnored]` - [boolean](arguments#boolean)
`[-d excludeTypes]` - [Set&lt;DepositType&gt;](arguments#setdeposittype)
A comma separated list of deposit types

**Permission:**
- [Role(ECON)](permissions#role)

---

## \#getDevastation - [double](arguments#double)
`This command is public`

Devastation

`This command has no arguments`


---

## \#getDiscordUser - [UserWrapper](arguments#UserWrapper)
`This command is public`

Get the discord user object

`This command has no arguments`


---

## \#getEducationIndex - [double](arguments#double)
`This command is public`

Education index

`This command has no arguments`


---

## \#getEmploymentIndex - [double](arguments#double)
`This command is public`

Employment index

`This command has no arguments`


---

## \#getEnemies - [Set\<Integer\>](arguments#Set\<Integer\>)
`This command is public`

Set of nation ids fighting this nation

`This command has no arguments`


---

## \#getEnemyStrength - [double](arguments#double)
`This command is public`

Estimated combined strength of the enemies its fighting

`This command has no arguments`


---

## \#getExpectedWars - [int](arguments#int)
`This command is public`

Number of active offensive and defensive wars based on api

`This command has no arguments`


---

## \#getFighting - [int](arguments#int)
`This command is public`

Get the number of active wars with a list of nations

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#getFreeOffensiveSlots - [int](arguments#int)
`This command is public`

Free offensive war slots

`This command has no arguments`


---

## \#getFuelOutput - [double](arguments#double)
`This command is public`

Fuel income

`This command has no arguments`


---

## \#getId - [int](arguments#int)
`This command is public`

The nation id

`This command has no arguments`


---

## \#getInactiveMs - [long](arguments#long)
`This command is public`

Number of milliseconds inactive

`This command has no arguments`


---

## \#getInfra - [double](arguments#double)
`This command is public`

Total infra in all cities

`This command has no arguments`


---

## \#getLand - [double](arguments#double)
`This command is public`

Total land in their cities

`This command has no arguments`


---

## \#getLeader - [String](arguments#String)
`This command is public`

Leader name

`This command has no arguments`


---

## \#getMaxDef - [int](arguments#int)
`This command is public`

Maximum number of defensive war slots

`This command has no arguments`


---

## \#getMaxOff - [int](arguments#int)
`This command is public`

Maximum offensive war slots

`This command has no arguments`


---

## \#getMilitary - [int](arguments#int)
`This command is public`

Get the amount of a military unit

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name

---

## \#getMineralOutput - [double](arguments#double)
`This command is public`

Mineral income

`This command has no arguments`


---

## \#getName - [String](arguments#String)
`This command is public`

The nation name

`This command has no arguments`


---

## \#getNation - [String](arguments#String)
`This command is public`

Nation Name

`This command has no arguments`


---

## \#getNation_id - [int](arguments#int)
`This command is public`

Nation ID

`This command has no arguments`


---

## \#getNations - [int](arguments#int)
`This command is public`

Number of nations

`This command has no arguments`


---

## \#getNonCoreLand - [double](arguments#double)
`This command is public`

Non core land

`This command has no arguments`


---

## \#getNumDefWarsSince - [int](arguments#int)
`This command is public`

Number of defensive wars since date

**Arguments:**

`<date>` - [long](arguments#long)
A whole number

---

## \#getNumOffWarsSince - [int](arguments#int)
`This command is public`

Number of offensive wars since date

**Arguments:**

`<date>` - [long](arguments#long)
A whole number

---

## \#getNumReports - [int](arguments#int)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getNumWars - [int](arguments#int)
`This command is public`

Number of active offensive and defensive wars

`This command has no arguments`


---

## \#getNumWarsAgainstActives - [int](arguments#int)
`This command is public`

All time wars against active nations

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

Number of active offensive wars

`This command has no arguments`


---

## \#getOnlineStatus - [OnlineStatus](arguments#OnlineStatus)
`This command is public`

Discord online status

`This command has no arguments`


---

## \#getOtherIncome - [double](arguments#double)
`This command is public`

Other income

`This command has no arguments`


---

## \#getPoliticalPowerOutput - [double](arguments#double)
`This command is public`

Political power output

`This command has no arguments`


---

## \#getPopulation - [double](arguments#double)
`This command is public`

Total population in all cities

`This command has no arguments`


---

## \#getPosition - [int](arguments#int)
`This command is public`

Raw positional value (0 = remove, 1 = applicant, 2 = member, 3 = leader)

`This command has no arguments`


---

## \#getPositionEnum - [Rank](arguments#Rank)
`This command is public`

Alliance position enum id
0 = None or Removed
1 = Applicant
2 = Member
3 = Leader

`This command has no arguments`


---

## \#getPowerIndex - [double](arguments#double)
`This command is public`

Power index

`This command has no arguments`


---

## \#getProductionOutput - [double](arguments#double)
`This command is public`

Production output

`This command has no arguments`


---

## \#getProject - [int](arguments#int)
`This command is public`

Get number of a project or investment

**Arguments:**

`<project>` - [Project](arguments#project)
A project name. Replace spaces with `_`. See: <https://diplomacy-strife.fandom.com/wiki/Projects>

---

## \#getProtectionEnds - [long](arguments#long)
`This command is public`

Game turns left on the beige color bloc

`This command has no arguments`


---

## \#getProtectionRemainingMs - [long](arguments#long)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getQuality - [double](arguments#double)
`This command is public`

Get the production quality of a military unit

**Arguments:**

`<unit>` - [MilitaryUnit](arguments#militaryunit)
Military unit name

---

## \#getRareMetalOutput - [double](arguments#double)
`This command is public`

Rare metal output

`This command has no arguments`


---

## \#getRelativeStrength - [double](arguments#double)
`This command is public`

Relative strength compared to enemies its fighting (1 = equal)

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

## \#getRevenue - [Map\<ResourceType,Double\>](arguments#Map\<ResourceType,Double\>)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getRevenueConverted - [double](arguments#double)
`This command is public`

`No description provided`

`This command has no arguments`


---

## \#getScore - [double](arguments#double)
`This command is public`

Nation Score (ns)

`This command has no arguments`


---

## \#getSheetUrl - [String](arguments#String)
`This command is public`

Google sheet named url

`This command has no arguments`


---

## \#getStabilityIndex - [double](arguments#double)
`This command is public`

Stability index

`This command has no arguments`


---

## \#getStrength - [double](arguments#double)
`This command is public`

Estimate strength from base index and infra / 12

`This command has no arguments`


---

## \#getStrongestEnemy - [double](arguments#double)
`This command is public`

Effective strength of the strongest nation this nation is fighting

`This command has no arguments`


---

## \#getStrongestEnemyOfScore - [double](arguments#double)
`This command is public`

Get the effective military strength of the strongegst nation within the provided score range

**Arguments:**

`<minScore>` - [double](arguments#double)
A decimal number
`<maxScore>` - [double](arguments#double)

---

## \#getStrongestEnemyRelative - [double](arguments#double)
`This command is public`

Relative strength of the strongest nation this nation is fighting (1 = equal)

`This command has no arguments`


---

## \#getStrongestOffEnemyOfScore - [double](arguments#double)
`This command is public`

Effective strength of the strongest nation this nation is attacking (offensive war)

**Arguments:**

`<minScore>` - [double](arguments#double)
A decimal number
`<maxScore>` - [double](arguments#double)

---

## \#getTaxIncome - [double](arguments#double)
`This command is public`

Tax income

`This command has no arguments`


---

## \#getTechIndex - [double](arguments#double)
`This command is public`

Tech index

`This command has no arguments`


---

## \#getTechnology - [int](arguments#int)
`This command is public`

Get the level of a technology

**Arguments:**

`<technology>` - [Technology](arguments#technology)

---

## \#getTier - [int](arguments#int)
`This command is public`

Development tier (every 10k)

`This command has no arguments`


---

## \#getTransportationIndex - [double](arguments#double)
`This command is public`

Transportation index

`This command has no arguments`


---

## \#getUraniumOutput - [double](arguments#double)
`This command is public`

Uranium output

`This command has no arguments`


---

## \#getUrl - [String](arguments#String)
`This command is public`

Game url for nation

`This command has no arguments`


---

## \#getUserAgeDays - [double](arguments#double)
`This command is public`

Age of discord account in days

`This command has no arguments`


---

## \#getUserAgeMs - [long](arguments#long)
`This command is public`

Age of discord account in milliseconds

`This command has no arguments`


---

## \#getUserDiscriminator - [String](arguments#String)
`This command is public`

The registered discord username and user discriminator

`This command has no arguments`


---

## \#getUserId - [Long](arguments#Long)
`This command is public`

The registered discord user id

`This command has no arguments`


---

## \#getUserMention - [String](arguments#String)
`This command is public`

The registered discord user mention (or null)

`This command has no arguments`


---

## \#getWarIndex - [double](arguments#double)
`This command is public`

War Index

`This command has no arguments`


---

## \#hasProtection - [boolean](arguments#boolean)
`This command is public`

Has protection

`This command has no arguments`


---

## \#inactivity_streak - [int](arguments#int)
`This command is public`

Number of times since this nation's creation that they have been inactive for a specified number of days

**Arguments:**

`<daysInactive>` - [int](arguments#int)
A whole number
`<checkPastXDays>` - [long](arguments#long)

---

## \#isAttackingEnemyOfScore - [boolean](arguments#boolean)
`This command is public`

If this nation has an offensive war against an enemy in the provided score range

**Arguments:**

`<minScore>` - [double](arguments#double)
A decimal number
`<maxScore>` - [double](arguments#double)

---

## \#isEnemy - [boolean](arguments#boolean)
`This command is public`

If this nation is in the enemies coalition

`This command has no arguments`


---

## \#isFightingActive - [boolean](arguments#boolean)
`This command is public`

If fighting a war against another active nation

`This command has no arguments`


---

## \#isFightingEnemyOfScore - [boolean](arguments#boolean)
`This command is public`

If this nation has a war with an enemy in the provided score range

**Arguments:**

`<minScore>` - [double](arguments#double)
A decimal number
`<maxScore>` - [double](arguments#double)

---

## \#isIn - [boolean](arguments#boolean)
`This command is public`

If this nation is in a nation list

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## \#isInAllianceGuild - [boolean](arguments#boolean)
`This command is public`

If in the discord guild for their alliance

`This command has no arguments`


---

## \#isInMilcomGuild - [boolean](arguments#boolean)
`This command is public`

If in the milcom discord guild for their alliance

`This command has no arguments`


---

## \#isInSpyRange - [boolean](arguments#boolean)
`This command is public`

If a specified nation is within this nations espionage range

**Arguments:**

`<other>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## \#isInWarRange - [boolean](arguments#boolean)
`This command is public`

If this nation is in war declare range of the current attacking nation

`This command has no arguments`


---

## \#isInactiveForWar - [boolean](arguments#boolean)
`This command is public`

If inactive for war range period

`This command has no arguments`


---

## \#isOnline - [boolean](arguments#boolean)
`This command is public`

If online ingame or discord

`This command has no arguments`


---

## \#isReroll - [int](arguments#int)
`This command is public`

Returns self nation ID if the nation is a reroll, otherwise 0

`This command has no arguments`


---

## \#isVacation - [boolean](arguments#boolean)
`This command is public`

Number of turns in Vacation Mode (VM)

`This command has no arguments`


---

## \#isVerified - [boolean](arguments#boolean)
`This command is public`

If registered with this Bot

`This command has no arguments`


---

## \#lastBankDeposit - [long](arguments#long)
`This command is public`

Unix timestamp when last deposited in a bank

`This command has no arguments`


---

## \#lastSelfWithdrawal - [long](arguments#long)
`This command is public`

Unix timestamp when they last withdrew from their own deposits

`This command has no arguments`


---

## \#login_daychange - [double](arguments#double)
`This command is public`

Decimal pct of times they login during UTC daychange

`This command has no arguments`


---

## \#lostInactiveWar - [boolean](arguments#boolean)
`This command is public`

If this nation is not daily active and lost their most recent war

`This command has no arguments`


---

## \#minWarResistance - [double](arguments#double)
`This command is public`

Minimum resistance of self in current active wars

`This command has no arguments`


---

## \#passesAudit - [boolean](arguments#boolean)
If the nation passes an audit

**Arguments:**

`<audit>` - [AuditType](arguments#audittype)
An audit type

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---