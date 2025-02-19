## AllianceMetric
A Bot metric for alliances

Options:
- **MEMBERS**
---
## AllianceMetricMode
`No description provided`

Options:
- **TOTAL**
- **PER_NATION**
- **PER_CITY**
---
## ApiKey
A nation api key in the form `<nation>:<key>`

`No examples provided`

---
## AuditType
An audit type

Options:
- **INACTIVE**
---
## AutoNickOption
Mode for automatically giving discord nicknames

Options:
- **FALSE: `No nickname given`**
- **LEADER: `Set to leader name`**
- **NATION: `Set to nation name`**
- **DISCORD: `Set to discord name`**
- **NICKNAME: `Set to discord nickname`**
---
## AutoRoleOption
Mode for automatically giving discord roles

Options:
- **FALSE: `No roles given`**
- **ALL: `Alliance roles created for all (see: `AUTOROLE_TOP_X`)`**
- **ALLIES: `Alliance roles created for allies (see: `allies` coalition)`**
---
## BeigeAlertRequiredStatus
A discord status for receiving alerts when a nation leaves beige

Options:
- **ONLINE**
- **ONLINE_AWAY**
- **ONLINE_AWAY_DND**
- **ANY**
---
## Boolean
`No description provided`

Examples:
- true
- false
---
## Building
A city building type

Options:
- **RESEARCH_CENTERS**
- **ANCIENT_RUIN**
- **PRECURSOR_MATRIX**
- **UNIVERSITIES**
- **SCHOOL_DISTRICTS**
- **TRADE_SCHOOLS**
- **COMMERCIAL_DISTRICTS**
- **TRADITIONAL_POWER_PLANTS**
- **SOLAR_PLANTS**
- **WIND_PLANTS**
- **NUCLEAR_PLANTS**
- **PRECURSOR_ZERO_POINT_REACTORS**
- **FACTORY_DISTRICTS**
- **PRECURSOR_FABRICATORS**
- **MINING_DISTRICTS**
- **PRECURSOR_CORE_EXTRACTOR**
- **ENTERTAINMENT_DISTRICTS**
- **FUEL_EXTRACTORS**
- **RICH_FUEL_FIELD**
- **URANIUM_MINES**
- **RARE_METAL_MINES**
- **ROADS**
- **RAIL_NETWORKS**
- **AIRPORTS**
- **PORTS**
- **SUBWAY**
- **PRECURSOR_TELEPORTATION_HUBS**
- **ARMY_BASES**
- **NAVAL_BASES**
- **AIR_BASES**
- **RESIDENTIAL_DISTRICTS**
- **RICH_MINING_AREA**
---
## Category
A discord category name or mention

Examples:
- category-name
---
## Class\[PlaceholderType\]
An entity type for a placeholder
Used for sheets or formatted messages

Examples:
- nation
- city
- alliance
- war
---
## ClearRolesEnum
Types of users to clear roles of

Options:
- **UNUSED: `Alliance name roles which have no members`**
- **ALLIANCE: `All alliance name roles`**
- **DELETED_ALLIANCES: `Alliance name roles with no valid in-game alliance`**
- **INACTIVE_ALLIANCES: `Alliance name roles with no active members`**
- **NOT_ALLOW_LISTED: `Alliance name roles not in the allow list (defined by settings:`AUTOROLE_ALLIANCES,AUTOROLE_TOP_X` and coalition:`MASKED_ALLIANCES``**
- **NON_MEMBERS: `Users who are not in the alliance in-game`**
- **NON_ALLIES: `Users who are not in the alliance, or the `allies` / `offshore` coalition in-game`**
---
## Coalition
One of the default Bot coalition names

