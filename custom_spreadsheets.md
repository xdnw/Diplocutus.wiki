<bold style="color:red">NOT PUBLICLY AVAILABLE. The documentation below applies to a feature currently in development, and not yet available for public use</bold>
- Use premade selections and sheet templates (WIP)
- Select the data you want in your sheet
- Select the columns you want for that data
- Add it as a tab in a custom sheet
- Update the sheet's tabs using a command
- Update your selection or columns at any time

`Note: Ensure the bot owner has edit access to a sheet if using a custom url`

email: `jessepaleg@gmail.com`


# Premade sheet templates/selections

To be added. NOT currently working with custom sheet templates. For now: See the various disunified sheet commands below

<details><summary>Internal Affairs Sheets</summary><code>/audit sheet</code><br /><code>/sheets_ia activitysheet</code><br /><code>/sheets_ia activitysheetfromid</code></details>

<details><summary>Milcom Sheets</summary><code>/sheets_milcom mmrsheet</code></details>

<details><summary>General sheets</summary><code>/nation sheet nationsheet</code><br /><code>/report sheet generate</code></details>

## List and configure

List and set the worksheet or tab used for the above commands

| :books:  List the sheet keys in use |
|-|

<details><summary><bold><kbd>/settings_sheet list</kbd><br></bold></summary><p>List the sheet keys in use</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Set the url used for a sheet key |
|-|

<details><summary><bold><kbd>/settings_sheet set</kbd><br></bold></summary><p>Set the url used for a sheet key</p><p><strong>Arguments:</strong></p><p><code>&lt;key&gt;</code> - <a href="arguments#sheetkey">SheetKey</a><br />The name of a premade sheet<br />Premade sheet commands assign a google sheet to a key, so subsequent commands use the same sheet<br /><code>&lt;sheetId&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>[tab]</code> - <a href="arguments#string">String</a></p>

---

</details>

# Statistic sheets

Add `attachCsv: True` for any graph command to attach a csv file of the selected data

# Selections

Selections are used for sheets, and as inputs to certain commands (such as a selection of nations)

Use a comma separated list of ids/names, alongside filters to select records, entities, or types

See a page below for syntax and a list of supported filters

## Selection types

- [alliance](alliance_placeholders)
- [audittype](audittype_placeholders)
- [building](building_placeholders)
- [conflict](conflict_placeholders)
- [guild](guild_placeholders)
- [guildsetting](guildsetting_placeholders)
- [militaryunit](militaryunit_placeholders)
- [nation](nation_placeholders)
- [nationlist](nationlist_placeholders)
- [nationoralliance](nationoralliance_placeholders)
- [project](project_placeholders)
- [resourcetype](resourcetype_placeholders)
- [technology](technology_placeholders)
- [timedpolicy](timedpolicy_placeholders)
- [treaty](treaty_placeholders)
- [treatytype](treatytype_placeholders)
- [user](user_placeholders)
- [war](war_placeholders)

## Tab autofill

Populate a sheet's tabs based on the first row column

- Each tab can have 1 selection. See the list above for supported types
- Name the tab the selection type, colon, the selection e.g. `nation:Rose,#position>1`
![Tab Selection](tab_selection.png)
- Enter placeholders in the first row, for example, `{nation}` is a placeholder for a nation type.
- Placeholders can be combined with formulas.
- Use `$row` or `$column` to reference the current row or column
![Column Placeholder](column_placeholders.png)

Run the command:


| :books:  Generate or update a spreadsheet from a url... |
|-|

<details><summary><bold><kbd>/sheet_custom auto</kbd><br></bold></summary><p>Generate or update a spreadsheet from a url<br />Each tab must be a valid selection, prefixed by the type e.g. <code>nation:*</code><br />The first row must have placeholders in each column, such as <code>{nation}</code> <code>{cities}</code> <code>{score}</code></p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-s saveSheet]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## Selection alias

A name you set for a selection

To reference your named selection, use e.g. `$myAlias` or `select:myAlias`

### Add an alias

<details><summary><bold><kbd>/selection_alias add nation</kbd><br></bold></summary><p>Add an alias for a selection of Nations</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;nations&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters</p>

---

</details><details><summary><bold><kbd>/selection_alias add alliance</kbd><br></bold></summary><p>Add an alias for a selection of alliances</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;alliances&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />A comma separated list of alliances</p>

