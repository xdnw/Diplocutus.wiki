## Command Syntax

 - `<arg>` - A required parameter

 - `[arg]` - An optional parameter

 - `<arg1|arg2>` - Multiple parameters options

 - `<arg=value>` - Default or suggested value

 - `[-f flag]` - A optional command argument flag


## Example discord usage

For `who <nations> [-l list]`

Slash: `/who nations:Rose list:True`

Message: `$who Rose -l`

---

# Commands

---


## /admin command format_for_nations
Format a command for each nation, and run it as yourself

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<command>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /admin importEmoji
Import all emojis from another guild

**Arguments:**

`<guild>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /admin msgInfo
View a list of reactions on a message sent by or mentioning the bot

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`[-i useIds]` - [boolean](arguments#boolean)
List the ids of users who reacted

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /admin sync syncNations
`No description provided`

`This command has no arguments`


**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /admin sync warrooms
Sync and debug war rooms

**Arguments:**

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /alerts audit optout
Toggle your opt out of audit alerts

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /alerts bank min_value
Set the required transfer market value required for automatic bank alerts
Defaults to $100m, minimum value of 100m

**Arguments:**

`<requiredValue>` - [double](arguments#double)
Require the bank transfer to be worth this much
Resources are valued at weekly market average prices
(A decimal number)

**Permission:**
- [IsAlliance](permissions#isalliance)

---

## /alerts beige beigeAlert
Set a reminder for when a nation leaves beige or VM

**Arguments:**

`<targets>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s allowOutOfScore]` - [boolean](arguments#boolean)
Allow targets this much ns below your score range

**Permission:**
- [Whitelist](permissions#whitelist)
- [IsAlliance](permissions#isalliance)
- [Role(PROTECTION_ALERT)](permissions#role)

---

## /alerts beige beigeAlertMode
Set the types of nations to receive automatic beige alerts for

**Arguments:**

`<mode>` - [ProtectionAlertMode](arguments#protectionalertmode)
A mode for receiving alerts when a nation leaves beige

**Permission:**
- [Whitelist](permissions#whitelist)
- [Role(PROTECTION_ALERT/PROTECTION_ALERT_OPT_OUT, any)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /alerts beige beigeAlertOptOut
Opt out of beige alerts

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /alerts beige beigeAlertRequiredLoot
Set the required amount of loot for automatic beige alerts
Defaults to $15m

**Arguments:**

`<requiredLoot>` - [double](arguments#double)
Require the target to have at least this much estimated loot
Resources are valued at weekly market average prices
(A decimal number)

**Permission:**
- [Whitelist](permissions#whitelist)

---

## /alerts beige beigeAlertRequiredStatus
Only get the automatic beige alerts if you have the online status on discord
Note: You will still receive alerts for targets you have subscribed to via `!alerts beige beigereminders`

**Arguments:**

`<status>` - [BeigeAlertRequiredStatus](arguments#beigealertrequiredstatus)
A discord status for receiving alerts when a nation leaves beige

**Permission:**
- [Whitelist](permissions#whitelist)
- [IsAlliance](permissions#isalliance)

---

## /alerts beige beigeReminders
List your current beige reminders

`This command has no arguments`


**Permission:**
- [Whitelist](permissions#whitelist)
- [IsAlliance](permissions#isalliance)

---

## /alerts beige removeBeigeReminder
`This command is public`

Remove your beige reminders

**Arguments:**

`<nationsToRemove>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

---

## /alerts beige setBeigeAlertScoreLeeway
Allow receiving automatic beige alerts a certain nation score below your current war range

**Arguments:**