Options:
- **DNR: `Alliances to inclide members and applicants in the Do Not Raid list`**
- **DNR_MEMBER: `Alliances to include members of in the Do Not Raid list`**
- **CAN_RAID: `Alliances to not include in the Do Not Raid list`**
- **FA_FIRST: `Alliances to e.g. request peace before countering`**
- **CAN_RAID_INACTIVE: `Alliances to not include inactives in the Do Not Raid list`**
- **COUNTER: `Alliances to always counter`**
- **IGNORE_FA: `Alliances to not ping fa for`**
- **ENEMIES: `Enemies`**
- **ALLIES: `Allies`**
- **MASKED_ALLIANCES: `Additional alliances to mask with `/role autoassign` (if alliance masking is enabled)`**
- **TRACK_DEPOSITS: `Alliances to track the deposits of`**
- **UNTRACKED: `Dont track war alerts from these alliances`**
- **WHITELISTED: `Is whitelisted to use Bot commands (root admin)`**
- **MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`**
---
## Color
A color name or hex code

Examples:
- #420420
---
## CommandBehavior
The behavior for a command button

Options:
- **DELETE_MESSAGE**
- **UNPRESS**
- **DELETE_BUTTONS**
- **DELETE_PRESSED_BUTTON**
- **EPHEMERAL**
---
## CommandCallable
`No description provided`

`No examples provided`

---
## Conflict
The name of a stored conflict between two coalitions

`No examples provided`

---
## ConflictCategory
The category for a conflict

Options:
- **GENERATED**
- **UNVERIFIED**
- **MICRO**
- **NON_MICRO**
- **GREAT**
---
## CustomSheet
A custom sheet name that has been created in this guild
Custom sheets have named tabs comprised of template-selection pairs

`No examples provided`

---
## DBAlliance
An alliance name id or url

Examples:
- 'Error 404'
- 7413
- https://diplomacyandstrife.com/alliance/1411
---
## DBNation
nation id, name or url

Examples:
- Borg
- <@664156861033086987>
- Danzek
- 189573
- https://diplomacyandstrife.com/nation/2163
---
## DBWar
A war id or url

Examples:
- https://diplomacyandstrife.com/war/1234
---
## DepositType
A note to use for a bank transfer

Options:
- **DEPOSIT**
- **TAX**
- **CONTRIBUTION**
- **LOAN**
- **GRANT**
- **IGNORE**
- **TRADE**
- **EXPIRE**
- **DECAY**
---
## DepositTypeInfo
A DepositType optionally with a value and a city tag
See: <https://github.com/xdnw/diplocutus/wiki/deposits#transfer-notes>

Examples:
- #grant #city=1
---
## Double
A decimal number

Examples:
- 3.0
- 3*4.5-6/2
- 50.3m
---
## EmbeddingSource
The name of an data set

`No examples provided`

---
## EnemyAlertChannelMode
An alert mode for the ENEMY_ALERT_CHANNEL when enemies leave beige

Options:
- **PING_USERS_IN_RANGE**
- **PING_ROLE_IN_RANGE**
- **PING_ROLE_ALL**
---
## FlowType
Bank transaction flow type (internal, withdrawal, depost)

Options:
- **INTERNAL**
- **WITHDRAWAL**
- **DEPOSIT**
---
## Font
A font name

Examples:
- Arial
---
## GPTProvider
`No description provided`

`No examples provided`

---
## GoogleDoc
A google document id or url

Examples:
- document:1X2Y3Z4
- https://docs.google.com/document/d/1X2Y3Z4/edit
---
## Guild
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

Examples:
- 647252780817448972
---
## GuildDB
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

Examples:
- 647252780817448972
---
## GuildOrAlliance
A guild or alliance name, url or id. Prefix with `AA:` or `guild:` to avoid ambiguity if there exists both by the same name or id

Examples:
- guild:216800987002699787
- aa:1234
---
## GuildSetting
Bot guild settings

`No examples provided`

---
## GuildSettingCategory
The guild setting category

Options:
- **DEFAULT**
- **FOREIGN_AFFAIRS**
- **WAR_ALERTS**
- **PROTECTION_ALERTS**
- **GAME_ALERTS**
- **WAR_ROOM**
- **BANK_ACCESS**
- **BANK_INFO**
- **TAX**
- **AUDIT**
- **ROLE**
- **REWARD**
- **RECRUIT**
- **INTERVIEW**
- **BOUNTY**
- **ARTIFICIAL_INTELLIGENCE**
---
## ICategorizableChannel
A categorized discord guild channel name or mention

Examples:
- #channel
---
## ICommand
A discord slash command reference for the bot

`No examples provided`

---
## ImageType
An image or captcha type for Optical Character Recognition (OCR)

Options:
- **CAPTCHA_NORMAL**
- **CAPTCHA_INTERFERENCE_LINE**
- **CAPTCHA_SPOT**
- **CAPTCHA_WHITE_CHAR**
- **CAPTCHA_HOLLOW_CHAR**
- **CLEAR**
- **NONE**
- **SCORE**
- **TEAM**
- **PLAYER**
---
## Integer
A whole number

Examples:
- 3
- 3*4-6/2
- 50.3m
---
## List\<[ApiKey](#ApiKey)\>
A list of api keys

`No examples provided`

---
## List\<[Integer](#Integer)\>
A list of whole numbers (comma separated)

`No examples provided`

---
## List\<[String](#String)\>\[TextArea\]
Multiple words or text separated by spaces
Use quotes for multi-word arguments

Examples:
- a b c
---
## Long
A whole number

Examples:
- 3
- 3*4-6/2
- 50.3k
---
## Long\[Timediff\]
A time difference or unix timestamp which will resolve as a difference relative to the current date

Examples:
- 5d
- 1w10h3m25s
- timestamp:1682013943000
---
## Long\[Timestamp\]
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

Examples:
- 5d
- 1w10h3m25s
- dd/MM/yyyy
- timestamp:1682013943000
---
## MMRDouble
4 decimal numbers representing barracks, factory, hangar, drydock

Examples:
- 0.0/2.0/5.0/0.0
- 5553
---
## MMRInt
4 whole numbers representing barracks,factory,hangar,drydock

Examples:
- 5553
- 0/2/5/0
---
## MMRMatcher
An string matching for a nation's military buildings (MMR)
In the form `505X` where `X` is any military building

`No examples provided`

---
## Map\<[Building](#Building),[Integer](#Integer)\>
A comma separated list of buildings and their amounts

Examples:
- {subway=12,commercial_district=56}
---
## Map\<[MilitaryUnit](#MilitaryUnit),[Long](#Long)\>
A comma separated list of units and their amounts

Examples:
- {soldiers=12,tanks=56}
---
## Map\<[NationFilter](#NationFilter),[MMRMatcher](#MMRMatcher)\>
A map of nation filters to MMR
Use X for any military building
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

Examples:
- #land<10:505X
#land>=10:0250
---
## Map\<[NationFilter](#NationFilter),[Role](#Role)\>
Auto assign roles based on conditions
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
Accepts a list of filters to a role.
In the form:
```
#land<10:@someRole
#land>=10:@otherRole
```
Use `*` as the filter to match all nations.
Only alliance members can be given role

`No examples provided`

---
## Map\<[ResourceType](#ResourceType),[Double](#Double)\>
A comma separated list of resources and their amounts

Examples:
- {money=1.2,food=6}
- food 5,money 3
- 5f 3$ 10.5c
- $53
- {food=1}*1.5
---
## Map\<[ResourceType](#ResourceType),[Double](#Double)\>\[AllianceDepositLimit\]
A comma separated list of resources and their amounts, which will be restricted by an alliance's account balance

Examples:
- {money=1.2,food=6}
- food 5,money 3
- 5f 3$ 10.5c
- $53
---
## Map\<[ResourceType](#ResourceType),[Double](#Double)\>\[NationDepositLimit\]
A comma separated list of resources and their amounts, which will be restricted by an nations's account balance

Examples:
- {money=1.2,food=6}
- food 5,money 3
- 5f 3$ 10.5c
- $53
---
## Map\<[Role](#Role),Set\<[Role](#Role)\>\>
A map of a discord role to a set of roles (comma separated)

Examples:
- @Role1=@Role2,@Role3
@role4=@role5,@role6
---
## Map\<[String](#String),[String](#String)\>
`No description provided`

`No examples provided`

---
## MathOperation
Math comparison operation

Options:
- **LESSER_EQUAL**
- **GREATER_EQUAL**
- **NOT_EQUAL**
- **EQUAL**
- **GREATER**
- **LESSER**
---
## Member
A discord user mention, or if a nation name, id or url if they are registered

Examples:
- @member
- borg
---
## Message
A discord message url

Examples:
- https://discord.com/channels/647252780817448972/973848742769885194/975827690877780050
---
## MessageChannel
A discord channel name or mention

Examples:
- #channel
---
## MilitaryUnit
Military unit name

Options:
- **INFANTRY**
- **SUPPORT_EQUIPMENT**
- **LIGHT_TANKS**
- **MEDIUM_TANKS**
- **HEAVY_TANKS**
- **LIGHT_MECHS**
- **HEAVY_MECHS**
- **PRECURSOR_MECHS**
- **ARTILLERY**
- **MISSILE_LAUNCHERS**
- **FIGHTERS**
- **BOMBERS**
- **HELICOPTERS**
- **DRONES**
- **STEALTH_FIGHTERS**
- **STEALTH_BOMBERS**
- **DESTROYERS**
- **SUBMARINES**
- **CRUISERS**
- **BATTLESHIPS**
- **CARRIERS**
---
## ModelType
A GPT model name

Options:
- **GPT_4**
- **GPT_4_32K**
- **GPT_3_5_TURBO**
- **GPT_3_5_TURBO_16K**
- **TEXT_DAVINCI_003**
- **TEXT_DAVINCI_002**
- **TEXT_DAVINCI_001**
- **TEXT_CURIE_001**
- **TEXT_BABBAGE_001**
- **TEXT_ADA_001**
- **DAVINCI**
- **CURIE**
- **BABBAGE**
- **ADA**
- **CODE_DAVINCI_002**
- **CODE_DAVINCI_001**
- **CODE_CUSHMAN_002**
- **CODE_CUSHMAN_001**
- **DAVINCI_CODEX**
- **CUSHMAN_CODEX**
- **TEXT_DAVINCI_EDIT_001**
- **CODE_DAVINCI_EDIT_001**
- **TEXT_EMBEDDING_ADA_002**
- **TEXT_SIMILARITY_DAVINCI_001**
- **TEXT_SIMILARITY_CURIE_001**
- **TEXT_SIMILARITY_BABBAGE_001**
- **TEXT_SIMILARITY_ADA_001**
- **TEXT_SEARCH_DAVINCI_DOC_001**
- **TEXT_SEARCH_CURIE_DOC_001**
- **TEXT_SEARCH_BABBAGE_DOC_001**
- **TEXT_SEARCH_ADA_DOC_001**
- **CODE_SEARCH_BABBAGE_CODE_001**
- **CODE_SEARCH_ADA_CODE_001**
---
## NationAttribute
A completed nation attribute that accepts no arguments, returns an object, typically a string, number, boolean or enum
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>

Examples:
- color
- war_policy
- continent
- city(1)
---
## NationAttributeDouble
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>

Examples:
- score
- ships
- land
- getCitiesSince(5d)
---
## NationFilter
A comma separated list of filters (can include nations and alliances)

Examples:
- #position>1,#land<=5
---
## NationList
A comma separated list of nations, alliances and filters

Examples:
- borg,AA:Cataclysm,#position>1
---
## NationMeta
`No description provided`

Options:
- **INTERVIEW_DEPOSITS**
- **INTERVIEW_WAR_ROOM**
- **INTERVIEW_CHECKUP**
- **INTERVIEW_INDEX**
- **SPY_OPS_DAY**
- **SPY_OPS_AMOUNT_DAY**
- **SPY_OPS_AMOUNT_TOTAL**
- **DISCORD_APPLICANT**
- **BORGMAS**
- **INTERVIEW_TRANSFER_SELF**
- **BANKER_WITHDRAW_LIMIT**
- **REFERRER**
- **INCENTIVE_REFERRER**
- **INCENTIVE_INTERVIEWER**
- **IA_CATEGORY_MAX_STAGE**
- **INCENTIVE_MENTOR**
- **CURRENT_MENTOR**
- **PROTECTION_ALERT_MODE**
- **PROTECTION_ALERT_REQUIRED_STATUS**
- **PROTECTION_ALERT_REQUIRED_LOOT**
- **PROTECTION_ALERT_SCORE_LEEWAY**
- **RECRUIT_AD_COUNT**
- **LOGIN_NOTIFY**
- **GPT_PROVIDER**
- **GPT_OPTIONS**
- **REPORT_BAN**
- **GPT_MODERATED**
- **GPT_SOURCES**
- **BANK_TRANSFER_REQUIRED_AMOUNT**
- **BANK_TRANSFER_LAST_UPDATED**
---
## NationOrAlliance
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

Examples:
- Borg
- https://diplomacyandstrife.com/alliance/1234
- aa:1234
---
## NationOrAllianceOrGuild
A nation or alliance name, url or id, or a guild id

Examples:
- Borg
- alliance/1411
- 647252780817448972
---
## Number
A decimal number

Examples:
- 3.0
- 3.2*4-6/2
- 50.3k
---
## OnlineStatus
A discord user online status

Options:
- **ONLINE**
- **IDLE**
- **DO_NOT_DISTURB**
- **INVISIBLE**
- **OFFLINE**
- **UNKNOWN**
---
## ParametricCallable\[NationAttributeCallable\]
The name of a nation attribute
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>

Examples:
- color
- war_policy
- continent
---
## Parser
`No description provided`

Examples:
- boolean
- String
- Set<Integer>
---
## Permission
A discord role permission

Options:
- **MANAGE_CHANNEL**
- **MANAGE_SERVER**
- **VIEW_AUDIT_LOGS**
- **VIEW_CHANNEL**
- **VIEW_GUILD_INSIGHTS**
- **MANAGE_ROLES**
- **MANAGE_PERMISSIONS**
- **MANAGE_WEBHOOKS**
- **MANAGE_EMOJIS_AND_STICKERS**
- **MANAGE_GUILD_EXPRESSIONS**
- **MANAGE_EVENTS**
- **VIEW_CREATOR_MONETIZATION_ANALYTICS**
- **CREATE_INSTANT_INVITE**
- **KICK_MEMBERS**
- **BAN_MEMBERS**
- **NICKNAME_CHANGE**
- **NICKNAME_MANAGE**
- **MODERATE_MEMBERS**
- **MESSAGE_ADD_REACTION**
- **MESSAGE_SEND**
- **MESSAGE_TTS**
- **MESSAGE_MANAGE**
- **MESSAGE_EMBED_LINKS**
- **MESSAGE_ATTACH_FILES**
- **MESSAGE_HISTORY**
- **MESSAGE_MENTION_EVERYONE**
- **MESSAGE_EXT_EMOJI**
- **USE_APPLICATION_COMMANDS**
- **MESSAGE_EXT_STICKER**
- **MESSAGE_ATTACH_VOICE_MESSAGE**
- **MANAGE_THREADS**
- **CREATE_PUBLIC_THREADS**
- **CREATE_PRIVATE_THREADS**
- **MESSAGE_SEND_IN_THREADS**
- **PRIORITY_SPEAKER**
- **VOICE_STREAM**
- **VOICE_CONNECT**
- **VOICE_SPEAK**
- **VOICE_MUTE_OTHERS**
- **VOICE_DEAF_OTHERS**
- **VOICE_MOVE_OTHERS**
- **VOICE_USE_VAD**
- **VOICE_START_ACTIVITIES**
- **VOICE_USE_SOUNDBOARD**
- **VOICE_USE_EXTERNAL_SOUNDS**
- **VOICE_SET_STATUS**
- **REQUEST_TO_SPEAK**
- **ADMINISTRATOR**
- **UNKNOWN**
---
## Predicate\<[AuditType](#AuditType)\>
A bot audit type for a nation

`No examples provided`

---
## Predicate\<[Building](#Building)\>
A city building type

`No examples provided`

---
## Predicate\<[Conflict](#Conflict)\>
Public and registered alliance conflicts added to the bot
Unlisted conflicts are not supported by conflict selectors

`No examples provided`

---
## Predicate\<[DBAlliance](#DBAlliance)\>
<https://github.com/xdnw/diplocutus/wiki/alliance_placeholders>

`No examples provided`

---
## Predicate\<[DBNation](#DBNation)\>
`/help find_nation_placeholder`

`No examples provided`

---
## Predicate\<[DBWar](#DBWar)\>
`No description provided`

`No examples provided`

---
## Predicate\<[GuildDB](#GuildDB)\>
A discord guild

`No examples provided`

---
## Predicate\<[GuildSetting](#GuildSetting)\>
A bot setting in a guild

`No examples provided`

---
## Predicate\<[MilitaryUnit](#MilitaryUnit)\>
A military unit type

`No examples provided`

---
## Predicate\<[NationList](#NationList)\>
One or more groups of nations

`No examples provided`

---
## Predicate\<[NationOrAlliance](#NationOrAlliance)\>
A nation or alliance

`No examples provided`

---
## Predicate\<[Project](#Project)\>
A project

`No examples provided`

---
## Predicate\<[ResourceType](#ResourceType)\>
A game resource

`No examples provided`

---
## Predicate\<[Technology](#Technology)\>
A Technology

`No examples provided`

---
## Predicate\<[TimedPolicy](#TimedPolicy)\>
A timed policy

`No examples provided`

---
## Predicate\<[Treaty](#Treaty)\>
A treaty between two alliances

`No examples provided`

---
## Predicate\<[TreatyType](#TreatyType)\>
A treaty type

`No examples provided`

---
## Predicate\<[UserWrapper](#UserWrapper)\>
A discord user

`No examples provided`

---
## Project
A project name. Replace spaces with `_`. See: <https://diplomacy-strife.fandom.com/wiki/Projects>

Options:
- **NATIONAL_HIGHWAY_SYSTEM**
- **CAPITAL_SUBWAY_SYSTEM**
- **CIVIL_ENGINEERING_COLLEGE**
- **HIGH_SPEED_RAIL_NETWORK**
- **HYPERLOOP_NETWORK**
- **MAJOR_HYDRO_DAM**
- **GREEN_ENERGY_GRID**
- **ENERGY_EFFICIENT_BUILDING_STANDARDS**
- **POWER_STORAGE_DAM_NETWORK**
- **GENERATION_III_REACTORS**
- **PRECURSOR_REACTOR_ACTIVATION**
- **CAPITAL_UNIVERSITY**
- **NATIONAL_EDUCATION_SYSTEM**
- **VIRTUAL_REALITY_LEARNING_CENTER**
- **ORBITAL_RESEARCH_STATION**
- **SPORTS_STADIUM**
- **DEEPWATER_PORT**
- **INTERNATIONAL_AIRPORT**
- **NATIONAL_PARK**
- **ORBITAL_POSITIONING_SATELLITE**
- **ORBITAL_COMMUNICATION_SATELLITE**
- **ORBITAL_INTERNET_SATELLITE_NETWORK**
- **NATIONAL_OBSERVATORY**
- **NATIONAL_SPACE_AGENCY**
- **ORBITAL_TELESCOPE**
- **ORBITAL_SENSOR_ARRAY**
- **EXPERIMENTAL_FUEL_LAB**
- **ADVANCED_ROCKET_FUELS**
- **REUSABLE_ROCKET_PROGRAM**
- **ARMY_ENGINEER_CORPS**
- **BORDER_FORTIFICATIONS**
- **CRUISE_MISSILE_PROGRAM**
- **MISSILE_DEFENSE_SYSTEM**
- **STEALTH_FRAME_DEVELOPMENT**
- **PRECURSOR_MECH_EXPERIMENTAL_REPLICATION**
- **EXPERIMENTAL_STEALTH_FIELD**
- **SPY_SATELLITE**
- **INTELLIGENCE_AGENCY**
- **NATIONAL_SECURITY_AGENCY**
- **COLLEGE_OF_GEOLOGY**
- **COLLEGE_OF_ARCHAEOLOGY**
- **DEPARTMENT_OF_GEOLOGY**
- **DEPARTMENT_OF_ARCHAEOLOGY**
- **TRANSPORTATION_INVESTMENT**
- **POWER_INVESTMENT**
- **EDUCATION_INVESTMENT**
- **COMMERCIAL_INVESTMENT**
- **MILITARY_INVESTMENT**
- **CITY_INVESTMENT**
- **RESIDENTIAL_INVESTMENT**
- **TECHNOLOGY_INVESTMENT**
- **HEALTHCARE_INVESTMENT**
---
## ProtectionAlertMode
A mode for receiving alerts when a nation leaves beige

Options:
- **NO_ALERTS**
- **INACTIVE_NONES**
- **NONES**
- **NONES_INACTIVE_APPS**
- **ANYONE_NOT_BLACKLISTED**
---
## Rank
One of the default in-game position levels

Options:
- **NONE**
- **APPLICANT**
- **MEMBER**
- **LEADER**
---
## Report
`No description provided`

`No examples provided`

---
## ReportType
`No description provided`

Options:
- **MULTI**
- **REROLL**
- **FRAUD**
- **BANK_DEFAULT**
- **COUPING**
- **THREATS_COERCION**
- **LEAKING**
- **DEFAMATION**
- **SPAMMING**
- **IMPERSONATING**
- **PHISHING**
- **BEHAVIOR_OOC**
---
## Report\[ReportPerms\]
`No description provided`

`No examples provided`

---
## ResourceType
The name of a resource

Options:
- **CASH**
- **TECHNOLOGY**
- **PRODUCTION**
- **MINERALS**
- **URANIUM**
- **RARE_METALS**
- **FUEL**
- **POLITICAL_SUPPORT**
- **CRYPTO**
---
## Role
A discord role name or mention

Examples:
- @role
- role
---
## Roles
A discord role name, mention or id

Options:
- **REGISTERED: `auto role for anyone who is verified with the bot`**
- **MEMBER: `Members can run commands`**
- **ADMIN: `Admin has access to alliance / guild management commands`**
- **MILCOM: `Access to milcom related commands`**
- **MILCOM_NO_PINGS: `Access to milcom related commands- doesn't receive pings`**
- **ECON: `Has access to econ gov commands`**
- **ECON_STAFF: `Has access to economy information commands`**
- **FOREIGN_AFFAIRS: `Role required to see other alliance's embassy channel`**
- **FOREIGN_AFFAIRS_STAFF: `Role for some basic FA commands`**
- **INTERNAL_AFFAIRS: `Access to IA related commands`**
- **INTERNAL_AFFAIRS_STAFF: `Role for some basic IA commands, such as accepting applicants`**
- **APPLICANT: `Applying to join the alliance in-game`**
- **INTERVIEWER: `Role to get pinged when a user requests an interview to join the alliance`**
- **MENTOR: `Role for mentoring applicants who have completed their interview`**
- **GRADUATED: `Members with this role can have their interview channels archived`**
- **ENEMY_ALERT: `Gets pinged when a nation leaves protection (in their score range), and they have a slot free`**
- **ENEMY_ALERT_OPT_OUT: `Opt out of received war target alerts`**
- **ENEMY_ALERT_OFFLINE: `Able to receive enemy alerts when offline or invisible on discord (unless opt out, or player setting overrides)`**
- **PROTECTION_ALERT: `Gets pinged when a nation leaves protection (in their score range), and they have a slot free`**
- **PROTECTION_ALERT_OPT_OUT: `Opt out of received war target alerts`**
- **AUDIT_ALERT_OPT_OUT: `Opt out of received audit alerts`**
- **NO_GRANT: `Role to signify temporary member, not elligable for grants`**
- **MAIL: `Can use mail commands`**
- **AI_COMMAND_ACCESS: `Access to AI commands on the discord server`**
- **ESPIONAGE_ALERTS: `Role to receive pings when an alliance member gets spied`**
- **BLITZ_PARTICIPANT: `Opt in to blitz participation (clear this regularly)`**
- **BLITZ_PARTICIPANT_OPT_OUT: `Opt in to blitz participation (clear this regularly)`**
---
## SelectionAlias
A selection alias name that has been created in this guild
Used to reference a list of nations or other entities that can be used in commands and sheets
If the command supports it, you can specify a new selection alias inline e.g. `nation:*,#land>10`