---

</details><details><summary><bold><kbd>/selection_alias add nationoralliance</kbd><br></bold></summary><p>Add an alias for a selection of NationOrAlliances</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;nationoralliances&gt;</code> - <a href="arguments#setnationoralliance">Set<NationOrAlliance></a><br />A comma separated list of nations and alliances</p>

---

</details><details><summary><bold><kbd>/selection_alias add guild</kbd><br></bold></summary><p>Add an alias for a selection of guilds</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;guilds&gt;</code> - <a href="arguments#setguilddb">Set<GuildDB></a><br />A discord guild</p>

---

</details><details><summary><bold><kbd>/selection_alias add project</kbd><br></bold></summary><p>Add an alias for a selection of Projects</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;projects&gt;</code> - <a href="arguments#setproject">Set<Project></a><br />A comma separated list of nation projects</p>

---

</details><details><summary><bold><kbd>/selection_alias add treaty</kbd><br></bold></summary><p>Add an alias for a selection of treaties</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;treaties&gt;</code> - <a href="arguments#settreaty">Set<Treaty></a><br />A treaty between two alliances</p>

---

</details><details><summary><bold><kbd>/selection_alias add resourcetype</kbd><br></bold></summary><p>Add an alias for a selection of resources</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;resources&gt;</code> - <a href="arguments#setresourcetype">Set<ResourceType></a><br />A comma separated list of resource types</p>

---

</details><details><summary><bold><kbd>/selection_alias add militaryunit</kbd><br></bold></summary><p>Add an alias for a selection of Military Units</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;military_units&gt;</code> - <a href="arguments#setmilitaryunit">Set<MilitaryUnit></a><br />A comma separated list of military units</p>

---

</details><details><summary><bold><kbd>/selection_alias add treatytype</kbd><br></bold></summary><p>Add an alias for a selection of Treaty Types</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;treaty_types&gt;</code> - <a href="arguments#settreatytype">Set<TreatyType></a><br />A treaty type</p>

---

</details><details><summary><bold><kbd>/selection_alias add building</kbd><br></bold></summary><p>Add an alias for a selection of Buildings</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;Buildings&gt;</code> - <a href="arguments#setbuilding">Set<Building></a><br />A comma separated list of building types</p>

---

</details><details><summary><bold><kbd>/selection_alias add audittype</kbd><br></bold></summary><p>Add an alias for a selection of Audit Types</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;audit_types&gt;</code> - <a href="arguments#setaudittype">Set<AuditType></a><br />A comma separated list of audit types</p>

---

</details><details><summary><bold><kbd>/selection_alias add nationlist</kbd><br></bold></summary><p>Add an alias for a selection of nationlists</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;nationlists&gt;</code> - <a href="arguments#setnationlist">Set<NationList></a><br />One or more groups of nations</p>

---

</details><details><summary><bold><kbd>/selection_alias add user</kbd><br></bold></summary><p>Add an alias for a selection of users</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;users&gt;</code> - <a href="arguments#setuserwrapper">Set<UserWrapper></a><br />A discord user</p>

---

</details>

| :books:  Add an alias for a selection of wars |
|-|

<details><summary><bold><kbd>/selection_alias add war</kbd><br></bold></summary><p>Add an alias for a selection of wars</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;wars&gt;</code> - <a href="arguments#setdbwar">Set<DBWar></a><br />A war</p>

---

</details>

### List or remove aliases

| :books:  List selection aliases for this guild |
|-|

<details><summary><bold><kbd>/selection_alias list</kbd><br></bold></summary><p>List selection aliases for this guild</p><p><strong>Arguments:</strong></p><p><code>[type]</code> - <a href="arguments#classplaceholdertype">Class[PlaceholderType]</a><br />An entity type for a placeholder<br />Used for sheets or formatted messages</p>

---

</details>

| :books:  View a custom sheet |
|-|

<details><summary><bold><kbd>/selection_alias remove</kbd><br></bold></summary><p>View a custom sheet</p><p><strong>Arguments:</strong></p><p><code>&lt;selection&gt;</code> - <a href="arguments#selectionalias">SelectionAlias</a><br />A selection alias name that has been created in this guild<br />Used to reference a list of nations or other entities that can be used in commands and sheets<br />If the command supports it, you can specify a new selection alias inline e.g. <code>nation:*,#land&gt;10</code></p>