`<scoreLeeway>` - [double](arguments#double)
A decimal number

**Permission:**
- [Whitelist](permissions#whitelist)
- [IsAlliance](permissions#isalliance)

---

## /alerts beige test_auto
View and test that the current automatic beige alert settings allow for notification

`This command has no arguments`


**Permission:**
- [Whitelist](permissions#whitelist)
- [Role(PROTECTION_ALERT/PROTECTION_ALERT_OPT_OUT, any)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /alerts enemy optout
`This command is public`

Toggle your opt out of enemy alerts

`This command has no arguments`


---

## /alerts login
`This command is public`

Get an alert on discord when a target logs in within the next 5 days
Useful if you want to know when they might defeat you in war or perform an attack

**Arguments:**

`<target>` - [DBNation](arguments#dbnation)
nation id, name or url
`[-w doNotRequireWar]` - [boolean](arguments#boolean)

---

## /alliance cost
`This command is public`

Get the value of nations including their cities, projects and units

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-u update]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## /alliance listAllianceMembers
List all in-game alliance members

**Arguments:**

`<page>` - [int](arguments#int)
A whole number

**Permission:**
- [IsAlliance](permissions#isalliance)

---

## /alliance stats attribute_ranking
`This command is public`

Rank alliances by an alliance attribute

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<attribute>` - [TypedFunction&lt;DBAlliance, Double&gt;](arguments#typedfunctiondballiance-double)
<https://github.com/xdnw/diplocutus/wiki/alliance_placeholders>
`[-r reverseOrder]` - [boolean](arguments#boolean)
`[-f uploadFile]` - [boolean](arguments#boolean)

---

## /alliance stats counterStats
`This command is public`

View the percent times an alliance counters in-game wars

**Arguments:**

`<alliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url

---

## /alliance stats metric_by_turn
`This command is public`

Graph the metric over time for a coalition

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<coalition>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)

---

## /alliance stats metrics_ab
`This command is public`

Graph an alliance metric over time for two coalitions

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<coalition1>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<coalition2>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)

---

## /alliance stats metrics_by_turn
`This command is public`

Compare the metric over time between multiple alliances

**Arguments:**

`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)

---

## /alliance stats ranking
`This command is public`

Rank alliances by a metric

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`[-r reverseOrder]` - [boolean](arguments#boolean)
`[-f uploadFile]` - [boolean](arguments#boolean)

---

## /alliance stats ranking_time
`This command is public`

Rank alliances by a metric over a specified time period

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<metric>` - [AllianceMetric](arguments#alliancemetric)
A Bot metric for alliances
`<timeStart>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<timeEnd>` - [long\[Timestamp\]](arguments#longtimestamp)
`[-r reverseOrder]` - [boolean](arguments#boolean)
`[-f uploadFile]` - [boolean](arguments#boolean)

---

## /alliance treaty list
`This command is public`

List the treaties of the provided alliances
Note: If you have the FORIEGN_AFFAIRS role you can view the pending treaties of your own alliance from its guild

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[treatyFilter]` - [Predicate&lt;Treaty&gt;](arguments#predicatetreaty)
A treaty between two alliances

---

## /announcement archive
Set the archive status of the bot's announcement

**Arguments:**

`<announcementId>` - [int](arguments#int)
A whole number
`[archive]` - [Boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/MILCOM/ADMIN/FOREIGN_AFFAIRS/ECON, any)](permissions#role)

---

## /announcement create
Send an announcement to multiple nations, with random variations for each receiver


**Arguments:**

`<sendTo>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<subject>` - [String](arguments#string)
The subject used for sending an in-game mail if a discord direct message fails
(A single line of text)
`<announcement>` - [String\[TextArea\]](arguments#stringtextarea)
The message you want to send
(A single line of text)
`<replacements>` - [String\[TextArea\]](arguments#stringtextarea)
Lines of replacement words or phrases, separated by `|` for each variation
Add multiple lines for each replacement you want
You can use \n for newline for discord slash commands
(A single line of text)
`[-c channel]` - [MessageChannel](arguments#messagechannel)
The channel to post the announcement to (must be same server)
(A discord channel name or mention)
`[-b bottomText]` - [String](arguments#string)
The text to post in the channel below the hidden announcement (e.g. mentions)
(A single line of text)
`[-v requiredVariation=0]` - [Integer](arguments#integer)
The required number of differences between each message
(A whole number)
`[-r requiredDepth=0]` - [Integer](arguments#integer)
The required depth of changes from the original message
(A whole number)
`[-s seed]` - [Long](arguments#long)
Variation seed. The same seed will produce the same variations, otherwise results are random
(A whole number)
`[-d sendDM]` - [boolean](arguments#boolean)
If messages are sent via discord direct message
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)
- [HasApi](permissions#hasapi)

---

## /announcement document
Create an embed to view a google document for multiple nations, with random variations for each receiver

**Arguments:**

`<original>` - [GoogleDoc](arguments#googledoc)
A google document id or url
`<sendTo>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<replacements>` - [String\[TextArea\]](arguments#stringtextarea)
Lines of replacement words or phrases, separated by `|` for each variation
Add multiple lines for each replacement you want
(A single line of text)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /announcement find
Find the announcement closest matching a message

**Arguments:**

`<announcementId>` - [int](arguments#int)
A whole number
`<message>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /announcement find_invite
Find the announcement for the closest matching invite

**Arguments:**

`<invite>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /announcement invite
Create, send and record unique invites to a set of nations
The invite can be sent via discord direct message, mail, viewed from an embed, or command
If `allowCreation` is not enabled, only a single invite will be created per nation; invites may expire and no new invites are permitted.

**Arguments:**

`<message>` - [String](arguments#string)
A single line of text
`<inviteTo>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>
`[sendTo]` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-e expire]` - [Long\[Timediff\]](arguments#longtimediff)
A time difference or unix timestamp which will resolve as a difference relative to the current date
`[-u maxUsesEach]` - [Integer](arguments#integer)
A whole number
`[-d sendDM]` - [boolean](arguments#boolean)
Send the invite via discord direct message
`[-c allowCreation]` - [boolean](arguments#boolean)
Allow creating an invite when any nation matches `sendTo`, when they don't already have an invite, or theirs has expired
Invites can be created by using viewing the announcement embed or running the announcement view command
Defaults to false
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /announcement ocr
`This command is public`

Get the text from a discord image
It is recommended to crop the image first

**Arguments:**

`<discordImageUrl>` - [String](arguments#string)
A single line of text

---

## /announcement read
Mark an announcement by the bot as read/unread

**Arguments:**

`<ann_id>` - [int](arguments#int)
A whole number
`[markRead]` - [Boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /announcement view
View an announcement you have access to

**Arguments:**

`<ann_id>` - [int](arguments#int)
A whole number
`[-d document]` - [boolean](arguments#boolean)
`[-n nation]` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /announcement watermark
`This command is public`

Add a watermark to a discord image
Use \n to add a new line
Default color will be light gray if image is dark and dark gray if image is light
Set `repeat: True` to repeat the watermark down the entire image

**Arguments:**

`<imageUrl>` - [String](arguments#string)
A single line of text
`<watermarkText>` - [String](arguments#string)
`[color]` - [Color](arguments#color)
A color name or hex code
`[opacity=0.05]` - [double](arguments#double)
A decimal number
`[font=Arial]` - [Font](arguments#font)
A font name
`[-r repeat]` - [boolean](arguments#boolean)

---

## /audit run
Generate an audit report of a list of nations

**Arguments:**

`<nationList>` - [NationList](arguments#nationlist)
Nations to audit
(A comma separated list of nations, alliances and filters)
`[audits]` - [Set&lt;AuditType&gt;](arguments#setaudittype)
Only perform these audits (default: all)
(A comma separated list of audit types)
`[-u pingUser]` - [boolean](arguments#boolean)
Ping the user on discord with their audit
`[-c postInInterviewChannels]` - [boolean](arguments#boolean)
Post the audit in the interview channels (if exists)
`[-s skipUpdate]` - [boolean](arguments#boolean)
Skip updating nation info from the game

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /audit sheet
Run audits on member nations and generate a google sheet of the results

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations to audit
Must be in your alliance
(A comma separated list of nations, alliances and filters)
`[-i includeAudits]` - [Set&lt;AuditType&gt;](arguments#setaudittype)
The audits to include in the sheet
Defaults to all audits
(A comma separated list of audit types)
`[-e excludeAudits]` - [Set&lt;AuditType&gt;](arguments#setaudittype)
The audits to exclude from the sheet
Defaults to none
(A comma separated list of audit types)
`[-u forceUpdate]` - [boolean](arguments#boolean)
Update nation information before running the audit
Otherwise the audit will be run on the last fetched info
`[-v verbose]` - [boolean](arguments#boolean)
Include full descriptions in the audit sheet results
Otherwise only raw data will be included
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [IsAlliance](permissions#isalliance)
- [Role(INTERNAL_AFFAIRS_STAFF/MENTOR/INTERVIEWER, any)](permissions#role)

---

## /building cost
`This command is public`

`No description provided`

**Arguments:**

`<building>` - [Building](arguments#building)
A city building type
`<start_amount>` - [int](arguments#int)
A whole number
`<end_amount>` - [int](arguments#int)
`[total_slots]` - [Integer](arguments#integer)
`[nation]` - [DBNation](arguments#dbnation)
nation id, name or url
`[buildingCostReduction]` - [Double](arguments#double)
A decimal number
`[-u force_update]` - [boolean](arguments#boolean)

---

## /building cost_bulk
`This command is public`

`No description provided`

**Arguments:**

`<buildTo>` - [Map&lt;Building, Integer&gt;](arguments#mapbuilding-integer)
A comma separated list of buildings and their amounts
`[total_slots]` - [Integer](arguments#integer)
A whole number
`[nation]` - [DBNation](arguments#dbnation)
nation id, name or url
`[buildingCostReduction]` - [Double](arguments#double)
A decimal number
`[-u force_update]` - [boolean](arguments#boolean)

---

## /building costs
`This command is public`

`No description provided`

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`[buildingCostReduction]` - [Double](arguments#double)
A decimal number
`[-u force_update]` - [boolean](arguments#boolean)

---

## /channel channelMembers
List members who can see a discord channel

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS/ADMIN, any)](permissions#role)

---

## /channel close current
Close a war room, interview or embassy discord channel

**Arguments:**

`[-f forceDelete]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/MILCOM/ECON/ECON_STAFF, any)](permissions#role)

---

## /channel close inactive
Close inactive channels in a category

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention
`<age>` - [long\[Timediff\]](arguments#longtimediff)
Close channels older than age
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/INTERNAL_AFFAIRS/ECON_STAFF/ECON/MILCOM/MILCOM_NO_PINGS/FOREIGN_AFFAIRS/FOREIGN_AFFAIRS_STAFF, any)](permissions#role)

---

## /channel count
list channels

`This command has no arguments`


**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /channel create
`This command is public`

Create a channel with name in a specified category and ping the specified roles upon creation.

**Arguments:**

`<channelName>` - [String](arguments#string)
A single line of text
`<category>` - [Category](arguments#category)
A discord category name or mention
`[copypasta]` - [String](arguments#string)
`[-i addInternalAffairsRole]` - [boolean](arguments#boolean)
`[-m addMilcom]` - [boolean](arguments#boolean)
`[-f addForeignAffairs]` - [boolean](arguments#boolean)
`[-e addEcon]` - [boolean](arguments#boolean)
`[-p pingRoles]` - [boolean](arguments#boolean)
`[-a pingAuthor]` - [boolean](arguments#boolean)

---

## /channel delete current
Delete a discord channel

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /channel delete inactive
Purge a category's channels older than the time specified

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention
`<cutoff>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /channel memberChannels
List discord channels a member has access to

**Arguments:**

`<member>` - [Member](arguments#member)
A discord user mention, or if a nation name, id or url if they are registered

**Permission:**
- [Role(INTERNAL_AFFAIRS/ADMIN, any)](permissions#role)

---

## /channel members
List all guild channels and what members have access to each

`This command has no arguments`


**Permission:**
- [Role(ADMIN, any)](permissions#role)

---

## /channel move Down
Move a discord channel down 1 position

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /channel move Up
Move a discord channel up 1 position

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /channel open
Move an interview channel from the `interview-archive` category

**Arguments:**

`[category]` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /channel permissions
Modify the permissions for a list of nations in a channel.

**Arguments:**

`<channel>` - [TextChannel](arguments#textchannel)
A discord guild channel name or mention
`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<permission>` - [Permission](arguments#permission)
A discord role permission
`[-n negate]` - [boolean](arguments#boolean)
Negate the permission
`[-r removeOthers]` - [boolean](arguments#boolean)
Remove the permission from all other users
`[-l listChanges]` - [boolean](arguments#boolean)
Log the changes to user permissions that are made
`[-p pingAddedUsers]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /channel rename bulk
Bulk rename channels using a google sheet or AI generated emojis
The sheet expects columns `id`, `name` and optionally `description`
If you do not provide a sheet, emojis and descriptions will be generated from the channel names

**Arguments:**

`[sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-e excludeCategories]` - [Set&lt;Category&gt;](arguments#setcategory)
A comma separated list of discord categories
`[-c includeCategories]` - [Set&lt;Category&gt;](arguments#setcategory)
`[-f force]` - [boolean](arguments#boolean)
`[-j popCultureQuotes]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /channel setCategory
Set the category for a discord channel

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /channel sort category_filter
Sort the channels in a set of categories into new categories based on the category name
The channels must be in the form `{nation}-{nation_id}`
Receiving categories must resolve to a nation filter: <https://github.com/xdnw/diplocutus/wiki/Nation_placeholders>
Set a category prefix to only send channels to categories starting with a specific word (e.g. `interview-`)
Set a filter to only sort channels for those nations

**Arguments:**

`<from>` - [Set&lt;Category&gt;](arguments#setcategory)
Categories to sort from
(A comma separated list of discord categories)
`<categoryPrefix>` - [String](arguments#string)
Category prefix to sort channels into
(A single line of text)
`[filter]` - [NationFilter](arguments#nationfilter)
Optional filter to only sort channels for those nations
(A comma separated list of filters (can include nations and alliances))
`[-w warn_on_filter_fail]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## /channel sort sheet
Sort the channels in a set of categories into new categories based on a spreadsheet
The channels must be in the form `{nation}-{nation_id}`
The sheet must have columns: (`nation` or `leader`) and `category`
Set a filter to only sort channels for those nations

**Arguments:**

`<from>` - [Set&lt;Category&gt;](arguments#setcategory)
Categories to sort from
(A comma separated list of discord categories)
`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[filter]` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)
`[-w warn_on_filter_fail]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat conversion delete
Delete a conversion task for a google document to a chat dataset

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat conversion list
Show the documents currently converting to a dataset
Datasets are a list of information that can be used to generate chat responses

**Arguments:**

`[-r showRoot]` - [boolean](arguments#boolean)
`[-a showOtherGuilds]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat conversion pause
Pause conversion for a google document to a chat dataset
Conversion can be resumed later

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat conversion resume
Resume conversion for a google document to a chat dataset

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /chat dataset delete
Delete your custom datasets.
Default datasets cannot be deleted, and if a custom dataset is deleted, tasks will fall back to using the base datasets.

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat dataset import_sheet
Save Google spreadsheet contents to a named embedding dataset.
Requires two columns labeled "fact" or "question" and "answer" for vectors.
Search finds nearest fact, or searches questions and returns corresponding answers if two columns.

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`<document_name>` - [String](arguments#string)
A single line of text
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat dataset list
This command provides a list of accessible embedding datasets used for prompting GPT.
Embedding datasets consist of vectors representing text strings, allowing for comparison between different strings.
See: <https://github.com/xdnw/diplocutus/wiki>
To view a specific dataset see: /chat embedding view

**Arguments:**

`[-r listRoot]` - [boolean](arguments#boolean)

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /chat dataset select
`This command is public`

Set the data sources you want to use to generate natural language responses for chat queries

**Arguments:**

`<excludeTypes>` - [Set&lt;EmbeddingType&gt;](arguments#setembeddingtype)
A comma separated list of embedding types
`[-w includeWikiCategories]` - [Set&lt;String&gt;\[WikiCategory\]](arguments#setstringwikicategory)
A comma separated list of wiki categories
`[-n excludeWikiCategories]` - [Set&lt;String&gt;\[WikiCategory\]](arguments#setstringwikicategory)
`[-e excludeSources]` - [Set&lt;EmbeddingSource&gt;](arguments#setembeddingsource)
A comma separated list of data sets
`[-a addSources]` - [Set&lt;EmbeddingSource&gt;](arguments#setembeddingsource)

---

## /chat dataset view
Save Google spreadsheet contents to a named embedding dataset.
Requires two columns labeled "fact" or "question" and "answer" for vectors.
Search finds nearest fact, or searches questions and returns corresponding answers if two columns.

**Arguments:**

`<source>` - [EmbeddingSource](arguments#embeddingsource)
The name of an data set
`[-a getAnswers]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat providers configure
Customize options for a chat provider.
Defaults apply if not set.
Configurations for all new messages.
Refer to API docs for details: <https://platform.openai.com/docs/api-reference/chat/create>

**Arguments:**

`<provider>` - [GPTProvider](arguments#gptprovider)
`<options>` - [Map&lt;String, String&gt;](arguments#mapstring-string)

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /chat providers list
List available chat providers, and their information.
This includes status, rate limits, execution time, model, permissions, options.

`This command has no arguments`


**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /chat providers pause
Pause a chat provider.
Other providers will not be paused.
Halts document conversion using this provider.
Providers may be resumed.

**Arguments:**

`<provider>` - [GPTProvider](arguments#gptprovider)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat providers resume
Resume paused chat provider (i.e. manual/error).
Check provider status with list command.

**Arguments:**

`<provider>` - [GPTProvider](arguments#gptprovider)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /chat providers set
Configure chat provider types used for conversations.
Settings applies to all new messages.
Use provider list command to view types.

**Arguments:**

`<providerTypes>` - [Set&lt;ProviderType&gt;](arguments#setprovidertype)
A comma separated list of provider types

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /coalition add
Add alliances to an existing coalition
Note: Use `!coalition create` to use a nonstandard coalition

**Arguments:**

`<alliances>` - [Set&lt;NationOrAllianceOrGuild&gt;](arguments#setnationorallianceorguild)
A comma separated list of nations, alliances and guild ids
`<coalitionName>` - [String\[GuildCoalition\]](arguments#stringguildcoalition)
A name for a default or custom Bot coalition

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /coalition create
Create a new coalition with the provided alliances

**Arguments:**

`<alliances>` - [Set&lt;NationOrAllianceOrGuild&gt;](arguments#setnationorallianceorguild)
A comma separated list of nations, alliances and guild ids
`<coalitionName>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(FOREIGN_AFFAIRS)](permissions#role)

---

## /coalition delete
Delete an entire coalition

**Arguments:**

`<coalitionName>` - [String\[GuildCoalition\]](arguments#stringguildcoalition)
A name for a default or custom Bot coalition

**Permission:**
- [Role(FOREIGN_AFFAIRS)](permissions#role)

---

## /coalition generate
Generate a named coalition by the treaty web of an alliance

**Arguments:**

`<coalition>` - [String](arguments#string)
A single line of text
`<rootAlliance>` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`[topX=80]` - [int](arguments#int)
Include only the top alliances
(A whole number)

**Permission:**
- [Role(FOREIGN_AFFAIRS)](permissions#role)

---

## /coalition list
List the bot coalitions

**Arguments:**

`[filter]` - [String](arguments#string)
Only list alliances or guilds containing this filter
(A single line of text)
`[-i listIds]` - [boolean](arguments#boolean)
List the alliance and guild ids instead of names
`[-d ignoreDeleted]` - [boolean](arguments#boolean)
Ignore deleted alliances

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /coalition remove
Remove alliances to a coalition
Note: Use `!coalition delete` to delete an entire coalition

**Arguments:**

`<alliances>` - [Set&lt;NationOrAllianceOrGuild&gt;](arguments#setnationorallianceorguild)
A comma separated list of nations, alliances and guild ids
`<coalitionName>` - [String\[GuildCoalition\]](arguments#stringguildcoalition)
A name for a default or custom Bot coalition

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /coalition sheet
Generate a sheet of this guild's coalitions

**Arguments:**

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(FOREIGN_AFFAIRS)](permissions#role)

---

## /conflict alliance add
Add a set of alliances to a conflict
This does NOT update conflict stats

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`[-col1 isCoalition1]` - [boolean](arguments#boolean)
`[-col2 isCoalition2]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict alliance remove
Remove a set of alliances from a conflict
This does NOT update conflict stats

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict create
Manually create an ongoing conflict between two coalitions
Use `-1` for end date to specify no end date


**Arguments:**

`<category>` - [ConflictCategory](arguments#conflictcategory)
The category for a conflict
`<coalition1>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<coalition2>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<end>` - [long\[Timestamp\]](arguments#longtimestamp)
`[-n conflictName]` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict create_temp
Create a temporary conflict between two coalitions
Conflict is not auto updated

**Arguments:**

`<col1>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances
`<col2>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
`<start>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[end]` - [Long\[Timestamp\]](arguments#longtimestamp)
`[-g includeGraphs]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /conflict delete
Delete a conflict from the database
Does not push changes to the website

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit casus_belli
Sets the wiki page for a conflict

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<casus_belli>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit category
Sets the wiki page for a conflict

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<category>` - [ConflictCategory](arguments#conflictcategory)
The category for a conflict

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit end
Set the end date for a conflict
Use a value of `-1` to specify no end date
This does not push the data to the site

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-a alliance]` - [DBAlliance](arguments#dballiance)
Only set the end date for a single alliance
(An alliance name id or url)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit rename
Set the name of a conflict, or the name of a conflict's coalition

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<name>` - [String](arguments#string)
A single line of text
`[-col1 isCoalition1]` - [boolean](arguments#boolean)
`[-col2 isCoalition2]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit start
Set the start date for a conflict
Use a value of `-1` to specify no start date (if prividing an alliance)
This does not push the data to the site

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-a alliance]` - [DBAlliance](arguments#dballiance)
An alliance name id or url

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit status
Sets the wiki page for a conflict

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<status>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict edit wiki
Sets the wiki page for a conflict

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<url>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict featured add_rule
Configure the guilds and conflict ids that will be featured by this guild
By default all conflicts are featured
Specify either a set of conflicts, or a guild to feature all conflicts from that guild

**Arguments:**

`[conflicts]` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions
`[guild]` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict featured list_rules
List the ruleset for which conflicts are featured by this guild (if any are set)
This consists of a list of either guilds that created the conflict, or individual conflicts

`This command has no arguments`


**Permission:**
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict featured remove_rule
Configure the guilds and conflict ids that will be featured by this guild
By default all conflicts are featured
Specify either a set of conflicts, or a guild to feature all conflicts from that guild

**Arguments:**

`[conflicts]` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions
`[guild]` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict info
`This command is public`

View a conflict's configured information

**Arguments:**

`<conflict>` - [Conflict](arguments#conflict)
The name of a stored conflict between two coalitions
`<showParticipants>` - [boolean](arguments#boolean)
`[-d hideDeleted]` - [boolean](arguments#boolean)
`[-i showIds]` - [boolean](arguments#boolean)

---

## /conflict list
`This command is public`

Get a list of the conflicts in the database

**Arguments:**

`[-i includeInactive]` - [boolean](arguments#boolean)

---

## /conflict purge featured
Purge permenent conflicts that aren't in the database

**Arguments:**

`[olderThan]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict purge user_generated
Purge permenent conflicts on the website that aren't in the database

**Arguments:**

`<olderThan>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync recalculate_graphs
Recalculate the graph data for a set of conflicts
This does not push the data to the site

**Arguments:**

`<conflicts>` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync recalculate_tables
Recalculate the table data for a set of conflicts
This does not push the data to the site

**Arguments:**

`<conflicts>` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /conflict sync website
Pushes conflict data to the AWS bucket for the website

**Arguments:**

`[conflicts]` - [Set&lt;Conflict&gt;](arguments#setconflict)
The name of a stored conflict between two coalitions
`[-w reinitialize_wars]` - [boolean](arguments#boolean)
`[-g reinitialize_graphs]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)
- [Coalition(MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`)](permissions#coalition)

---

## /copyPasta
Save or paste a stored message

**Arguments:**

`[key]` - [String](arguments#string)
What to name the saved message
(A single line of text)
`[message]` - [String\[TextArea\]](arguments#stringtextarea)
A single line of text
`[requiredRolesAny]` - [Set&lt;Role&gt;](arguments#setrole)
Require roles to paste the message
(A comma separated list of discord role names or mentions)
`[-n formatNation]` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /credentials addApiKey
`This command is public`

Set your api and bot key for the bot
Your API key can be found on the account page: <https://diplomacyandstrife.com/account/>

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<apiKey>` - [String](arguments#string)
A single line of text

---

## /credentials login
`This command is public`

Login to allow the bot to run scripts through your account
(Avoid using this if possible)

**Arguments:**

`<username>` - [String](arguments#string)
Your username (i.e. email) for Diplomacy and Strife
(A single line of text)
`<password>` - [String](arguments#string)
A single line of text

---

## /credentials logout
`This command is public`

Remove your login details from the bot

`This command has no arguments`


---

## /deposits add
Add or subtract from a nation, alliance, guild or tax bracket's account balance
note: Mutated alliance deposits are only valid if your server is a bank/offshore
Use `#expire=30d` to have the amount expire after X days

**Arguments:**

`<accounts>` - [Set&lt;NationOrAllianceOrGuild&gt;](arguments#setnationorallianceorguild)
A comma separated list of nations, alliances and guild ids
`<amount>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts
`<note>` - [String](arguments#string)
A single line of text
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits addSheet
Add account balance using a google sheet of nation's and resource amounts
The google sheet must have a column for nation (name, id or url) and a column named for each in-game resource

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`<note>` - [String](arguments#string)
The transaction note to use
(A single line of text)
`[-f force]` - [boolean](arguments#boolean)
`[-n negative]` - [boolean](arguments#boolean)
Subtract the amounts instead of add

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits check
Displays the account balance for a nation, alliance or guild
Balance info includes deposits, loans, grants, taxes and escrow

**Arguments:**

`<nationOrAllianceOrGuild>` - [NationOrAllianceOrGuild](arguments#nationorallianceorguild)
Account to check holdings for
(A nation or alliance name, url or id, or a guild id)
`[-a offshores]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
The alliances to check transfers from
Otherwise the guild configured ones will be used
(A comma separated list of alliances)
`[-c timeCutoff]` - [Long\[Timestamp\]](arguments#longtimestamp)
Only include transfers after this time
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-o ignoreInternalOffsets]` - [boolean](arguments#boolean)
Do NOT include manual offsets in account balance
`[-t showCategories]` - [Boolean](arguments#boolean)
Show separate sections for taxes and deposits
`[-d replyInDMs]` - [boolean](arguments#boolean)
`[-e includeExpired]` - [boolean](arguments#boolean)
Include expired transfers
`[-i includeIgnored]` - [boolean](arguments#boolean)
Include transfers marked as ignore
`[-z allowCheckDeleted]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /deposits flows
Check the flow for a specific transaction note, showing the net by internal addbalance, withdrawals, and deposits

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<note>` - [DepositType](arguments#deposittype)
A note to use for a bank transfer

**Permission:**
- [Role(ECON_STAFF)](permissions#role)

---

## /deposits interest
Add or subtract interest to a nation's balance based on their current balance

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<interestPositivePercent>` - [double](arguments#double)
A percent (out of 100) to apply to POSITIVE resources counts in their account balance
(A decimal number)
`<interestNegativePercent>` - [double](arguments#double)
A percent (out of 100) to apply to NEGATIVE resources counts in their account balance
(A decimal number)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits reset
Resets a nations deposits to net zero (of the specific note categories)

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
__Reset Options:__
> `[-g ignoreGrants]` - [boolean](arguments#boolean)
> Do NOT reset grants
> `[-l ignoreLoans]` - [boolean](arguments#boolean)
> Do NOT reset loans
> `[-t ignoreTaxes]` - [boolean](arguments#boolean)
> Do NOT reset taxes
> `[-d ignoreBankDeposits]` - [boolean](arguments#boolean)
> Do NOT reset deposits

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits sheet
Get a sheet with member nations and their deposits
Each nation's safekeep should match the total balance given by deposits commandAdd `-b` to 
Add `-o` to not include any manual deposit offsets
Add `-d` to not include deposits
Add `-t` to not include taxes
Add `-l` to not include loans
Add `-g` to not include grants
Add `-p` to include past depositors
Add `-f` to force an update

**Arguments:**

`[nations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[offshores]` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
The alliances to track transfers from
(A comma separated list of alliances)
`[-o ignoreOffsets]` - [boolean](arguments#boolean)
Do NOT include any manual deposit offsets
`[-ex includeExpired]` - [boolean](arguments#boolean)
Include ALL #expire and #decay transfers
`[-i includeIgnored]` - [boolean](arguments#boolean)
Include #ignore transfers
`[-t noTaxes]` - [boolean](arguments#boolean)
Do NOT include taxes
`[-l noLoans]` - [boolean](arguments#boolean)
Do NOT include loans
`[-g noGrants]` - [boolean](arguments#boolean)
Do NOT include grants
`[-d noDeposits]` - [boolean](arguments#boolean)
Do NOT include deposits
`[-p includePastDepositors]` - [Set&lt;Integer&gt;](arguments#setinteger)
Include past depositors
`[-n useFlowNote]` - [DepositType](arguments#deposittype)
Only show the flow for this note
i.e. To only see funds marked as #TRADE
This is for transfer flow breakdown internal, withdrawal, and deposit
(A note to use for a bank transfer)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits shift
Bulk shift resources in a nations holdings to another note category

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<from>` - [DepositType](arguments#deposittype)
The note to change FROM
(A note to use for a bank transfer)
`<to>` - [DepositType](arguments#deposittype)
The new note to use
(A note to use for a bank transfer)
`[expireTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
Make the funds expire
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[decayTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
Make the funds decay
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /deposits shiftFlow
Shift the transfer note notegory flows for a nation.
For adjusting whether amounts are internal, withdrawn or deposited.
Does not change overall or note balance unless it is shifted to `#ignore`

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`<noteFrom>` - [DepositType](arguments#deposittype)
A note to use for a bank transfer
`<flowType>` - [FlowType](arguments#flowtype)
Bank transaction flow type (internal, withdrawal, depost)
`<amount>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts
`[noteTo]` - [DepositType](arguments#deposittype)
`[-a alliance]` - [DBAlliance](arguments#dballiance)
An alliance name id or url
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON)](permissions#role)

---

## /development cost
`This command is public`

`No description provided`

**Arguments:**

`<buy_up_to>` - [double](arguments#double)
A decimal number
`[nation]` - [DBNation](arguments#dbnation)
nation id, name or url
`[current_dev]` - [Double](arguments#double)
`[current_land]` - [Double](arguments#double)
`[dev_cost_reduction]` - [Double](arguments#double)
`[-u force_update]` - [boolean](arguments#boolean)

---

## /embassy
`This command is public`

Create an embassy channel in the embassy category

**Arguments:**

`[nation=%user%]` - [DBNation](arguments#dbnation)
The nation to create an embassy for
(nation id, name or url)

---

## /embed add command
Add a button to a discord embed from this bot which runs a command

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<label>` - [String](arguments#string)
A single line of text
`<behavior>` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`<command>` - [ICommand](arguments#icommand)
A discord slash command reference for the bot
`[arguments]` - [String](arguments#string)
The arguments and values you want to submit to the command
Example: `myarg1:myvalue1 myarg2:myvalue2`
For placeholders: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
(A single line of text)
`[-c channel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed add modal
Add a modal button to a discord embed from this bot, which creates a prompt for a command

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<label>` - [String](arguments#string)
A single line of text
`<behavior>` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`<command>` - [ICommand](arguments#icommand)
A discord slash command reference for the bot
`<arguments>` - [String](arguments#string)
A comma separated list of the command arguments to prompt for
Arguments can be one of the named arguments for the command, or the name of any `{placeholder}` you have for `defaults`
(A single line of text)
`[defaults]` - [String](arguments#string)
The default arguments and values you want to submit to the command
Example: `myarg1:myvalue1 myarg2:myvalue2`
For placeholders: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
(A single line of text)
`[-c channel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed add raw
Add a button to a discord embed from this bot which runs a command
Supports legacy commands and user command syntax.
Unlike `embed add button`, this does not parse and validate command input.

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<label>` - [String](arguments#string)
A single line of text
`<behavior>` - [CommandBehavior](arguments#commandbehavior)
The behavior for a command button
`<command>` - [String](arguments#string)
`[-c channel]` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed commands
Generate a card which runs a command when users react to it.
Put commands inside "quotes".
Prefix a command with a #channel e.g. `"#channel !embedcommand"` to have the command output go there

Prefix the command with:`~!command` to remove the user's reaction upon use and keep the card
`_!command` to remove ALL reactions upon use and keep the card
`.!command` to keep the card upon use

Example:
`!embed 'Some Title' 'My First Embed' '~!fun say Hello {nation}' '!fun say "Goodbye {nation}"'`

**Arguments:**

`<title>` - [String](arguments#string)
A single line of text
`<body>` - [String](arguments#string)
`<commands>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
Multiple words or text separated by spaces
Use quotes for multi-word arguments

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed create
Create a simple embed with a title and description

**Arguments:**

`<title>` - [String](arguments#string)
A single line of text
`<description>` - [String](arguments#string)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed description
Set the description of an embed from this bot
Use backslash n for newline and `{description}` to include the existing description

**Arguments:**

`<discMessage>` - [Message](arguments#message)
A discord message url
`<description>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed info
Show the title, description and commands for a bot embed

**Arguments:**

`<embedMessage>` - [Message](arguments#message)
A discord message url
`[copyToMessage]` - [Message](arguments#message)
Show commands to update`copyToMessage` with the info from the `embedMessage`
(A discord message url)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /embed remove button
Remove a button from an embed from this bot

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<labels>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
A comma separated list of button labels
(Multiple words or text separated by spaces
Use quotes for multi-word arguments)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed rename button
Remove a button from an embed from this bot

**Arguments:**

`<message>` - [Message](arguments#message)
A discord message url
`<label>` - [String](arguments#string)
A single line of text
`<rename_to>` - [String](arguments#string)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed title
Set the title of an embed from this bot

**Arguments:**

`<discMessage>` - [Message](arguments#message)
A discord message url
`<title>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /embed update
Update a bot embed

**Arguments:**

`[-r requiredRole]` - [Roles](arguments#roles)
A discord role name, mention or id
`[-c color]` - [Color](arguments#color)
A color name or hex code
`[-t title]` - [String](arguments#string)
A single line of text
`[-d desc]` - [String](arguments#string)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /fun borg
`This command is public`

We are the borg

**Arguments:**

`[msg]` - [String](arguments#string)
A single line of text

---

## /fun joke
`This command is public`

Get a random joke from the joke file

`This command has no arguments`


---

## /fun say
`This command is public`

Have the bot say the provided message, with placeholders replaced.

**Arguments:**

`<msg>` - [String\[TextArea\]](arguments#stringtextarea)
A single line of text

---

## /help argument
`This command is public`

`No description provided`

**Arguments:**

`<argument>` - [Parser](arguments#parser)
`[-s skipOptionalArgs]` - [boolean](arguments#boolean)

---

## /help command
`This command is public`

Show the description, usage information and permissions for a command

**Arguments:**

`<command>` - [ICommand](arguments#icommand)
A discord slash command reference for the bot

---

## /help find_argument
Locate a nation placeholder you are looking for.
Use keywords for relevant results, or ask a question.

**Arguments:**

`<search>` - [String](arguments#string)
A single line of text
`[instructions]` - [String](arguments#string)
`[-g useGPT]` - [boolean](arguments#boolean)
`[-n numResults]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /help find_command
Locate a command you are looking for.
Use keywords for relevant results, or ask a question.

**Arguments:**

`<search>` - [String](arguments#string)
A single line of text
`[instructions]` - [String](arguments#string)
`[-g useGPT]` - [boolean](arguments#boolean)
`[-n numResults]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /help find_nation_placeholder
Locate a nation placeholder you are looking for.
Use keywords for relevant results, or ask a question.

**Arguments:**

`<search>` - [String](arguments#string)
A single line of text
`[instructions]` - [String](arguments#string)
`[-g useGPT]` - [boolean](arguments#boolean)
`[-n numResults]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(AI_COMMAND_ACCESS)](permissions#role)

---

## /help find_setting
`This command is public`

Locate a setting you are looking for.
Use keywords for relevant results, or ask a question.

**Arguments:**

`<query>` - [String](arguments#string)
A single line of text
`[num_results=5]` - [int](arguments#int)
A whole number

---

## /help moderation_check
`This command is public`

`No description provided`

**Arguments:**

`<input>` - [String](arguments#string)
A single line of text

---

## /help nation_placeholder
`This command is public`

Show the description, usage information and permissions for a nation placeholder

**Arguments:**

`<command>` - [ParametricCallable\[NationAttributeCallable\]](arguments#parametriccallablenationattributecallable)
The name of a nation attribute
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>

---

## /help query
`This command is public`

`No description provided`

**Arguments:**

`<input>` - [String](arguments#string)
A single line of text

---

## /interview adRanking
Ranking of nations by how many advertisements they have registered (WIP)

**Arguments:**

`[-u uploadFile]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /interview channel auto_rename
Rename channels and set their topic (if empty) in a category to match the nation registered to the user added

**Arguments:**

`<categories>` - [Set&lt;Category&gt;](arguments#setcategory)
A comma separated list of discord categories
`[-m allow_non_members]` - [boolean](arguments#boolean)
`[-v allow_vm]` - [boolean](arguments#boolean)
`[-n list_missing]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## /interview create
`This command is public`

Create an interview channel

**Arguments:**

`[user=%user%]` - [User](arguments#user)
A discord user mention, or if a nation name, id or url if they are registered

---

## /interview iacat
Set the discord category for an interview channel

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview iachannels
List the interview channels, by category + activity

**Arguments:**

`<filter>` - [String](arguments#string)
A single line of text
`[time=1d]` - [long\[Timediff\]](arguments#longtimediff)
Highlight channels inactive for longer than the time specified
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview incentiveRanking
Ranking of nations by how many incentives they have received
Settings: `REWARD_MENTOR` and `REWARD_REFERRAL`

**Arguments:**

`<timestamp>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /interview interviewMessage
Send a message to the interview channels of the nations specified

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<message>` - [String](arguments#string)
A single line of text
`[-p pingMentee]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview listMentors
List mentors, grouped by their respective mentees

**Arguments:**

`[mentors=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[mentees=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
`[timediff=2w]` - [long\[Timediff\]](arguments#longtimediff)
Activity requirements for mentors
(A time difference or unix timestamp which will resolve as a difference relative to the current date)
`[-a includeAudit]` - [boolean](arguments#boolean)
Include an audit summary with the list
`[-u ignoreUnallocatedMembers]` - [boolean](arguments#boolean)
Do NOT list members without a mentor
`[-i listIdleMentors]` - [boolean](arguments#boolean)
List mentors without any active mentees

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview mentee
Assign yourself as someone's mentor

**Arguments:**

`<mentee>` - [DBNation](arguments#dbnation)
nation id, name or url
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## /interview mentor
Assign a mentor to a mentee

**Arguments:**

`<mentor>` - [DBNation](arguments#dbnation)
nation id, name or url
`<mentee>` - [DBNation](arguments#dbnation)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview mymentees
List mentees, grouped by their respective mentors

**Arguments:**

`[mentees=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[timediff=2w]` - [long\[Timediff\]](arguments#longtimediff)
Activity requirements for mentors
(A time difference or unix timestamp which will resolve as a difference relative to the current date)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview questions set
Set the interview message

**Arguments:**

`<message>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /interview questions view
View the interview message

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview recruitmentRankings
`This command is public`

Rank alliances by their new members over a timeframe

**Arguments:**

`<cutoff>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[topX=80]` - [int](arguments#int)
Top X alliances to show in the ranking
(A whole number)
`[-u uploadFile]` - [boolean](arguments#boolean)

---

## /interview setReferrer
Set yourself as the referrer for a user

**Arguments:**

`<user>` - [User](arguments#user)
A discord user mention, or if a nation name, id or url if they are registered

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF/INTERVIEWER/MENTOR, any)](permissions#role)

---

## /interview sortInterviews
Sort the interview channels to an audit category
An appropriate discord category must exist in the form: `interview-CATEGORY`
Allowed categories: `INACTIVE,ENTRY,RAIDS,BANK,SPIES,BUILD,COUNTERS,TEST,ARCHIVE`

**Arguments:**

`[sortCategorized=true]` - [boolean](arguments#boolean)
Sort channels already in a category

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview syncInterviews
Force an update of all interview channels and print the results

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF, any)](permissions#role)

---

## /interview unassignMentee
Unassign a mentee from all mentors

**Arguments:**

`<mentee>` - [DBNation](arguments#dbnation)
nation id, name or url

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF)](permissions#role)

---

## /invite
`This command is public`

Return the discord invite link for the bot

`This command has no arguments`


---

## /land cost
`This command is public`

Get cost of purchasing an amount of land

**Arguments:**

`<buy_up_to>` - [double](arguments#double)
A decimal number
`[nation]` - [DBNation](arguments#dbnation)
nation id, name or url
`[current_land]` - [Double](arguments#double)
`[land_cost_reduction]` - [Double](arguments#double)
`[-u force_update]` - [boolean](arguments#boolean)

---

## /me
`This command is public`

Get info about your own nation

**Arguments:**

`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## /message command
Bulk send the result of a bot command to a list of nations in your alliance
The command will run as each user
Nations which are not registered or lack permission to use a command will result in an error
It is recommended to review the output sheet before confirming and sending the results

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Nations to mail command results to
(A comma separated list of nations, alliances and filters)
`<subject>` - [String](arguments#string)
A single line of text
`<command>` - [String](arguments#string)
The locutus command to run
(A single line of text)
`<body>` - [String\[TextArea\]](arguments#stringtextarea)
Message to send along with the command result
(A single line of text)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-d sendDM]` - [boolean](arguments#boolean)
Send as a discord direct message

**Permission:**
- [Role(ADMIN)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /message sheet
Bulk send in-game mail from a google sheet
Columns: `nation`, `subject`, `body`
Other bulk mail commands forward to this command

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [HasApi](permissions#hasapi)
- [Role(ADMIN)](permissions#role)

---

## /message targets
Send spy or war blitz sheets to individual nations
Blitz Sheet Columns: `nation`, `attacker 1`, `attacker 2`, `attacker 3`

**Arguments:**

`[blitzSheet]` - [SpreadSheet](arguments#spreadsheet)
Url of the war blitz sheet to send
(A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)
`[spySheet]` - [SpreadSheet](arguments#spreadsheet)
Url of the spy sheet to send
(A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use)
`[allowedNations=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
What attacker nations to send to
(A comma separated list of nations, alliances and filters)
`[allowedEnemies]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
What defender nations to include (default: all)
(A comma separated list of nations, alliances and filters)
`[header=]` - [String](arguments#string)
Text to prepend to the target instructions being sent
(A single line of text)
`[-b hideDefaultBlurb]` - [boolean](arguments#boolean)
Hide the default blurb from the message
`[-f force]` - [boolean](arguments#boolean)
`[-l useLeader]` - [boolean](arguments#boolean)
Parse nation leader instead of nation name

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /modal create
`This command is public`

Create a discord modal for a bot command
This will make a popup prompting for the command arguments you specify and submit any defaults you provide
Note: This is intended to be used in conjuction with the card command

**Arguments:**

`<command>` - [ICommand](arguments#icommand)
A discord slash command reference for the bot
`<arguments>` - [String](arguments#string)
A comma separated list of the command arguments to prompt for
(A single line of text)
`[defaults]` - [String](arguments#string)
The default arguments and values you want to submit to the command
Example: `myarg1:myvalue1 myarg2:myvalue2`
(A single line of text)

---

## /nation departures
`This command is public`

List the alliance rank changes of a nation or alliance members

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](arguments#nationoralliance)
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id
`[time]` - [Long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[filter]` - [NationList](arguments#nationlist)
Only include these nations
(A comma separated list of nations, alliances and filters)
`[-a ignoreInactives]` - [boolean](arguments#boolean)
Ignore inactive nations (7 days)
`[-v ignoreVM]` - [boolean](arguments#boolean)
Ignore nations in vacation mode
`[-m ignoreMembers]` - [boolean](arguments#boolean)
Ignore nations currently a member of an alliance
`[-i listIds]` - [boolean](arguments#boolean)
Attach a list of all nation ids found
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

---

## /nation development
`No description provided`

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`[-u update]` - [boolean](arguments#boolean)
`[-n full_numbers]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /nation list buildings
Get a nations build

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`[-u update]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /nation list inactive
`This command is public`

Get the top inactive players

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[days=7]` - [int](arguments#int)
Required days inactive
(A whole number)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-v includeVacationMode]` - [boolean](arguments#boolean)
`[-p page]` - [int](arguments#int)
A whole number

---

## /nation list projects
`This command is public`

View the projects for a nation

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`[-u force_update]` - [boolean](arguments#boolean)

---

## /nation list tech
`This command is public`

View the technologies for a nation

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`[-u force_update]` - [boolean](arguments#boolean)

---

## /nation protectionTime
`This command is public`

Return amount of time a nation has protection for

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /nation reroll
`This command is public`

Check if a nation is a reroll and print their reroll date

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /nation revenue
`This command is public`

Get the revenue of nations or alliances
Equilibrium taxrate is where the value of raws consumed matches the value taxed

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## /nation score
`This command is public`

Calculate the score of various things. Each argument is option, and can go in any order

**Arguments:**

`[nation]` - [DBNation](arguments#dbnation)
nation id, name or url
`[EducationIndex]` - [Double](arguments#double)
A decimal number
`[PowerIndex]` - [Double](arguments#double)
`[EmploymentIndex]` - [Double](arguments#double)
`[TransportationIndex]` - [Double](arguments#double)
`[StabilityIndex]` - [Double](arguments#double)
`[CommerceIndex]` - [Double](arguments#double)
`[Development]` - [Double](arguments#double)
`[Land]` - [Double](arguments#double)
`[Devastation]` - [Double](arguments#double)
`[WarIndex]` - [Double](arguments#double)
`[TechIndex]` - [Double](arguments#double)
`[UnfilledJobsPenality]` - [Double](arguments#double)

---

## /nation sheet NationSheet
A sheet of nations stats with customizable columns
See <https://github.com/xdnw/diplocutus/wiki/nation_placeholders> for a list of placeholders

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<columns>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
A space separated list of columns to use in the sheet
Can include NationAttribute as placeholders in columns
All NationAttribute placeholders must be surrounded by {} e.g. {nation}
(Multiple words or text separated by spaces
Use quotes for multi-word arguments)
`[-t snapshotTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM/ECON/INTERNAL_AFFAIRS, any)](permissions#role)

---

## /nation stats ranking
`This command is public`

Rank nations by an attribute

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<attribute>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
`[-a groupByAlliance]` - [boolean](arguments#boolean)
`[-r reverseOrder]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-t total]` - [boolean](arguments#boolean)
Total value instead of average per nation

---

## /nation stockpile
View the resources in a nation or alliance

**Arguments:**

`<nationOrAlliance>` - [NationOrAlliance](arguments#nationoralliance)
A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

**Permission:**
- [Role(MEMBER)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /nation wars
`This command is public`

Show war info for a nation

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /nation who
`This command is public`

Get detailed information about a nation
Nation argument can be nation name, id, link, or discord tag
e.g. `!who @borg`

**Arguments:**

`<nationOrAlliances>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
The nations to get info about
(A comma separated list of nations and alliances)
`[sortBy]` - [NationAttributeDouble](arguments#nationattributedouble)
Sort any listed nations by this attribute
(A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>)
`[-l list]` - [boolean](arguments#boolean)
List the nations instead of just providing a summary
`[-a listAlliances]` - [boolean](arguments#boolean)
List the alliances of the provided nation
`[-r listRawUserIds]` - [boolean](arguments#boolean)
List the discord user ids of each nation
`[-m listMentions]` - [boolean](arguments#boolean)
List the discord user mentions of each nation
`[-i listInfo]` - [boolean](arguments#boolean)
List paginated info of each nation
`[-c listChannels]` - [boolean](arguments#boolean)
List all interview channels of each nation
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-p page]` - [Integer](arguments#integer)
A whole number

---

## /project cost
`This command is public`

`No description provided`

**Arguments:**

`<project>` - [Project](arguments#project)
A project name. Replace spaces with `_`. See: <https://diplomacy-strife.fandom.com/wiki/Projects>
`[nation]` - [DBNation](arguments#dbnation)
nation id, name or url
`[start_amount]` - [Integer](arguments#integer)
A whole number
`[end_amount]` - [Integer](arguments#integer)
`[development]` - [Double](arguments#double)
A decimal number
`[land]` - [Double](arguments#double)
`[projectCostReduction]` - [Double](arguments#double)
`[-u force_update]` - [boolean](arguments#boolean)

---

## /project sheet
Sheet of projects each nation has

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-t snapshotTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(ECON/INTERNAL_AFFAIRS, any)](permissions#role)

---

## /register
`This command is public`

Register your discord user with your Diplomacy and Strife nation.

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url
`[user]` - [User](arguments#user)
A discord user mention, or if a nation name, id or url if they are registered

---

## /report add
`This command is public`

Report a nation or user's game behavior to the bot for things such as fraud
Note: Submitting spam or maliciously false reports may result in being locked out of reporting commands

**Arguments:**

`<type>` - [ReportType](arguments#reporttype)
`<message>` - [String\[TextArea\]](arguments#stringtextarea)
Description of report
(A single line of text)
`[nation]` - [DBNation](arguments#dbnation)
Nation to report
(nation id, name or url)
`[discord_user_id]` - [Long](arguments#long)
Discord user to report
(A whole number)
`[-i imageEvidenceUrl]` - [String](arguments#string)
Image evidence of report
(A single line of text)
`[-m news_post]` - [String](arguments#string)
Link to relevant news post
(A single line of text)
`[-u updateReport]` - [Report](arguments#report)
`[-f force]` - [boolean](arguments#boolean)

---

## /report analyze
`This command is public`

Show an analysis of a nation's risk factors including: Reports, loans, discord & game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /report comment add
`This command is public`

Add a short comment to a report

**Arguments:**

`<report>` - [Report](arguments#report)
`<comment>` - [String](arguments#string)
A single line of text
`[-f force]` - [boolean](arguments#boolean)

---

## /report comment delete
`This command is public`

Remove a comment on a report

**Arguments:**

`<report>` - [Report\[ReportPerms\]](arguments#reportreportperms)
`[nationCommenting]` - [DBNation](arguments#dbnation)
nation id, name or url
`[-f force]` - [boolean](arguments#boolean)

---

## /report remove
`This command is public`

Remove a report of a nation or user

**Arguments:**

`<report>` - [Report\[ReportPerms\]](arguments#reportreportperms)
`[-f force]` - [boolean](arguments#boolean)

---

## /report search
`This command is public`

List all reports about or submitted by a nation or user

**Arguments:**

`[-n nationIdReported]` - [Integer](arguments#integer)
A whole number
`[-d userIdReported]` - [Long](arguments#long)
`[-i reportingNation]` - [Integer](arguments#integer)
`[-u reportingUser]` - [Long](arguments#long)

---

## /report sheet generate
Generate a sheet of all the community reports for players

**Arguments:**

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(INTERNAL_AFFAIRS/INTERNAL_AFFAIRS_STAFF/ECON_STAFF, any)](permissions#role)

---

## /report show
`This command is public`

View a report and its comments

**Arguments:**

`<report>` - [Report](arguments#report)

---

## /role addRoleToAllMembers
Add a discord role to all users in a server

**Arguments:**

`<role>` - [Role](arguments#role)
A discord role name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role autoassign
Add or remove the configured auto roles to all users in this discord guild

**Arguments:**

`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /role autorole
`This command is public`

Give the configured bot auto roles to a user on discord

**Arguments:**

`<member>` - [Member](arguments#member)
A discord user mention, or if a nation name, id or url if they are registered
`[-f force]` - [boolean](arguments#boolean)

---

## /role clearAllianceRoles
Clear the bot managed alliance roles on discord
UNUSED: `Alliance name roles which have no members`
ALLIANCE: `All alliance name roles`
DELETED_ALLIANCES: `Alliance name roles with no valid in-game alliance`
INACTIVE_ALLIANCES: `Alliance name roles with no active members`
NOT_ALLOW_LISTED: `Alliance name roles not in the allow list (defined by settings:`AUTOROLE_ALLIANCES,AUTOROLE_TOP_X` and coalition:`MASKED_ALLIANCES``
NON_MEMBERS: `Users who are not in the alliance in-game`
NON_ALLIES: `Users who are not in the alliance, or the `allies` / `offshore` coalition in-game`


**Arguments:**

`<type>` - [ClearRolesEnum](arguments#clearrolesenum)
What role types do you want to remove
(Types of users to clear roles of)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role clearNicks
Clear all nicknames on discord

**Arguments:**

`[undo]` - [Boolean](arguments#boolean)
Undo the last recent use of this command

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role hasRole
Lists the shared servers where a user has a role.

**Arguments:**

`<user>` - [User](arguments#user)
A discord user mention, or if a nation name, id or url if they are registered
`<role>` - [Roles](arguments#roles)
A discord role name, mention or id

**Permission:**
- [Role(INTERNAL_AFFAIRS)](permissions#role)

---

## /role mask
Add or remove a role from a set of members on discord

**Arguments:**

`<members>` - [Set&lt;Member&gt;](arguments#setmember)
A comma separated list of discord user mentions, or if a nation name, id or url if they are registered
`<role>` - [Role](arguments#role)
A discord role name or mention
`<value>` - [boolean](arguments#boolean)
`[-r toggleMaskFromOthers]` - [boolean](arguments#boolean)
If the role should be added or removed from all other members
If `value` is true, the role will be removed, else added

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role mask_sheet
Add or remove a role from a set of members on discord based on a spreadsheet
By default only roles will be added, specify `removeRoles` to remove roles from users not assigned the role in the sheet
Specify `listMissing` to list nations that are not assigned a role in the sheet
Columns:
- `nation`, `leader`, `user`, `member` (at least one)
- `role`, `role1`, `roleN` (multiple, or use comma separated values in one cell)

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-u removeRoles]` - [Set&lt;Role&gt;](arguments#setrole)
Remove these roles from users not assigned the role in the sheet
(A comma separated list of discord role names or mentions)
`[-ra removeAll]` - [boolean](arguments#boolean)
Remove all roles mentioned in the sheet
`[-ln listMissing]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
List nations that are not assigned a role in the sheet
(A comma separated list of nations, alliances and filters)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role optOut
`This command is public`

Opt out of war room relays and ia channel logging

**Arguments:**

`[optOut=true]` - [boolean](arguments#boolean)

---

## /role removeAssignableRole
Remove a role from adding/removing specified roles
(having manage roles perm on discord overrides this)

**Arguments:**

`<requireRole>` - [Role](arguments#role)
A discord role name or mention
`<assignableRoles>` - [Set&lt;Role&gt;](arguments#setrole)
A comma separated list of discord role names or mentions

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role setAlias
Set the discord roles the bot uses for command permissions

**Arguments:**

`[locutusRole]` - [Roles](arguments#roles)
A discord role name, mention or id
`[discordRole]` - [Role](arguments#role)
A discord role name or mention
`[alliance]` - [DBAlliance](arguments#dballiance)
If the role mapping is only for a specific alliance (WIP)
(An alliance name id or url)
`[-r removeRole]` - [boolean](arguments#boolean)
Remove the existing mapping instead of setting it

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /role unregister
Remove a discord role the bot uses for command permissions

**Arguments:**

`<locutusRole>` - [Roles](arguments#roles)
A discord role name, mention or id
`[alliance]` - [DBAlliance](arguments#dballiance)
Only remove a role mapping for this alliance
(An alliance name id or url)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /selection_alias add alliance
Add an alias for a selection of alliances

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add audittype
Add an alias for a selection of Audit Types

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<audit_types>` - [Set&lt;AuditType&gt;](arguments#setaudittype)
A comma separated list of audit types

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add building
Add an alias for a selection of Buildings

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<Buildings>` - [Set&lt;Building&gt;](arguments#setbuilding)
A comma separated list of building types

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add guild
Add an alias for a selection of guilds

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<guilds>` - [Set&lt;GuildDB&gt;](arguments#setguilddb)
A discord guild

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add guildsetting
Add an alias for a selection of guild settings

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<settings>` - [Set&lt;GuildSetting&gt;](arguments#setguildsetting)
A bot setting in a guild

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add militaryunit
Add an alias for a selection of Military Units

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<military_units>` - [Set&lt;MilitaryUnit&gt;](arguments#setmilitaryunit)
A comma separated list of military units

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add nation
Add an alias for a selection of Nations

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add nationlist
Add an alias for a selection of nationlists

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<nationlists>` - [Set&lt;NationList&gt;](arguments#setnationlist)
One or more groups of nations

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add nationoralliance
Add an alias for a selection of NationOrAlliances

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<nationoralliances>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add project
Add an alias for a selection of Projects

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<projects>` - [Set&lt;Project&gt;](arguments#setproject)
A comma separated list of nation projects

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add resourcetype
Add an alias for a selection of resources

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<resources>` - [Set&lt;ResourceType&gt;](arguments#setresourcetype)
A comma separated list of resource types

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add technology
Add an alias for a selection of technology

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<policies>` - [Set&lt;Technology&gt;](arguments#settechnology)
A Technology

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add timedpolicy
Add an alias for a selection of policy

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<policies>` - [Set&lt;TimedPolicy&gt;](arguments#settimedpolicy)
A timed policy

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add treaty
Add an alias for a selection of treaties

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<treaties>` - [Set&lt;Treaty&gt;](arguments#settreaty)
A treaty between two alliances

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add treatytype
Add an alias for a selection of Treaty Types

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<treaty_types>` - [Set&lt;TreatyType&gt;](arguments#settreatytype)
A treaty type

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add user
Add an alias for a selection of users

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<users>` - [Set&lt;UserWrapper&gt;](arguments#setuserwrapper)
A discord user

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias add war
Add an alias for a selection of wars

**Arguments:**

`<name>` - [String](arguments#string)
A single line of text
`<wars>` - [Set&lt;DBWar&gt;](arguments#setdbwar)
A war

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias list
`This command is public`

List selection aliases for this guild

**Arguments:**

`[type]` - [Class\[PlaceholderType\]](arguments#classplaceholdertype)
An entity type for a placeholder
Used for sheets or formatted messages

---

## /selection_alias remove
View a custom sheet

**Arguments:**

`<selection>` - [SelectionAlias](arguments#selectionalias)
A selection alias name that has been created in this guild
Used to reference a list of nations or other entities that can be used in commands and sheets
If the command supports it, you can specify a new selection alias inline e.g. `nation:*,#land>10`

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /selection_alias rename
Rename a selection alias

**Arguments:**

`<sheet>` - [SelectionAlias](arguments#selectionalias)
A selection alias name that has been created in this guild
Used to reference a list of nations or other entities that can be used in commands and sheets
If the command supports it, you can specify a new selection alias inline e.g. `nation:*,#land>10`
`<name>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /self add
`This command is public`

Add discord role to a user
See: `!self list`

**Arguments:**

`<member>` - [Member](arguments#member)
A discord user mention, or if a nation name, id or url if they are registered
`<addRole>` - [Role](arguments#role)
A discord role name or mention

---

## /self create
Allow a role to add/remove roles from users

**Arguments:**

`<requireRole>` - [Role](arguments#role)
Require this role in order to use the specified self roles
(A discord role name or mention)
`<assignableRoles>` - [Set&lt;Role&gt;](arguments#setrole)
A comma separated list of discord role names or mentions

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /self list
`This command is public`

List the self roles that you can assign yourself via the bot

`This command has no arguments`


---

## /self remove
Remove a role to a user
See: `!self list`

**Arguments:**

`<member>` - [Member](arguments#member)
A discord user mention, or if a nation name, id or url if they are registered
`<addRole>` - [Role](arguments#role)
A discord role name or mention

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/INTERNAL_AFFAIRS/ECON_STAFF/ECON/MILCOM/MILCOM_NO_PINGS/FOREIGN_AFFAIRS/FOREIGN_AFFAIRS_STAFF, any)](permissions#role)

---

## /settings delete
Delete an alliance or guild setting

**Arguments:**

`<key>` - [GuildSetting](arguments#guildsetting)
Bot guild settings

**Permission:**
- [Role(ADMIN/INTERNAL_AFFAIRS/ECON/MILCOM/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /settings info
Configure any alliance or guild settings

**Arguments:**

`[key]` - [GuildSetting](arguments#guildsetting)
The setting to change or view
(Bot guild settings)
`[value]` - [String\[TextArea\]](arguments#stringtextarea)
The value to set the setting to
(A single line of text)
`[-a listAll]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN/INTERNAL_AFFAIRS/ECON/MILCOM/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /settings sheets
View set or delete alliance or guild google sheets

`This command has no arguments`


**Permission:**
- [Role(ADMIN/INTERNAL_AFFAIRS/ECON/MILCOM/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /settings_artificial_intelligence ENABLE_GITHUB_COPILOT
Enable GitHub Copilot for generating AI text responses
See: <https://github.com/features/copilot>
This is an alternative to an open ai key

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_artificial_intelligence GPT_USAGE_LIMITS
gpt user and guild usage limits, by turn and day
Used to limit costs incurred from excessive usageUsage is only tracked per session, and is reset each time the bot restarts

**Arguments:**

`<userTurnLimit>` - [int](arguments#int)
A whole number
`<userDayLimit>` - [int](arguments#int)
`<guildTurnLimit>` - [int](arguments#int)
`<guildDayLimit>` - [int](arguments#int)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_artificial_intelligence register_openai_key
OpenAI model type
Used for chat responses and completion
Valid values: GPT_4, GPT_4_32K, GPT_3_5_TURBO, GPT_3_5_TURBO_16K, TEXT_DAVINCI_003, TEXT_DAVINCI_002, TEXT_DAVINCI_001, TEXT_CURIE_001, TEXT_BABBAGE_001, TEXT_ADA_001, DAVINCI, CURIE, BABBAGE, ADA, CODE_DAVINCI_002, CODE_DAVINCI_001, CODE_CUSHMAN_002, CODE_CUSHMAN_001, DAVINCI_CODEX, CUSHMAN_CODEX, TEXT_DAVINCI_EDIT_001, CODE_DAVINCI_EDIT_001, TEXT_EMBEDDING_ADA_002, TEXT_SIMILARITY_DAVINCI_001, TEXT_SIMILARITY_CURIE_001, TEXT_SIMILARITY_BABBAGE_001, TEXT_SIMILARITY_ADA_001, TEXT_SEARCH_DAVINCI_DOC_001, TEXT_SEARCH_CURIE_DOC_001, TEXT_SEARCH_BABBAGE_DOC_001, TEXT_SEARCH_ADA_DOC_001, CODE_SEARCH_BABBAGE_CODE_001, CODE_SEARCH_ADA_CODE_001

**Arguments:**

`<model>` - [ModelType](arguments#modeltype)
A GPT model name

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit DISABLED_MEMBER_AUDITS
A comma separated list of audit types to ignore:
{ INACTIVE }

**Arguments:**

`<audits>` - [Set&lt;AutoAuditType&gt;](arguments#setautoaudittype)
A comma separated list of auto audit types

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit MEMBER_AUDIT_ALERTS
The #channel to ping members about audits

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit MEMBER_LEAVE_ALERT_CHANNEL
The channel to receive alerts when a member leaves

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit REQUIRED_MMR
Set the required MMR based on nation criteria
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
Accepts a list of filters to the required MMR.
In the form:
```
#land<60000:30/15/15
*:60/30/30
```
Use `*` as the filter to match all nations.

**Arguments:**

`<mmrMap>` - [Map&lt;NationFilter, MMRMatcher&gt;](arguments#mapnationfilter-mmrmatcher)
A map of nation filters to MMR
Use X for any military building
All nation filters are supported (e.g. roles)
Priority is first to last (so put defaults at the bottom)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit WARCHEST_PER_INFRA
Amount of warchest to recommend per infra in form `{fuel=1.0}`

**Arguments:**

`<amount>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_audit addRequiredMMR
Set the required MMR based on nation criteria
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
Accepts a list of filters to the required MMR.
In the form:
```
#land<60000:30/15/15
*:60/30/30
```
Use `*` as the filter to match all nations.

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)
`<mmr>` - [MMRMatcher](arguments#mmrmatcher)
An string matching for a nation's military buildings (MMR)
In the form `505X` where `X` is any military building

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info ADDBALANCE_ALERT_CHANNEL
The #channel to receive alerts when there is a large tranfer in the game or a nation VMs with resources

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info DEPOSIT_ALERT_CHANNEL
The #channel to receive alerts when a nation makes a deposit (this will no longer reliably alert)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info DISPLAY_CONDENSED_DEPOSITS
Display deposits in a condensed format

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info DISPLAY_ITEMIZED_DEPOSITS
Whether members's deposits are displayed by default with a breakdown of each category (true/false)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info GRANT_REQUEST_ALERTS
The #channel to receive alerts for grant requests
`ECON` are pinged for grant requests
`/role setalias locutusrole: ECON discordrole: `

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info LOAN_REQUEST_ALERTS
The #channel to receive alerts for loan requests
`ECON` are pinged for loan requests
`/role setalias locutusrole: ECON discordrole: `

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_bank_info WITHDRAW_ALERT_CHANNEL
The #channel to receive alerts when a nation requests a transfer

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_default DELEGATE_SERVER
The guild to delegate unset settings to

**Arguments:**

`<guild>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_default registerAlliance
Your alliance id

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_default registerApiKey
API key found at the bottom of: <https://diplomacyandstrife.com/account/>
Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)
Needed for alliance functions and information access, such as calculating resource dispersal, sending mail
![Api Key Example](https://raw.githubusercontent.com/xdnw/Diplocutus/master/src/main/resources/img/apikey.png)

**Arguments:**

`<apiKeys>` - [List&lt;ApiKey&gt;](arguments#listapikey)
A list of api keys

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_default unregisterAlliance
Your alliance id

**Arguments:**

`<alliances>` - [Set&lt;DBAlliance&gt;](arguments#setdballiance)
A comma separated list of alliances

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs ALLIANCE_CREATE_ALERTS
The #channel to receive alerts for alliance creation

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs DO_NOT_RAID_TOP_X
The number of top alliances to include in the Do Not Raid (DNR) list
Members are not permitted to declare on members of these alliances or their direct allies
Results in the DNR will be excluded from commands, and will alert Foreign Affairs if violated
Defaults to `0`

**Arguments:**

`<topAllianceScore>` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs EMBASSY_CATEGORY
The name or id of the CATEGORY you would like embassy channels created in (for </embassy:1334801695330275341>)

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs FA_SERVER
The guild to defer coalitions to

**Arguments:**

`<guild>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_foreign_affairs TREATY_ALERTS
The #channel to receive alerts for treaty changes

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_game_alerts GAME_ALLIANCE_EXODUS_ALERTS
The #channel to receive alerts when multiple 5+ members leave an alliance
See also: </settings_game_alerts alliance_exodus_top_x:1334801695024091164>

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_game_alerts GAME_LEADER_CHANGE_ALERT
The #channel to receive alerts when a nation is promoted to leader in an alliance (top 80)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_interview ARCHIVE_CATEGORY
The name or id of the CATEGORY you would like </channel close current:1334801695435128833> to move channels to

**Arguments:**

`<category>` - [Category](arguments#category)
A discord category name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_interview INTERVIEW_INFO_SPAM
The channel to receive info spam about expired interview channels

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_interview INTERVIEW_PENDING_ALERTS
The channel to receive alerts when a member requests an interview

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ACTIVITY_ALERTS
The #channel to receive alerts for activity (e.g. pre blitz)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ALLIANCE_EXODUS_TOP_X
The rank threshold to post exodus alerts for

**Arguments:**

`<rank>` - [int](arguments#int)
A whole number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts DELETION_ALERT_CHANNEL
The channel to receive alerts when any nation in the game deletes

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts ESCALATION_ALERTS
The #channel to receive alerts for war escalation alerts in orbis

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts REPORT_ALERT_CHANNEL
The channel to receive alerts when any nation or user is reported to the bot
See </report add:1334801695112167466>

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_orbis_alerts REROLL_ALERT_CHANNEL
The #channel to receive alerts for nation rerolls

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_protection_alerts ENEMY_ALERT_CHANNEL
The #channel to receive alerts when an enemy nation leaves beige
Requirements for receiving alerts:
- Must have the `ENEMY_ALERT` or `ENEMY_ALERT_OFFLINE` role
- Be in range (score)
- active in the past 24h- Have a free offensive war slot
- Have at least 70% of the target's military
- Are online, away, or DND on discord, or have the `ENEMY_ALERT_OFFLINE` role

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_protection_alerts ENEMY_ALERT_CHANNEL_MODE
The mode for the enemy alert channel to determine what alerts are posted and who is pinged
Options:
- PING_USERS_IN_RANGE
- PING_ROLE_IN_RANGE
- PING_ROLE_ALL

**Arguments:**

`<mode>` - [EnemyAlertChannelMode](arguments#enemyalertchannelmode)
An alert mode for the ENEMY_ALERT_CHANNEL when enemies leave beige

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_protection_alerts ENEMY_ALERT_FILTER
A filter for enemies to alert on when they leave beige
Defaults to `#active_m<7200` (active in the past 5 days)

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_protection_alerts ENEMY_PROTECTION_ALERT
The #channel to receive alerts when an enemy enters protection

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_protection_alerts PROTECTION_ALERT_CHANNEL
The #channel to receive alerts when a raid target leaves protection.
`/role setalias locutusrole: PROTECTION_ALERT` must also be set and have members in range

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role ASSIGNABLE_ROLES
Map roles that can be assigned (or removed). See </self create:1334801695112167463> </role removeassignablerole:1334801695112167465> </self add:1334801695112167463> </self remove:1334801695112167463>

**Arguments:**

`<value>` - [Map&lt;Role, Set&lt;Role&gt;&gt;](arguments#maprole-setrole)
A map of a discord role to a set of roles (comma separated)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTONICK
Options: { FALSE,LEADER,NATION,DISCORD,NICKNAME }
See also: </role clearnicks:1334801695112167465>

**Arguments:**

`<mode>` - [AutoNickOption](arguments#autonickoption)
Mode for automatically giving discord nicknames

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_ALLIANCES
Options: { FALSE,ALL,ALLIES }
See also:
- `/coalition create coalitionname: MASKED_ALLIANCES`
- </role clearallianceroles:1334801695112167465>
- </settings_role autorole_members:1334801695024091160>
- </settings_role autorole_top_x:1334801695024091160>

**Arguments:**

`<mode>` - [AutoRoleOption](arguments#autoroleoption)
Mode for automatically giving discord roles

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_ALLIANCE_RANK
The ingame rank required to get an alliance role.
Default: member
Options: { NONE,APPLICANT,MEMBER,LEADER }

**Arguments:**

`<allianceRank>` - [Rank](arguments#rank)
One of the default in-game position levels

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_ALLY_GOV
Whether to give gov/member roles to allies (this is intended for coalition servers), `true` or `false`

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_ALLY_ROLES
List of roles to autorole from ally servers
(this is intended for coalition servers to give gov roles to allies)

**Arguments:**

`<roles>` - [Set&lt;Roles&gt;](arguments#setroles)
A comma separated list of bot Roles

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_MEMBERS
Whether member and applicant roles are automatically added or removed.
Cannot be used in conjuction with `AUTOROLE_ALLY_GOV`

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role AUTOROLE_TOP_X
The number of top alliances to provide roles for, defaults to `0`
Alliances added to `MASKED_ALLIANCES: `Additional alliances to mask with `/role autoassign` (if alliance masking is enabled)`` are still included outside this range

**Arguments:**

`<topScoreRank>` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role CONDITIONAL_ROLES
Auto assign roles based on conditions
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
Accepts a list of filters to a role.
In the form:
```
#land<10:@someRole
#land>=10:@otherRole
```
Use `*` as the filter to match all nations.
Only alliance members can be given roles
Use </role autoassign:1334801695112167465> to auto assign

**Arguments:**

`<roleMap>` - [Map&lt;NationFilter, Role&gt;](arguments#mapnationfilter-role)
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

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role addAssignableRole
Map roles that can be assigned (or removed). See </self create:1334801695112167463> </role removeassignablerole:1334801695112167465> </self add:1334801695112167463> </self remove:1334801695112167463>

**Arguments:**

`<role>` - [Role](arguments#role)
A discord role name or mention
`<roles>` - [Set&lt;Role&gt;](arguments#setrole)
A comma separated list of discord role names or mentions

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_role addConditionalRole
Auto assign roles based on conditions
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
Accepts a list of filters to a role.
In the form:
```
#land<10:@someRole
#land>=10:@otherRole
```
Use `*` as the filter to match all nations.
Only alliance members can be given roles
Use </role autoassign:1334801695112167465> to auto assign

**Arguments:**

`<filter>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)
`<role>` - [Role](arguments#role)
A discord role name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_sheet list
List the sheet keys in use

`This command has no arguments`


**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_sheet set
Set the url used for a sheet key

**Arguments:**

`<key>` - [SheetKey](arguments#sheetkey)
The name of a premade sheet
Premade sheet commands assign a google sheet to a key, so subsequent commands use the same sheet
`<sheetId>` - [String](arguments#string)
A single line of text
`[tab]` - [String](arguments#string)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts DEFENSE_WAR_CHANNEL
The #channel to receive alerts for defensive wars
Members and `MILCOM` are pinged for defensive wars
To set the `MILCOM` role, see: `/role setalias locutusrole: MILCOM discordrole: `

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts HIDE_APPLICANT_WARS
Whether to hide war alerts for applicants

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts LOST_WAR_CHANNEL
The #channel to post wars when our side loses a war

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts MENTION_MILCOM_COUNTERS
If the MILCOM role is pinged for defensive wars that are counters

**Arguments:**

`<value>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts MENTION_MILCOM_FILTER
A nation filter to apply to limit what wars milcom gets pinged for. 

**Arguments:**

`<value>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts OFFENSIVE_WAR_CHANNEL
The #channel to receive alerts for offensive wars
Members and `FOREIGN_AFFAIRS` role are pinged for Do Not Raid (DNR) violations
To set the `FOREIGN_AFFAIRS` role, see: `/role setalias locutusrole: FOREIGN_AFFAIRS discordrole: `
Wars against inactive nones do not create alerts

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts SHOW_ALLY_DEFENSIVE_WARS
Whether to show defensive war alerts for allies (true/false)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts SHOW_ALLY_OFFENSIVE_WARS
Whether to show offensive war alerts for allies (true/false)

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts WAR_ROOM_FILTER
A an additional filter to limit which nations are allowed for a war room.
War rooms are only created and maintained when attacker and defender match this filter


**Arguments:**

`<value>` - [NationFilter](arguments#nationfilter)
A comma separated list of filters (can include nations and alliances)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_alerts WON_WAR_CHANNEL
The #channel to post wars when our side wins a war (only includes actives)

**Arguments:**

`<channel>` - [MessageChannel](arguments#messagechannel)
A discord channel name or mention

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_room ENABLE_WAR_ROOMS
If war rooms should be enabled (i.e. auto generate a channel for wars against active nations)
Note: Defensive war channels must be enabled to have auto war room creation

**Arguments:**

`<enabled>` - [boolean](arguments#boolean)

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /settings_war_room WAR_SERVER
The guild to defer war rooms to

**Arguments:**

`<guild>` - [Guild](arguments#guild)
A discord guild id. See: <https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID>

**Permission:**
- [Role(ADMIN)](permissions#role)

---

## /sheet_custom add_tab
Add a tab to a custom sheet
Tabs are named and are comprised of a selection alias (rows) and a sheet template (columns)
You must create a selection alias and sheet template first
Sheets must be generated/updated with the update command

**Arguments:**

`<sheet>` - [CustomSheet](arguments#customsheet)
A custom sheet name that has been created in this guild
Custom sheets have named tabs comprised of template-selection pairs
`<tabName>` - [String](arguments#string)
A single line of text
`<select>` - [SelectionAlias](arguments#selectionalias)
A selection alias name that has been created in this guild
Used to reference a list of nations or other entities that can be used in commands and sheets
If the command supports it, you can specify a new selection alias inline e.g. `nation:*,#land>10`
`<columns>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom auto
Generate or update a spreadsheet from a url
Each tab must be a valid selection, prefixed by the type e.g. `nation:*`
The first row must have placeholders in each column, such as `{nation}` `{cities}` `{score}`

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-s saveSheet]` - [boolean](arguments#boolean)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom list
List custom sheets for this guild

`This command has no arguments`


**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom remove_tab
Unregister a tab from a custom sheet
The tab wont be deleted from the google sheet, but it will no longer be updated. You may manually delete it from the google sheet

**Arguments:**

`<sheet>` - [CustomSheet](arguments#customsheet)
A custom sheet name that has been created in this guild
Custom sheets have named tabs comprised of template-selection pairs
`<tabName>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom update
Update the tabs in a custom sheet and return the url
A sheet update may produce errors if a selection is no longer valid
Tabs in the google sheet which aren't registered will be ignored

**Arguments:**

`<sheet>` - [CustomSheet](arguments#customsheet)
A custom sheet name that has been created in this guild
Custom sheets have named tabs comprised of template-selection pairs

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_custom view
Get the google sheet url and view the tabs for a custom sheet, and their respective selection alias (rows) and sheet template (columns)

**Arguments:**

`<sheet>` - [CustomSheet](arguments#customsheet)
A custom sheet name that has been created in this guild
Custom sheets have named tabs comprised of template-selection pairs

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add alliance
Add columns to a Alliance sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
<https://github.com/xdnw/diplocutus/wiki/alliance_placeholders>
`[b]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[c]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[d]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[e]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[f]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[g]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[h]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[i]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[j]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[k]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[l]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[m]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[n]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[o]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[p]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[q]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[r]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[s]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[t]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[u]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[v]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[w]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)
`[x]` - [TypedFunction&lt;DBAlliance, String&gt;](arguments#typedfunctiondballiance-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add audittype
Add columns to a Audit Type sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
A bot audit type for a nation
`[b]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[c]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[d]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[e]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[f]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[g]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[h]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[i]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[j]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[k]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[l]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[m]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[n]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[o]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[p]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[q]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[r]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[s]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[t]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[u]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[v]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[w]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)
`[x]` - [TypedFunction&lt;AuditType, String&gt;](arguments#typedfunctionaudittype-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add building
Add columns to a Building sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
A city building type
`[b]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[c]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[d]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[e]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[f]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[g]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[h]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[i]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[j]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[k]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[l]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[m]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[n]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[o]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[p]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[q]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[r]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[s]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[t]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[u]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[v]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[w]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)
`[x]` - [TypedFunction&lt;Building, String&gt;](arguments#typedfunctionbuilding-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add guild
Add columns to a Guild sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
A discord guild
`[b]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[c]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[d]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[e]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[f]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[g]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[h]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[i]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[j]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[k]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[l]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[m]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[n]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[o]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[p]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[q]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[r]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[s]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[t]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[u]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[v]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[w]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)
`[x]` - [TypedFunction&lt;GuildDB, String&gt;](arguments#typedfunctionguilddb-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add guildsetting
Add columns to a Guild Setting sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
A bot setting in a guild
`[b]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[c]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[d]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[e]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[f]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[g]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[h]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[i]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[j]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[k]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[l]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[m]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[n]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[o]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[p]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[q]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[r]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[s]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[t]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[u]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[v]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[w]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)
`[x]` - [TypedFunction&lt;GuildSetting, String&gt;](arguments#typedfunctionguildsetting-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add militaryunit
Add columns to a Military Unit sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
A military unit type
`[b]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[c]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[d]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[e]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[f]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[g]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[h]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[i]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[j]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[k]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[l]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[m]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[n]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[o]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[p]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[q]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[r]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[s]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[t]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[u]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[v]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[w]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)
`[x]` - [TypedFunction&lt;MilitaryUnit, String&gt;](arguments#typedfunctionmilitaryunit-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add nation
Add columns to a Nation sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`/help find_nation_placeholder`
`[b]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[c]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[d]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[e]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[f]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[g]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[h]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[i]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[j]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[k]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[l]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[m]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[n]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[o]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[p]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[q]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[r]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[s]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[t]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[u]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[v]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[w]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)
`[x]` - [TypedFunction&lt;DBNation, String&gt;](arguments#typedfunctiondbnation-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add nationlist
Add columns to a NationList sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
One or more groups of nations
`[b]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[c]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[d]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[e]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[f]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[g]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[h]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[i]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[j]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[k]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[l]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[m]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[n]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[o]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[p]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[q]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[r]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[s]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[t]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[u]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[v]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[w]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)
`[x]` - [TypedFunction&lt;NationList, String&gt;](arguments#typedfunctionnationlist-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add nationoralliance
Add columns to a NationOrAlliance sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
A nation or alliance
`[b]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[c]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[d]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[e]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[f]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[g]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[h]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[i]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[j]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[k]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[l]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[m]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[n]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[o]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[p]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[q]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[r]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[s]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[t]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[u]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[v]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[w]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)
`[x]` - [TypedFunction&lt;NationOrAlliance, String&gt;](arguments#typedfunctionnationoralliance-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add project
Add columns to a Project sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
A project
`[b]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[c]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[d]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[e]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[f]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[g]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[h]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[i]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[j]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[k]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[l]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[m]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[n]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[o]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[p]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[q]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[r]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[s]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[t]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[u]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[v]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[w]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)
`[x]` - [TypedFunction&lt;Project, String&gt;](arguments#typedfunctionproject-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add resourcetype
Add columns to a Resource sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
A game resource
`[b]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[c]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[d]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[e]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[f]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[g]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[h]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[i]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[j]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[k]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[l]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[m]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[n]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[o]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[p]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[q]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[r]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[s]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[t]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[u]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[v]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[w]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)
`[x]` - [TypedFunction&lt;ResourceType, String&gt;](arguments#typedfunctionresourcetype-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add technology
Add columns to a Technology sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
A Technology
`[b]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[c]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[d]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[e]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[f]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[g]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[h]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[i]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[j]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[k]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[l]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[m]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[n]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[o]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[p]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[q]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[r]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[s]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[t]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[u]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[v]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[w]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)
`[x]` - [TypedFunction&lt;Technology, String&gt;](arguments#typedfunctiontechnology-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add timedpolicy
Add columns to a Policy sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
A timed policy
`[b]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[c]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[d]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[e]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[f]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[g]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[h]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[i]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[j]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[k]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[l]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[m]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[n]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[o]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[p]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[q]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[r]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[s]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[t]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[u]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[v]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[w]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)
`[x]` - [TypedFunction&lt;TimedPolicy, String&gt;](arguments#typedfunctiontimedpolicy-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add treaty
Add columns to a Treaty sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
A treaty between two alliances
`[b]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[c]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[d]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[e]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[f]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[g]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[h]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[i]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[j]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[k]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[l]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[m]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[n]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[o]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[p]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[q]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[r]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[s]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[t]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[u]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[v]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[w]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)
`[x]` - [TypedFunction&lt;Treaty, String&gt;](arguments#typedfunctiontreaty-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add treatytype
Add columns to a TreatyType sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
A treaty type
`[b]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[c]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[d]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[e]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[f]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[g]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[h]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[i]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[j]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[k]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[l]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[m]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[n]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[o]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[p]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[q]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[r]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[s]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[t]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[u]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[v]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[w]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)
`[x]` - [TypedFunction&lt;TreatyType, String&gt;](arguments#typedfunctiontreatytype-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add user
Add columns to a User sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
A discord user
`[b]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[c]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[d]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[e]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[f]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[g]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[h]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[i]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[j]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[k]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[l]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[m]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[n]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[o]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[p]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[q]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[r]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[s]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[t]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[u]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[v]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[w]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)
`[x]` - [TypedFunction&lt;UserWrapper, String&gt;](arguments#typedfunctionuserwrapper-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template add war
Add columns to a War sheet

**Arguments:**

`[-s sheet]` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`[a]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
A war
`[b]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[c]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[d]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[e]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[f]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[g]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[h]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[i]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[j]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[k]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[l]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[m]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[n]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[o]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[p]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[q]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[r]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[s]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[t]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[u]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[v]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[w]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)
`[x]` - [TypedFunction&lt;DBWar, String&gt;](arguments#typedfunctiondbwar-string)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template list
List sheet templates for this guild

**Arguments:**

`[type]` - [Class\[PlaceholderType\]](arguments#classplaceholdertype)
An entity type for a placeholder
Used for sheets or formatted messages

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template remove
Delete a sheet template

**Arguments:**

`<sheet>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template remove_column
Remove columns in a sheet template

**Arguments:**

`<sheet>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`<columns>` - [List&lt;Integer&gt;](arguments#listinteger)
A list of whole numbers (comma separated)

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template rename
Rename a sheet template

**Arguments:**

`<sheet>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline
`<name>` - [String](arguments#string)
A single line of text

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheet_template view
View a sheet template

**Arguments:**

`<sheet>` - [SheetTemplate](arguments#sheettemplate)
A sheet template name that has been created in this guild
Sheet templates are column formats for a sheet
Templates, each with a selection can be used to generate multi-tabbed spreadsheets
If the command supports it, you can specify a new template inline

**Permission:**
- [Role(INTERNAL_AFFAIRS_STAFF/MILCOM/ECON_STAFF/FOREIGN_AFFAIRS_STAFF/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheets_econ revenue
Get a sheet of members and their revenue (compared to optimal city builds)

**Arguments:**

`<nations>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-t snapshotTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

**Permission:**
- [Role(ECON_STAFF/ECON)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /sheets_econ stockpile
List all nations in the alliance and their in-game resource stockpile

**Arguments:**

__Optional: Specify Nations:__
> `[nationFilter]` - [NationList](arguments#nationlist)
> Only include stockpiles from these nations
> (A comma separated list of nations, alliances and filters)
__Display Options:__
> `[-n normalize]` - [boolean](arguments#boolean)
> Divide stockpiles by city count

`[-f forceUpdate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON_STAFF/ECON, any)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /sheets_econ warchest
Get a sheet of members and their saved up warchest (can include deposits and potential revenue)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-c perInfraWarchest]` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
The required warchest per infra. Else uses the guild default
(A comma separated list of resources and their amounts)
`[-g includeGrants]` - [boolean](arguments#boolean)
Count current grants against warchest totals
`[-n doNotNormalizeDeposits]` - [boolean](arguments#boolean)
If negative deposits are NOT normalized (to ignore negatives)
`[-d includeDeposits]` - [boolean](arguments#boolean)
If deposits are included in warchest totals
`[-e ignoreStockpileInExcess]` - [boolean](arguments#boolean)
Do not count resources above the required amount toward total warchest value
`[-r includeRevenueDays]` - [Integer](arguments#integer)
Include days of potential revenue toward warchest resources
(A whole number)
`[-f forceUpdate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(ECON_STAFF/ECON/MILCOM/MILCOM_NO_PINGS)](permissions#role)
- [IsAlliance](permissions#isalliance)

---

## /sheets_ia ActivitySheet
Generate a sheet of nation login activity from a nation id over a timeframe
The columns are the 7 days of the week and then turns of the day (12)
Days represent the % of that day a nation logs in (UTC)
Numbers represent the % of that turn a nation logs in

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[startTime=2w]` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-e endTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM/INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /sheets_ia ActivitySheetFromId
Generate a sheet of nation login activity from a nation id over a timeframe
The columns are the 7 days of the week and then turns of the day (12)
Note: use the other activity sheet need info of a deleted nation
Days represent the % of that day a nation logs in (UTC)
Numbers represent the % of that turn a nation logs in

**Arguments:**

`<nationId>` - [int](arguments#int)
A whole number
`[startTime=2w]` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`[-e endTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM/INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /sheets_ia activity_date
Generate a sheet of nation login activity from a nation id over a timeframe
The sheet columns are the dates with the values being either 1 or 0 for logging in or not

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<start_time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`<end_time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-t by_turn]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM/INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /sheets_ia alliance_sheet
Create a sheet of alliances with customized columns
See <https://github.com/xdnw/diplocutus/wiki/nation_placeholders> for a list of placeholders

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations to include in each alliance
(A comma separated list of nations, alliances and filters)
`<columns>` - [List&lt;String&gt;\[TextArea\]](arguments#liststringtextarea)
The columns to use in the sheet
(Multiple words or text separated by spaces
Use quotes for multi-word arguments)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM/INTERNAL_AFFAIRS/ECON/FOREIGN_AFFAIRS, any)](permissions#role)

---

## /sheets_ia declares_date
Generate a sheet of per nation war declare activity over a timeframe
The columns represent the time unit (either turns or days) when wars are declared for each nation

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<off>` - [boolean](arguments#boolean)
`<def>` - [boolean](arguments#boolean)
`<start_time>` - [long\[Timestamp\]](arguments#longtimestamp)
Date to start from
(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)
`<end_time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-d split_off_def]` - [boolean](arguments#boolean)
`[-t by_turn]` - [boolean](arguments#boolean)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM/INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /sheets_milcom MMRSheet
Generate a sheet of alliance/nation/city military unit and building counts (MMR)

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-f forceUpdate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM/INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /sheets_milcom quality
Generate a sheet of nation military quality

**Arguments:**

`<nations>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[-f forceUpdate]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM/INTERNAL_AFFAIRS/ECON, any)](permissions#role)

---

## /sheets_milcom war_sheet
Generate a sheet of active wars between two coalitions (allies, enemies)
Add `-i` to list concluded wars

**Arguments:**

`<allies>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`<enemies>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
__Additional War Options:__
> `[startTime=5d]` - [long\[Timestamp\]](arguments#longtimestamp)
> Cutoff date for wars (default 5 days ago)
> (A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)

`[-e endTime]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
__Additional War Options:__
> `[-i includeConcludedWars]` - [boolean](arguments#boolean)
> If concluded wars within the timeframe should be included

`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /stats_tier attribute_tier_graph
`This command is public`

Graph the attributes of the nations of two coalitions by city count
e.g. How many nations, soldiers etc. are at each city

**Arguments:**

`<metric>` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
`<groupBy>` - [NationAttributeDouble](arguments#nationattributedouble)
`<coalition1>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<coalition2>` - [NationList](arguments#nationlist)
`[-f factor]` - [Double](arguments#double)
A decimal number
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-t total]` - [boolean](arguments#boolean)
Compare the sum of each nation's attribute in the coalition instead of average
`[-j attachJson]` - [boolean](arguments#boolean)
`[-v attachCsv]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

---

## /stats_tier score
`This command is public`

Generate a graph of nation counts by score between two coalitions

**Arguments:**

`<coalition1>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<coalition2>` - [NationList](arguments#nationlist)
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-a includeApplicants]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attachJson]` - [boolean](arguments#boolean)
`[-c attachCsv]` - [boolean](arguments#boolean)

---

## /stats_tier strength
`This command is public`

Generate a graph of nation military strength by score between two coalitions
1 tank = 1/32 aircraft for strength calculations
Effective score range is limited to 1.75x with a linear reduction of strength up to 40% to account for up-declares

**Arguments:**

`<coalition1>` - [NationList](arguments#nationlist)
A comma separated list of nations, alliances and filters
`<coalition2>` - [NationList](arguments#nationlist)
`[-a strength_metric]` - [NationAttributeDouble](arguments#nationattributedouble)
A completed nation attribute that accepts no arguments and returns a number
To get the attribute for an attribute with arguments, you must provide a value in brackets
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
`[-i includeInactives]` - [boolean](arguments#boolean)
`[-n includeApplicants]` - [boolean](arguments#boolean)
`[-s snapshotDate]` - [Long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`[-j attachJson]` - [boolean](arguments#boolean)
`[-v attachCsv]` - [boolean](arguments#boolean)

---

## /stats_war warRanking
`This command is public`

Rank the number of wars between two coalitions by nation or alliance
Defaults to alliance ranking

**Arguments:**

`<time>` - [long\[Timestamp\]](arguments#longtimestamp)
A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date
`<attackers>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
A comma separated list of nations and alliances
`<defenders>` - [Set&lt;NationOrAlliance&gt;](arguments#setnationoralliance)
`[-o onlyOffensives]` - [boolean](arguments#boolean)
Only include offensive wars in the ranking
`[-d onlyDefensives]` - [boolean](arguments#boolean)
Only include defensive wars in the ranking
`[-n normalizePerMember]` - [boolean](arguments#boolean)
Rank the average wars per alliance member
`[-i ignore2dInactives]` - [boolean](arguments#boolean)
Ignore inactive nations when determining alliance member counts
`[-a rankByNation]` - [boolean](arguments#boolean)
Rank by nation instead of alliance
`[-t warType]` - [WarType](arguments#wartype)
Only rank these war types
(A war declaration type)
`[-s statuses]` - [Set&lt;WarStatus&gt;](arguments#setwarstatus)
Only rank wars with these statuses
(A comma separated list of war statuses)

---

## /technology cost
`This command is public`

`No description provided`

**Arguments:**

`<technology>` - [Technology](arguments#technology)
`[nation]` - [DBNation](arguments#dbnation)
nation id, name or url
`[start_level]` - [Integer](arguments#integer)
A whole number
`[end_level]` - [Integer](arguments#integer)
`[acquired_technologies]` - [Integer](arguments#integer)
`[sci_level]` - [Integer](arguments#integer)
`[ai_level]` - [Integer](arguments#integer)
`[techCostReduction]` - [Double](arguments#double)
A decimal number
`[-u force_update]` - [boolean](arguments#boolean)

---

## /test dummy
`This command is public`

Dummy command. No output

`This command has no arguments`


---

## /trade value
`This command is public`

Show the total market value of resource amounts

**Arguments:**

`<resources>` - [Map&lt;ResourceType, Double&gt;](arguments#mapresourcetype-double)
A comma separated list of resources and their amounts
`[-n normalize]` - [boolean](arguments#boolean)
Remove negative amounts and return the scaled resource amounts of equivalent value
`[-t convertType]` - [ResourceType](arguments#resourcetype)
Show total value in a resource instead of money
(The name of a resource)

---

## /treaty gw_nap
`This command is public`

`No description provided`

**Arguments:**

`[listExpired=false]` - [boolean](arguments#boolean)

---

## /unregister
`This command is public`

Unregister a nation to a discord user

**Arguments:**

`[nation=%user%]` - [DBNation](arguments#dbnation)
nation id, name or url
`[-f force]` - [boolean](arguments#boolean)

---

## /war card
`This command is public`

Show a war card embed on discord for a war by id

**Arguments:**

`<warId>` - [int](arguments#int)
A whole number

---

## /war counter auto
Auto generate counters
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-m` to send standard counter messages

**Arguments:**

`<enemy>` - [DBNation](arguments#dbnation)
nation id, name or url
`[attackers]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Nations to counter with
Default: This guild's alliance nations
(A comma separated list of nations, alliances and filters)
`[max=3]` - [int](arguments#int)
Max number of nations to counter with
(A whole number)
`[-p pingMembers]` - [boolean](arguments#boolean)
Ping the countering nations on discord
`[-a skipAddMembers]` - [boolean](arguments#boolean)
Do not add countering nations to a war room for the enemy
`[-m sendMail]` - [boolean](arguments#boolean)
Send counter message ingame to the nations countering

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war counter nation
Get a list of nations to counter an enemy

**Arguments:**

`<target>` - [DBNation](arguments#dbnation)
nation id, name or url
__Counter Options:__
> `By default active alliance members with free war slots will be used`
> `[counterWith]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
> Nations to counter with
> Default: This guild's alliance nations
> (A comma separated list of nations, alliances and filters)
`[-o allowMaxOffensives]` - [boolean](arguments#boolean)
Show counters from nations at max offensive wars
i.e. They can counter when they finish a war
> `[-w filterWeak]` - [boolean](arguments#boolean)
> Remove countering nations weaker than the enemy
> `[-a onlyOnline]` - [boolean](arguments#boolean)
> Remove countering nations that are inactive (2 days)
> `[-d requireDiscord]` - [boolean](arguments#boolean)
> Remove countering nations NOT registered with Locutus
> `[-s allowSameAlliance]` - [boolean](arguments#boolean)
> Don't filter out counters from the same alliance as the defender

`[-i includeInactive]` - [boolean](arguments#boolean)
`[-m includeNonMembers]` - [boolean](arguments#boolean)
__Display Info:__
> `[-p ping]` - [boolean](arguments#boolean)
> Include the discord mention of countering nations

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war counter war_id
Get a list of nations to counter a war
Add `-o` to ignore nations with 5 offensive slots
Add `-w` to filter out weak attackers
Add `-a` to only list active nations (past hour)

**Arguments:**

`<war>` - [DBWar](arguments#dbwar)
A war id or url
`[counterWith]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Nations to counter with
Default: This guild's alliance nations
(A comma separated list of nations, alliances and filters)
`[-o allowAttackersWithMaxOffensives]` - [boolean](arguments#boolean)
Show counters from nations at max offensive wars
i.e. They can counter when they finish a war
`[-w filterWeak]` - [boolean](arguments#boolean)
Remove countering nations weaker than the enemy
`[-a onlyActive]` - [boolean](arguments#boolean)
Remove countering nations that are inactive (2 days)
`[-d requireDiscord]` - [boolean](arguments#boolean)
Remove countering nations NOT registered with Locutus
`[-s allowSameAlliance]` - [boolean](arguments#boolean)
Include counters from the same alliance as the defender
`[-i includeInactive]` - [boolean](arguments#boolean)
`[-m includeNonMembers]` - [boolean](arguments#boolean)
`[-p ping]` - [boolean](arguments#boolean)
Include the discord mention of countering nations

**Permission:**
- [Role(MEMBER/MILCOM, any)](permissions#role)

---

## /war dnr
`This command is public`

Check if declaring war on a nation is allowed by the guild's Do Not Raid (DNR) settings

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /war find blitztargets
Generate a list of possible alliance blitz targets (for practice)
Target alliances are sorted by free war slots

**Arguments:**

`<topX>` - [int](arguments#int)
Exclude the top X alliances (by active nation score)
(A whole number)
`[-p page]` - [Integer](arguments#integer)
A whole number

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war find enemy
Find a war target that you can hit
Defaults to `enemies` coalition

**Arguments:**

`[targets=~enemies]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[numResults=8]` - [int](arguments#int)
A whole number
`[-r attackerScore]` - [Double](arguments#double)
Score to search for targets within war range of
Defaults to your score
(A decimal number)
`[-i includeInactives]` - [boolean](arguments#boolean)
Include inactive nations in the search
Defaults to false
`[-a includeApplicants]` - [boolean](arguments#boolean)
Include applicants in the search
Defaults to false
`[-p onlyPriority]` - [boolean](arguments#boolean)
Only list targets with offensive wars they are winning
`[-w onlyWeak]` - [boolean](arguments#boolean)
Only list targets weaker than you
`[-e onlyEasy]` - [boolean](arguments#boolean)
Sort by easiest targets
`[-c onlyLessDev]` - [boolean](arguments#boolean)
Only list targets with less cities than you
`[-d resultsInDm]` - [boolean](arguments#boolean)
Return results in direct message
`[-s includeStrong]` - [boolean](arguments#boolean)
Include nations much stronger than you in the search
Defaults to false

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war find unprotected
Find nations who aren't protected, or are in an alliance unable to provide suitable counters
Not suitable if you have no military

**Arguments:**

`<targets>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-r numResults=10]` - [Integer](arguments#integer)
A whole number
`[-d ignoreDNR]` - [boolean](arguments#boolean)
Ignore the configured Do Not Raid list
`[-a includeAllies]` - [boolean](arguments#boolean)
Include allies for finding suitable counters
`[-n nationsToBlitzWith]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations attacking
Defaults to your nation
(A comma separated list of nations, alliances and filters)
`[-s maxRelativeTargetStrength=1.2]` - [Double](arguments#double)
The maximum allowed military strength of the target nation relative to you
(A decimal number)
`[-c maxRelativeCounterStrength=1.2]` - [Double](arguments#double)
The maximum allowed military strength of counters relative to you
(A decimal number)
`[-w withinAllAttackersRange]` - [boolean](arguments#boolean)
Only list targets within range of ALL attackers
`[-o ignoreODP]` - [boolean](arguments#boolean)
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war room create
Create a war room
Add `-p` to ping users that are added
Add `-a` to skip adding users
Add `-f` to force create channels (if checks fail)
Add `-m` to send standard counter messages

**Arguments:**

`<enemy>` - [DBNation](arguments#dbnation)
nation id, name or url
`<attackers>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Nations to counter with
Default: This guild's alliance nations
(A comma separated list of nations, alliances and filters)
`[max=3]` - [int](arguments#int)
Max number of nations to counter with
(A whole number)
`[-f force]` - [boolean](arguments#boolean)
`[-w excludeWeakAttackers]` - [boolean](arguments#boolean)
Remove countering nations weaker than the enemy
`[-d requireDiscord]` - [boolean](arguments#boolean)
Remove countering nations NOT registered with Locutus
`[-o allowAttackersWithMaxOffensives]` - [boolean](arguments#boolean)
Show counters from nations at max offensive wars
i.e. They can counter when they finish a war
`[-p pingMembers]` - [boolean](arguments#boolean)
Ping the countering nations on discord
`[-a skipAddMembers]` - [boolean](arguments#boolean)
Do not add countering nations to a war room for the enemy
`[-m sendMail]` - [boolean](arguments#boolean)
Send counter message ingame to the nations countering

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room delete_for_enemies
Delete war rooms against the enemies specified

**Arguments:**

`<enemy_rooms>` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room delete_planning
Delete planning war rooms with no participants

`This command has no arguments`


**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room from_sheet
Create war rooms from a blitz sheet

**Arguments:**

`<blitzSheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[customMessage]` - [String](arguments#string)
Custom message to send in each created war room
(A single line of text)
`[-c addCounterMessage]` - [boolean](arguments#boolean)
If the default counter message should be sent
`[-p ping]` - [boolean](arguments#boolean)
If the added member should be pinged in the channel
`[-m addMember]` - [boolean](arguments#boolean)
If the member should be added to the war room
`[-a allowedNations]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
The nations from the blitz sheet to create war rooms for
Defaults to everyone
(A comma separated list of nations, alliances and filters)
`[-h headerRow]` - [Integer](arguments#integer)
The row the blitz sheet header is one
Defaults to first row
(A whole number)
`[-l useLeader]` - [boolean](arguments#boolean)
Parse nation leader instead of nation name
`[-f force]` - [boolean](arguments#boolean)

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room list
`This command is public`

List war rooms for an ally or enemy

**Arguments:**

`<nation>` - [DBNation](arguments#dbnation)
nation id, name or url

---

## /war room pin
Update the pin in the current war room channel

`This command has no arguments`


**Permission:**
- [Role(MEMBER)](permissions#role)

---

## /war room purge
Force a fetch and update of war rooms for each guild

**Arguments:**

`[-c channel]` - [MessageChannel](arguments#messagechannel)
Only delete a single channel
(A discord channel name or mention)

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war room setCategory
Run this command in a war room to assign it to a category
`!war room setcategory category:raid`

**Arguments:**

`<category>` - [Category](arguments#category)
The category to move this channel to
(A discord category name or mention)

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war sheet blitzsheet
Generates a a blitz sheet
A blitz sheet contains a list of defenders (left column) and auto assigns attackers (right columns)
Note: If the blitz sheet generated has a lot of city updeclares or unslotted enemies it is recommended to go through and remove low priority defenders
- Low priority could be enemies without a recent offensive war, inactive, low military, or poor activity
- Example defNations: `~enemies,#position>1,#active_m<4880,#dayssincelastoffensive>200,#dayssince3consecutivelogins>120,#aircraftpct<0.8,#tankpct<=0.6`Note: To avoid updeclares enable `onlyEasyTargets`

**Arguments:**

`<attNations>` - [NationList](arguments#nationlist)
Nations that should be used for the attackers
It is recommended to use a google sheet of the attackers available
(A comma separated list of nations, alliances and filters)
`<defNations>` - [NationList](arguments#nationlist)
Nations that should be used for the defenders
It is recommended to use a google sheet of the priority defenders (unless you are sure you can hit every nation)
(A comma separated list of nations, alliances and filters)
`[maxOff=3]` - [int](arguments#int)
How many offensive slots a nation can have (defaults to 3)
(A whole number)
`[sameAAPriority=0]` - [double](arguments#double)
Value between 0 and 1 to prioritize assigning a target to nations in the same alliance
Default: 0
(A decimal number)
`[sameActivityPriority=0]` - [double](arguments#double)
Value between 0 and 1 to prioritize assigning targets to nations with similar activity patterns
Recommended not to use if you know who is attacking
(A decimal number)
`[hour=-1]` - [int](arguments#int)
The hour in the day (UTC, between 0 and 23) when you expect the blitz to happen
(A whole number)
`[attActivity=0]` - [double](arguments#double)
A value between 0 and 1 to filter out attackers below this level of daily activity (default: 0, which is 0%)
Recommend using if you did not provide a sheet of attackers
(A decimal number)
`[defActivity=0]` - [double](arguments#double)
A value between 0 and 1 to filter out defenders below this level of activity (default: 0)
Recommend using if you did not provide a sheet of defenders
(A decimal number)
`[-w processActiveWars=true]` - [boolean](arguments#boolean)
Factor in existing wars of attackers and defenders
i.e. To determine slots available and nation strength
`[-e onlyEasyTargets]` - [boolean](arguments#boolean)
Only assign down declares
`[-c maxStrengthRatio]` - [Double](arguments#double)
Maximum ratio of defender strength to attacker
e.g. A value of 1.5 means defenders can have 1.5x more base+unit strength than the attacker
(A decimal number)
`[-g maxDevelopmentRatio]` - [Double](arguments#double)
Maximum ratio of defender development to attacker
e.g. A value of 1.5 means defenders can have 1.5x more development than the attacker
(A decimal number)
`[-s sheet]` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use

**Permission:**
- [Role(MILCOM)](permissions#role)

---

## /war sheet validate
Run checks on nations in a blitz sheet
- In range of their blitz targets- Still in the alliance- Have no more than the provided number of offensive wars
Sheet columns: `nation`, `att1`, `att1`, `att3`

**Arguments:**

`<sheet>` - [SpreadSheet](arguments#spreadsheet)
A google spreadsheet id or url
For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use
`[maxWars=2]` - [int](arguments#int)
Max wars per attacker
(A whole number)
`[nationsFilter=*]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
Only allow attacking these nations
(A comma separated list of nations, alliances and filters)
`[attackerFilter]` - [Set&lt;DBNation&gt;](arguments#setdbnation)
A comma separated list of nations, alliances and filters
`[-l useLeader]` - [boolean](arguments#boolean)
Parse nation leader instead of nation name
`[-h headerRow]` - [Integer](arguments#integer)
Which row of the sheet has the header
Default: 1st row
(A whole number)

**Permission:**
- [Role(MILCOM)](permissions#role)

---