`No examples provided`

---
## Set\<[AllianceMetric](#AllianceMetric)\>
A comma separated list of alliance metrics

`No examples provided`

---
## Set\<[AuditType](#AuditType)\>
A comma separated list of audit types

`No examples provided`

---
## Set\<[AutoAuditType](#AutoAuditType)\>
A comma separated list of auto audit types

`No examples provided`

---
## Set\<[Building](#Building)\>
A comma separated list of building types

`No examples provided`

---
## Set\<[Category](#Category)\>
A comma separated list of discord categories

Examples:
- interview,warcat,public
---
## Set\<[Conflict](#Conflict)\>
The name of a stored conflict between two coalitions

`No examples provided`

---
## Set\<[DBAlliance](#DBAlliance)\>
A comma separated list of alliances

Examples:
- Cataclysm,790
---
## Set\<[DBNation](#DBNation)\>
A comma separated list of nations, alliances and filters

Examples:
- borg,AA:Cataclysm,#position>1
---
## Set\<[DBWar](#DBWar)\>
A war

`No examples provided`

---
## Set\<[DepositType](#DepositType)\>
A comma separated list of deposit types

`No examples provided`

---
## Set\<[DnsMetric](#DnsMetric)\>
A comma separated list of beige reasons for defeating an enemy in war