---

</details>

| :books:  Rename a selection alias |
|-|

<details><summary><bold><kbd>/selection_alias rename</kbd><br></bold></summary><p>Rename a selection alias</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#selectionalias">SelectionAlias</a><br />A selection alias name that has been created in this guild<br />Used to reference a list of nations or other entities that can be used in commands and sheets<br />If the command supports it, you can specify a new selection alias inline e.g. <code>nation:*,#land&gt;10</code><br /><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

# Sheet templates

A list of columns

See the type pages above for supported placeholders

Use `$row` and `$column` to reference the current row and column

Templates are used alongside a selection to create a sheet tab

## Add columns to a template

A template will be created if one does not already exist

Use the add command multiple times to add more than 25 columns

<details><summary><bold><kbd>/sheet_template add nation</kbd><br></bold></summary><p>Add columns to a Nation sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>/help find_nation_placeholder</code><br /><code>[b]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctiondbnation-string">TypedFunction&lt;DBNation, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add alliance</kbd><br></bold></summary><p>Add columns to a Alliance sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><a href="https://github.com/xdnw/diplocutus/wiki/alliance_placeholders"><a href="https://github.com/xdnw/diplocutus/wiki/alliance_placeholders">https://github.com/xdnw/diplocutus/wiki/alliance_placeholders</a></a><br /><code>[b]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctiondballiance-string">TypedFunction&lt;DBAlliance, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add nationoralliance</kbd><br></bold></summary><p>Add columns to a NationOrAlliance sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br />A nation or alliance<br /><code>[b]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctionnationoralliance-string">TypedFunction&lt;NationOrAlliance, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add guild</kbd><br></bold></summary><p>Add columns to a Guild sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br />A discord guild<br /><code>[b]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctionguilddb-string">TypedFunction&lt;GuildDB, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add project</kbd><br></bold></summary><p>Add columns to a Project sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br />A project<br /><code>[b]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctionproject-string">TypedFunction&lt;Project, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add treaty</kbd><br></bold></summary><p>Add columns to a Treaty sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br />A treaty between two alliances<br /><code>[b]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctiontreaty-string">TypedFunction&lt;Treaty, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add resourcetype</kbd><br></bold></summary><p>Add columns to a Resource sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br />A game resource<br /><code>[b]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctionresourcetype-string">TypedFunction&lt;ResourceType, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add militaryunit</kbd><br></bold></summary><p>Add columns to a Military Unit sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br />A military unit type<br /><code>[b]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctionmilitaryunit-string">TypedFunction&lt;MilitaryUnit, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add treatytype</kbd><br></bold></summary><p>Add columns to a TreatyType sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br />A treaty type<br /><code>[b]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctiontreatytype-string">TypedFunction&lt;TreatyType, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add building</kbd><br></bold></summary><p>Add columns to a Building sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br />A city building type<br /><code>[b]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctionbuilding-string">TypedFunction&lt;Building, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add audittype</kbd><br></bold></summary><p>Add columns to a Audit Type sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br />A bot audit type for a nation<br /><code>[b]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctionaudittype-string">TypedFunction&lt;AuditType, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add nationlist</kbd><br></bold></summary><p>Add columns to a NationList sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br />One or more groups of nations<br /><code>[b]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctionnationlist-string">TypedFunction&lt;NationList, String&gt;</a></p>

---

</details><details><summary><bold><kbd>/sheet_template add user</kbd><br></bold></summary><p>Add columns to a User sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br />A discord user<br /><code>[b]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctionuserwrapper-string">TypedFunction&lt;UserWrapper, String&gt;</a></p>

---

</details>

| :books:  Add columns to a War sheet |
|-|

<details><summary><bold><kbd>/sheet_template add war</kbd><br></bold></summary><p>Add columns to a War sheet</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[a]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br />A war<br /><code>[b]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[c]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[d]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[e]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[f]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[g]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[h]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[i]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[j]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[k]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[l]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[m]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[n]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[o]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[p]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[q]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[r]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[s]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[t]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[u]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[v]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[w]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a><br /><code>[x]</code> - <a href="arguments#typedfunctiondbwar-string">TypedFunction&lt;DBWar, String&gt;</a></p>