`No examples provided`

---
## Set\<[EmbeddingSource](#EmbeddingSource)\>
A comma separated list of data sets

`No examples provided`

---
## Set\<[EmbeddingType](#EmbeddingType)\>
A comma separated list of embedding types

`No examples provided`

---
## Set\<[GuildDB](#GuildDB)\>
A discord guild

`No examples provided`

---
## Set\<[GuildSetting](#GuildSetting)\>
A bot setting in a guild

`No examples provided`

---
## Set\<[Integer](#Integer)\>
`No description provided`

Examples:
- 1,2,5
---
## Set\<[Member](#Member)\>
A comma separated list of discord user mentions, or if a nation name, id or url if they are registered

Examples:
- @member1,@member2
- `*`
---
## Set\<[MilitaryUnit](#MilitaryUnit)\>
A comma separated list of military units

Examples:
- SOLDIER,TANK,AIRCRAFT,SHIP,MISSILE,NUKE
---
## Set\<[NationAttribute](#NationAttribute)\>
A comma separated list of nation attributes

Examples:
- warpolicy,color
---
## Set\<[NationAttributeDouble](#NationAttributeDouble)\>
A comma separated list of numeric nation attributes

Examples:
- score,soldiers
---
## Set\<[NationList](#NationList)\>
One or more groups of nations

`No examples provided`

---
## Set\<[NationOrAlliance](#NationOrAlliance)\>
A comma separated list of nations and alliances

Examples:
- borg,AA:Cataclysm
---
## Set\<[NationOrAllianceOrGuild](#NationOrAllianceOrGuild)\>
A comma separated list of nations, alliances and guild ids

Examples:
- borg,AA:Cataclysm,647252780817448972
---
## Set\<[Project](#Project)\>
A comma separated list of nation projects

`No examples provided`

---
## Set\<[ProviderType](#ProviderType)\>
A comma separated list of provider types

`No examples provided`

---
## Set\<[ResourceType](#ResourceType)\>
A comma separated list of resource types

Examples:
- aluminum
- money
- `*`
- manu
- raws
- !food
---
## Set\<[Role](#Role)\>
A comma separated list of discord role names or mentions

Examples:
- @role1,@role2
---
## Set\<[Roles](#Roles)\>
A comma separated list of bot Roles

`No examples provided`

---
## Set\<[SpreadSheet](#SpreadSheet)\>
A comma separated list of spreadsheets

`No examples provided`

---
## Set\<[String](#String)\>\[WikiCategory\]
A comma separated list of wiki categories

`No examples provided`

---
## Set\<[Technology](#Technology)\>
A Technology