---

</details>

### View, list, remove or modify a template

| :books:  View a sheet template |
|-|

<details><summary><bold><kbd>/sheet_template view</kbd><br></bold></summary><p>View a sheet template</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline</p>

---

</details>

| :books:  List sheet templates for this guild |
|-|

<details><summary><bold><kbd>/sheet_template list</kbd><br></bold></summary><p>List sheet templates for this guild</p><p><strong>Arguments:</strong></p><p><code>[type]</code> - <a href="arguments#classplaceholdertype">Class[PlaceholderType]</a><br />An entity type for a placeholder<br />Used for sheets or formatted messages</p>

---

</details>

| :books:  Delete a sheet template |
|-|

<details><summary><bold><kbd>/sheet_template remove</kbd><br></bold></summary><p>Delete a sheet template</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline</p>

---

</details>

| :books:  Remove columns in a sheet template |
|-|

<details><summary><bold><kbd>/sheet_template remove_column</kbd><br></bold></summary><p>Remove columns in a sheet template</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>&lt;columns&gt;</code> - <a href="arguments#listinteger">List<Integer></a><br />A list of whole numbers (comma separated)</p>

---

</details>

| :books:  Rename a sheet template |
|-|

<details><summary><bold><kbd>/sheet_template rename</kbd><br></bold></summary><p>Rename a sheet template</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

# Creating tabbed sheet

| :books:  Add a tab to a custom sheet... |
|-|

<details><summary><bold><kbd>/sheet_custom add_tab</kbd><br></bold></summary><p>Add a tab to a custom sheet<br />Tabs are named and are comprised of a selection alias (rows) and a sheet template (columns)<br />You must create a selection alias and sheet template first<br />Sheets must be generated/updated with the update command</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#customsheet">CustomSheet</a><br />A custom sheet name that has been created in this guild<br />Custom sheets have named tabs comprised of template-selection pairs<br /><code>&lt;tabName&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;select&gt;</code> - <a href="arguments#selectionalias">SelectionAlias</a><br />A selection alias name that has been created in this guild<br />Used to reference a list of nations or other entities that can be used in commands and sheets<br />If the command supports it, you can specify a new selection alias inline e.g. <code>nation:*,#land&gt;10</code><br /><code>&lt;columns&gt;</code> - <a href="arguments#sheettemplate">SheetTemplate</a><br />A sheet template name that has been created in this guild<br />Sheet templates are column formats for a sheet<br />Templates, each with a selection can be used to generate multi-tabbed spreadsheets<br />If the command supports it, you can specify a new template inline<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Update the tabs in a custom sheet and return the url... |
|-|

<details><summary><bold><kbd>/sheet_custom update</kbd><br></bold></summary><p>Update the tabs in a custom sheet and return the url<br />A sheet update may produce errors if a selection is no longer valid<br />Tabs in the google sheet which aren't registered will be ignored</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#customsheet">CustomSheet</a><br />A custom sheet name that has been created in this guild<br />Custom sheets have named tabs comprised of template-selection pairs</p>

---

</details>

## List and view custom sheets

| :books:  List custom sheets for this guild |
|-|

<details><summary><bold><kbd>/sheet_custom list</kbd><br></bold></summary><p>List custom sheets for this guild</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Get the google sheet url and view the tabs for a custom sheet, and their respective selection alias (rows) and sheet template (columns) |
|-|

<details><summary><bold><kbd>/sheet_custom view</kbd><br></bold></summary><p>Get the google sheet url and view the tabs for a custom sheet, and their respective selection alias (rows) and sheet template (columns)</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#customsheet">CustomSheet</a><br />A custom sheet name that has been created in this guild<br />Custom sheets have named tabs comprised of template-selection pairs</p>

---

</details>

## Remove a tab from a sheet

| :books:  Unregister a tab from a custom sheet... |
|-|

<details><summary><bold><kbd>/sheet_custom remove_tab</kbd><br></bold></summary><p>Unregister a tab from a custom sheet<br />The tab wont be deleted from the google sheet, but it will no longer be updated. You may manually delete it from the google sheet</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#customsheet">CustomSheet</a><br />A custom sheet name that has been created in this guild<br />Custom sheets have named tabs comprised of template-selection pairs<br /><code>&lt;tabName&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>