`No examples provided`

---
## Set\<[TimedPolicy](#TimedPolicy)\>
A timed policy

`No examples provided`

---
## Set\<[Treaty](#Treaty)\>
A treaty between two alliances

`No examples provided`

---
## Set\<[TreatyType](#TreatyType)\>
A treaty type

`No examples provided`

---
## Set\<[UserWrapper](#UserWrapper)\>
A discord user

`No examples provided`

---
## Set\<[WarStatus](#WarStatus)\>
A comma separated list of war statuses

Examples:
- ACTIVE,EXPIRED
---
## Set\<[WarType](#WarType)\>
A comma separated list of war declaration types

Examples:
- ATTRITION,RAID
---
## SheetKey
The name of a premade sheet
Premade sheet commands assign a google sheet to a key, so subsequent commands use the same sheet

Options:
- **TRANSFER_SHEET**
- **BANK_TRANSACTION_SHEET**
- **NOTE_SHEET**
- **IA_SHEET**
- **WAR_BUILDUP_SHEET**
- **GRANT_SHEET**
- **COALITION_SHEET**
- **NATION_SHEET**
- **DESERTER_SHEET**
- **MAIL_RESPONSES_SHEET**
- **ALLIANCES_SHEET**
- **ROI_SHEET**
- **TAX_SHEET**
- **TAX_RECORD_SHEET**
- **TAX_GRAPH_SHEET**
- **WAR_SHEET**
- **ACTIVE_COMBATANT_SHEET**
- **COUNTER_SHEET**
- **MMR_SHEET**
- **SPYOP_SHEET**
- **TAX_BRACKET_SHEET**
- **STOCKPILE_SHEET**
- **WAR_COST_SHEET**
- **CURRENT_LOOT_SHEET**
- **WAR_COST_BY_ALLIANCE_SHEET**
- **WAR_COST_BY_RESOURCE_SHEET**
- **ACTIVITY_SHEET**
- **CITY_GRAPH_SHEET**
- **WAR_COST_BY_CITY_SHEET**
- **MILITARY_GRAPH_SHEET**
- **REVENUE_SHEET**
- **PROJECT_SHEET**
- **INTERVIEW_SHEET**
- **NATION_META_SHEET**
- **TRADE_PROFIT_SHEET**
- **TRADE_VOLUME_SHEET**
- **MMR_BY_SCORE_SHEET**
- **WARCHEST_SHEET**
- **ENEMY_SHEET**
- **PRIORITY_ENEMY_SHEET**
- **ALLY_SHEET**
- **UNDERUTILIZED_ALLY_SHEET**
- **DEPOSIT_SHEET**
- **ANSWER_SHEET**
- **ESCROW_SHEET**
- **REPORTS_SHEET**
- **LOANS_SHEET**
- **RENAME_CHANNELS**
- **OFFSHORE_DEPOSITS**
- **NEWSLETTER**
- **CONTINENT_SHEET**
- **RAID_SHEET**
- **ATTACK_BREAKDOWN_SHEET**
- **MERGES_SHEET**
- **MILITARY_RANKING**
- **FORUM_PROFILES**
- **INACTIVITY_STREAK**
- **SETTINGS_SERVERS**
- **PURCHASE_BULK**
- **ACTIVITY_SHEET_DAY**
- **ACTIVITY_SHEET_TURN**
- **SPY_FREE**
---
## SheetTemplate
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline

`No examples provided`

---
## SpreadSheet
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

Examples:
- sheet:1X2Y3Z4
- https://docs.google.com/spreadsheets/d/1X2Y3Z4/edit#gid=0
---
## String
A single line of text

Examples:
- hello
---
## String\[Autoparse\]
`No description provided`

`No examples provided`

---
## String\[GuildCoalition\]
A name for a default or custom Bot coalition

`No examples provided`

---
## String\[TextArea\]
A single line of text

Examples:
- hello
---
## TaxRate\[Autoparse\]
`No description provided`

`No examples provided`

---
## Technology
`No description provided`

Options:
- **SCIENTIFIC_THEORY**
- **ESPIONAGE**
- **COUNTER_INTELLIGENCE**
- **EDUCATION_TECHNOLOGY**
- **ENTERTAINMENT_TECHNOLOGY**
- **COMPUTER_TECHNOLOGY**
- **VIRTUAL_REALITY**
- **ARTIFICIAL_INTELLIGENCE**
- **NUCLEAR_TECHNOLOGY**
- **ROCKETRY**
- **SPACE_EXPLORATION**
- **ORBITAL_CONSTRUCTION**
- **SPACE_COLONIZATION**
- **PRECURSOR_TECHNOLOGY**
- **COMMERCIAL_TECHNOLOGY**
- **MINING_TECHNOLOGY**
- **FACTORY_TECHNOLOGY**
- **FUEL_EXTRACTION_TECHNOLOGY**
- **ENERGY_TECHNOLOGY**
- **TRANSPORTATION_TECHNOLOGY**
- **CIVIL_ENGINEERING**
- **LAND_RECLAMATION**
- **SKYSCRAPER_TECHNOLOGY**
- **ROBOTICS**
- **URBAN_PLANNING**
- **RENEWABLE_ENERGY**
- **RARE_METAL_MINING**
- **MILITARY_ORGANIZATION**
- **INFANTRY_EQUIPMENT**
- **ORDNANCE_DEVELOPMENT**
- **STEALTH_TECHNOLOGY**
- **NAVAL_TECHNOLOGY**
- **ARMOR_IMPROVEMENT**
- **TANK_TECHNOLOGY**
- **MECH_DEVELOPMENT**
- **SENSOR_TECHNOLOGY**
- **AEROSPACE_DEVELOPMENT**
- **CYBER_DEFENSE**
- **ELECTRONIC_WARFARE**
---
## TextChannel
A discord guild channel name or mention

Examples:
- #channel
---
## TimedPolicy
A timed policy

Options:
- **TEMPORARY_TAX_INCREASE**
- **EMERGENCY_CONSCRIPTION**
- **FUND_RESEARCH_PROJECT**
- **REQUIRE_FACTORY_OVERTIME**
- **REQUIRE_MINE_OVERTIME**
- **PRIORITIZE_MAJOR_PROJECTS**
- **PRIORITIZE_NEW_DEVELOPMENT**
- **PRIORITIZE_LAND_ACQUISITION**
- **PRIORITIZE_RECONSTRUCTION**
- **FUND_LAND_PURCHASE**
- **FUND_NEW_DEVELOPMENT**
- **PURCHASE_FOREIGN_TECHNOLOGY**
- **IMPORT_MINERALS**
- **CONTRACT_FOREIGN_FACTORIES**
- **IMPORT_URANIUM**
- **IMPORT_RARE_METALS**
- **ARCHAEOLOGY_SURVEY**
- **GEOLOGICAL_SURVEY**
- **EXPEDITE_PROJECTS**
- **RENEGOTIATE_BUDGET**
- **HOST_PRESS_CONFERENCE**
- **BROADCAST_PROPAGANDA**
- **LEASE_RESOURCE_AREA**
- **DISMANTLE_PRECURSOR_SITE**
- **FOREIGN_INVESTMENT_AGREEMENT**
- **IMPORT_FUEL**
- **VR_PROPAGANDA**
- **EXPAND_NATION_PARKS**
- **RESEARCH_BUDGET**
- **EDUCATION_BUDGET**
- **TRANSPORTATION_BUDGET**
- **POWER_BUDGET**
- **WELFARE_BUDGET**
- **MILITARY_BUDGET**
- **BUSINESS_SUBSIDIZATION**
- **FUEL_EXTRACTION_SUBSIDIZATION**
- **MINING_SUBSIDIZATION**
- **FACTORY_SUBSIDIZATION**
- **RESEARCH_LAB_SUBSIDIZATION**
- **INFRASTRUCTURE_BUDGET**
- **LAND_RECLAMATION_BUDGET**
- **PROJECT_BUDGET**
- **ESPIONAGE_BUDGET**
- **DIRECT_OPERATIONS**
---
## TransferSheet
A google spreadsheet id or url. Must have a `nation` or `leader` column as well as the names of each resource

Examples:
- sheet:1X2Y3Z4
- https://docs.google.com/spreadsheets/d/1X2Y3Z4/edit#gid=0
---
## Treaty
A treaty between two alliances
Link two alliances, separated by a colon

`No examples provided`

---
## TreatyType
An in-game treaty type

Options:
- **NONE**
- **MDPAP**
- **MDAP**
- **MDOAP**
- **MNDAP**
- **MNDOAP**
- **MDP**
- **MNDP**
- **PROTECTORATE**
- **ODOAP**
- **ODP**
- **PIAT**
- **TOA**
- **NAP**
---
## TypedFunction\<[AuditType](#AuditType),[Double](#Double)\>
A bot audit type for a nation

`No examples provided`

---
## TypedFunction\<[AuditType](#AuditType),[String](#String)\>
A bot audit type for a nation

`No examples provided`

---
## TypedFunction\<[Building](#Building),[Double](#Double)\>
A city building type

`No examples provided`

---
## TypedFunction\<[Building](#Building),[String](#String)\>
A city building type

`No examples provided`

---
## TypedFunction\<[Conflict](#Conflict),[Double](#Double)\>
Public and registered alliance conflicts added to the bot
Unlisted conflicts are not supported by conflict selectors

`No examples provided`

---
## TypedFunction\<[Conflict](#Conflict),[String](#String)\>
Public and registered alliance conflicts added to the bot
Unlisted conflicts are not supported by conflict selectors

`No examples provided`

---
## TypedFunction\<[DBAlliance](#DBAlliance),[Double](#Double)\>
<https://github.com/xdnw/diplocutus/wiki/alliance_placeholders>

`No examples provided`

---
## TypedFunction\<[DBAlliance](#DBAlliance),[String](#String)\>
<https://github.com/xdnw/diplocutus/wiki/alliance_placeholders>

`No examples provided`

---
## TypedFunction\<[DBNation](#DBNation),[Double](#Double)\>
`/help find_nation_placeholder`

`No examples provided`

---
## TypedFunction\<[DBNation](#DBNation),[String](#String)\>
`/help find_nation_placeholder`

`No examples provided`

---
## TypedFunction\<[DBWar](#DBWar),[Double](#Double)\>
A war

`No examples provided`

---
## TypedFunction\<[DBWar](#DBWar),[String](#String)\>
A war

`No examples provided`

---
## TypedFunction\<[GuildDB](#GuildDB),[Double](#Double)\>
A discord guild

`No examples provided`

---
## TypedFunction\<[GuildDB](#GuildDB),[String](#String)\>
A discord guild

`No examples provided`

---
## TypedFunction\<[GuildSetting](#GuildSetting),[Double](#Double)\>
A bot setting in a guild

`No examples provided`

---
## TypedFunction\<[GuildSetting](#GuildSetting),[String](#String)\>
A bot setting in a guild

`No examples provided`

---
## TypedFunction\<[MilitaryUnit](#MilitaryUnit),[Double](#Double)\>
A military unit type

`No examples provided`

---
## TypedFunction\<[MilitaryUnit](#MilitaryUnit),[String](#String)\>
A military unit type

`No examples provided`

---
## TypedFunction\<[NationList](#NationList),[Double](#Double)\>
One or more groups of nations

`No examples provided`

---
## TypedFunction\<[NationList](#NationList),[String](#String)\>
One or more groups of nations

`No examples provided`

---
## TypedFunction\<[NationOrAlliance](#NationOrAlliance),[Double](#Double)\>
A nation or alliance

`No examples provided`

---
## TypedFunction\<[NationOrAlliance](#NationOrAlliance),[String](#String)\>
A nation or alliance

`No examples provided`

---
## TypedFunction\<[Project](#Project),[Double](#Double)\>
A project

`No examples provided`

---
## TypedFunction\<[Project](#Project),[String](#String)\>
A project

`No examples provided`

---
## TypedFunction\<[ResourceType](#ResourceType),[Double](#Double)\>
A game resource

`No examples provided`

---
## TypedFunction\<[ResourceType](#ResourceType),[String](#String)\>
A game resource

`No examples provided`

---
## TypedFunction\<[Technology](#Technology),[Double](#Double)\>
A Technology

`No examples provided`

---
## TypedFunction\<[Technology](#Technology),[String](#String)\>
A Technology

`No examples provided`

---
## TypedFunction\<[TimedPolicy](#TimedPolicy),[Double](#Double)\>
A timed policy

`No examples provided`

---
## TypedFunction\<[TimedPolicy](#TimedPolicy),[String](#String)\>
A timed policy

`No examples provided`

---
## TypedFunction\<[Treaty](#Treaty),[Double](#Double)\>
A treaty between two alliances

`No examples provided`

---
## TypedFunction\<[Treaty](#Treaty),[String](#String)\>
A treaty between two alliances

`No examples provided`

---
## TypedFunction\<[TreatyType](#TreatyType),[Double](#Double)\>
A treaty type

`No examples provided`

---
## TypedFunction\<[TreatyType](#TreatyType),[String](#String)\>
A treaty type

`No examples provided`

---
## TypedFunction\<[UserWrapper](#UserWrapper),[Double](#Double)\>
A discord user

`No examples provided`

---
## TypedFunction\<[UserWrapper](#UserWrapper),[String](#String)\>
A discord user

`No examples provided`

---
## UUID
Universally Unique IDentifier

Examples:
- 8-4-4-4-12
---
## UUID\[Autoparse\]
`No description provided`

`No examples provided`

---
## User
A discord user mention, or if a nation name, id or url if they are registered

Examples:
- @user
- borg
---
## WarCostByDayMode
`No description provided`

Options:
- **COST**
- **LOOT**
- **ATTACK_TYPE**
---
## WarCostMode
The mode for calculating war costs

Options:
- **DEALT**
- **NET_DEALT**
- **PROFIT**
- **LOSSES**
- **NET_LOSSES**
---
## WarCostStat
A war attack statistic

Options:
- **WAR_VALUE**
- **LAND**
- **DEVASTATION**
- **CASH**
- **TECHNOLOGY**
- **PRODUCTION**
- **MINERALS**
- **URANIUM**
- **RARE_METALS**
- **FUEL**
- **POLITICAL_SUPPORT**
- **CRYPTO**
- **INFANTRY**
- **SUPPORT_EQUIPMENT**
- **LIGHT_TANKS**
- **MEDIUM_TANKS**
- **HEAVY_TANKS**
- **LIGHT_MECHS**
- **HEAVY_MECHS**
- **PRECURSOR_MECHS**
- **ARTILLERY**
- **MISSILE_LAUNCHERS**
- **FIGHTERS**
- **BOMBERS**
- **HELICOPTERS**
- **DRONES**
- **STEALTH_FIGHTERS**
- **STEALTH_BOMBERS**
- **DESTROYERS**
- **SUBMARINES**
- **CRUISERS**
- **BATTLESHIPS**
- **CARRIERS**
---
## WarStatus
A war status

Options:
- **ACTIVE**
- **DEFENDER_VICTORY**
- **ATTACKER_VICTORY**
- **PEACE**
- **DEFENDER_OFFERED_PEACE**
- **ATTACKER_OFFERED_PEACE**
- **EXPIRED**
---
## WarType
A war declaration type

Options:
- **ANNIHILATION_WAR**
- **CONQUEST_WAR**
- **NORMAL_WAR**
- **RAID_WAR**
---
## boolean
`No description provided`

Examples:
- true
- false
---
## double
A decimal number

Examples:
- 3.0
- 3*4.5-6/2
- 50.3m
---
## int
A whole number

Examples:
- 3
- 3*4-6/2
- 50.3m
---
## long
A whole number

Examples:
- 3
- 3*4-6/2
- 50.3k
---
## long\[Timediff\]
A time difference or unix timestamp which will resolve as a difference relative to the current date

Examples:
- 5d
- 1w10h3m25s
- timestamp:1682013943000
---
## long\[Timestamp\]
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

Examples:
- 5d
- 1w10h3m25s
- dd/MM/yyyy
- timestamp:1682013943000
---