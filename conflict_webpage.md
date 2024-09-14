Live at: <https://wars.locutus.link/>

Browse featured Alliance Vs Alliance conflicts and statistics
For fine grained war stats, please use other bot commands


# Listing featured

| :books:  Get a list of the conflicts in the database |
|-|

<details><summary><bold><kbd>/conflict list</kbd><br></bold></summary><p>Get a list of the conflicts in the database</p><p><strong>Arguments:</strong></p><p><code>[-i includeInactive]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Viewing conflict attributes on discord

| :books:  View a conflict's configured information |
|-|

<details><summary><bold><kbd>/conflict info</kbd><br></bold></summary><p>View a conflict's configured information</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;showParticipants&gt;</code> - <a href="arguments#boolean">boolean</a><br /><code>[-d hideDeleted]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-i showIds]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Creating a personal conflict (non featured)

| :books:  Create a temporary conflict between two coalitions... |
|-|

<details><summary><bold><kbd>/conflict create_temp</kbd><br></bold></summary><p>Create a temporary conflict between two coalitions<br />Conflict is not auto updated</p><p><strong>Arguments:</strong></p><p><code>&lt;col1&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />A comma separated list of alliances<br /><code>&lt;col2&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br /><code>&lt;start&gt;</code> - <a href="arguments#longtimestamp">long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>[end]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br /><code>[-g includeGraphs]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Website Administration

!! ONLY AVAILABLE TO SITE MODERATORS !!

Note: Conflicts created within the bot may NOT be automatically pushed to the site. See the sync command below

Your browser may cache site data. To disable caching in chrome:

1. Press `F12` or `Ctrl + Shift + i`. Press `Command + Option+i` if you’re using MacOS.
2. When the console appears, click on the `Network` tab and then tick the `Disable Cache` checkbox

## Importing conflicts / Website sync

Use `*` for arguments accepting `Set<Conflict>` to specify ALL featured conflicts

| :books:  Bulk import conflict data from multiple sources... |
|-|

<details><summary><bold><kbd>/conflict sync multiple_sources</kbd><br></bold></summary><p>Bulk import conflict data from multiple sources<br />Including ctowned, wiki, graph data, alliance names or ALL<br />This does not push the data to the site unless <code>all</code> is used</p><p><strong>Arguments:</strong></p><p><code>[-c ctowned]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-g graphData]</code> - <a href="arguments#setconflict">Set<Conflict></a><br />The name of a stored conflict between two coalitions<br /><code>[-s all]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Recalculate the table data for a set of conflicts... |
|-|

<details><summary><bold><kbd>/conflict sync recalculate_tables</kbd><br></bold></summary><p>Recalculate the table data for a set of conflicts<br />This does not push the data to the site</p><p><strong>Arguments:</strong></p><p><code>&lt;conflicts&gt;</code> - <a href="arguments#setconflict">Set<Conflict></a><br />The name of a stored conflict between two coalitions</p>

---

</details>

| :books:  Recalculate the graph data for a set of conflicts... |
|-|

<details><summary><bold><kbd>/conflict sync recalculate_graphs</kbd><br></bold></summary><p>Recalculate the graph data for a set of conflicts<br />This does not push the data to the site</p><p><strong>Arguments:</strong></p><p><code>&lt;conflicts&gt;</code> - <a href="arguments#setconflict">Set<Conflict></a><br />The name of a stored conflict between two coalitions</p>

---

</details>

## Manually Creating/Deleting a conflict

| :books:  Manually create an ongoing conflict between two coalitions... |
|-|

<details><summary><bold><kbd>/conflict create</kbd><br></bold></summary><p>Manually create an ongoing conflict between two coalitions<br />Use <code>-1</code> for end date to specify no end date</p><p><strong>Arguments:</strong></p><p><code>&lt;category&gt;</code> - <a href="arguments#conflictcategory">ConflictCategory</a><br />The category for a conflict<br /><code>&lt;coalition1&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />A comma separated list of alliances<br /><code>&lt;coalition2&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br /><code>&lt;start&gt;</code> - <a href="arguments#longtimestamp">long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>&lt;end&gt;</code> - <a href="arguments#longtimestamp">long[Timestamp]</a><br /><code>[-n conflictName]</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

| :books:  Delete a conflict from the database... |
|-|

<details><summary><bold><kbd>/conflict delete</kbd><br></bold></summary><p>Delete a conflict from the database<br />Does not push changes to the website</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## Configuring a conflict

### Start/End date

You may need to run `/conflict sync website conflicts:  upload_graph: true reinitialize_wars: true` after changing the start/end date

| :books:  Set the start date for a conflict... |
|-|

<details><summary><bold><kbd>/conflict edit start</kbd><br></bold></summary><p>Set the start date for a conflict<br />Use a value of <code>-1</code> to specify no start date (if prividing an alliance)<br />This does not push the data to the site</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;time&gt;</code> - <a href="arguments#longtimestamp">long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>[-a alliance]</code> - <a href="arguments#dballiance">DBAlliance</a><br />An alliance name id or url</p>

---

</details>

| :books:  Set the end date for a conflict... |
|-|

<details><summary><bold><kbd>/conflict edit end</kbd><br></bold></summary><p>Set the end date for a conflict<br />Use a value of <code>-1</code> to specify no end date<br />This does not push the data to the site</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;time&gt;</code> - <a href="arguments#longtimestamp">long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>[-a alliance]</code> - <a href="arguments#dballiance">DBAlliance</a><br />Only set the end date for a single alliance<br />(An alliance name id or url)</p>

---

</details>

### Add/Remove Alliance from a conflict

You may need to run `/conflict sync website conflicts:  upload_graph: true reinitialize_wars: true` after changing the belligerents

| :books:  Add a set of alliances to a conflict... |
|-|

<details><summary><bold><kbd>/conflict alliance add</kbd><br></bold></summary><p>Add a set of alliances to a conflict<br />This does NOT update conflict stats</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;alliances&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />A comma separated list of alliances<br /><code>[-col1 isCoalition1]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-col2 isCoalition2]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Remove a set of alliances from a conflict... |
|-|

<details><summary><bold><kbd>/conflict alliance remove</kbd><br></bold></summary><p>Remove a set of alliances from a conflict<br />This does NOT update conflict stats</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;alliances&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />A comma separated list of alliances</p>

---

</details>

#### Individual alliance start/end dates

Use `-1` for the start/end date to match the conflict start/end date

You may need to run `/conflict sync website conflicts:  upload_graph: true reinitialize_wars: true` after changing the start/end date

`/conflict edit start conflict: <conflict> time: <time> alliance: <alliance>`

`/conflict edit end conflict: <conflict> time: <time> alliance: <alliance>`

### Attributes

| :books:  Set the name of a conflict, or the name of a conflict's coalition |
|-|

<details><summary><bold><kbd>/conflict edit rename</kbd><br></bold></summary><p>Set the name of a conflict, or the name of a conflict's coalition</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;name&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>[-col1 isCoalition1]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-col2 isCoalition2]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Sets the wiki page for a conflict |
|-|

<details><summary><bold><kbd>/conflict edit wiki</kbd><br></bold></summary><p>Sets the wiki page for a conflict</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;url&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

| :books:  Sets the wiki page for a conflict |
|-|

<details><summary><bold><kbd>/conflict edit status</kbd><br></bold></summary><p>Sets the wiki page for a conflict</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;status&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

| :books:  Sets the wiki page for a conflict |
|-|

<details><summary><bold><kbd>/conflict edit casus_belli</kbd><br></bold></summary><p>Sets the wiki page for a conflict</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;casus_belli&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

| :books:  Sets the wiki page for a conflict |
|-|

<details><summary><bold><kbd>/conflict edit category</kbd><br></bold></summary><p>Sets the wiki page for a conflict</p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - <a href="arguments#conflict">Conflict</a><br />The name of a stored conflict between two coalitions<br /><code>&lt;category&gt;</code> - <a href="arguments#conflictcategory">ConflictCategory</a><br />The category for a conflict</p>

---

</details>

## Pushing stats to webpage

This does NOT create any new conflicts within the bot, only updating the site with the conflicts that already exist

Note: To recalculate conflict stats before updating the site, set `reloadWars: True` with the command below

If `includeGraphs` is false, the graph pages will not be updated

### Updating ALL conflicts

`/conflict sync website conflicts: * upload_graph: true`

### Updating a specific conflict

The conflict ID is in the conflict URL

Set `reinitialize_wars` or `reinitialize_graphs` to fully recalculate table and graph data before uploading

`/conflict sync website conflicts: 1234 upload_graph: true`

# Filtering Featured Conflicts

Conflicts have an id (in the url), as well as an creator (discord guild)

You add `guilds` or `conflict ids` that are shown on the main webpage when your discord guild is selected on the website

| :books:  Configure the guilds and conflict ids that will be featured by this guild... |
|-|

<details><summary><bold><kbd>/conflict featured add_rule</kbd><br></bold></summary><p>Configure the guilds and conflict ids that will be featured by this guild<br />By default all conflicts are featured<br />Specify either a set of conflicts, or a guild to feature all conflicts from that guild</p><p><strong>Arguments:</strong></p><p><code>[conflicts]</code> - <a href="arguments#setconflict">Set<Conflict></a><br />The name of a stored conflict between two coalitions<br /><code>[guild]</code> - <a href="arguments#guild">Guild</a><br />A discord guild id. See: <a href="https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID"><a href="https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID">https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID</a></a></p>

---

</details>

| :books:  Configure the guilds and conflict ids that will be featured by this guild... |
|-|

<details><summary><bold><kbd>/conflict featured remove_rule</kbd><br></bold></summary><p>Configure the guilds and conflict ids that will be featured by this guild<br />By default all conflicts are featured<br />Specify either a set of conflicts, or a guild to feature all conflicts from that guild</p><p><strong>Arguments:</strong></p><p><code>[conflicts]</code> - <a href="arguments#setconflict">Set<Conflict></a><br />The name of a stored conflict between two coalitions<br /><code>[guild]</code> - <a href="arguments#guild">Guild</a><br />A discord guild id. See: <a href="https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID"><a href="https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID">https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID</a></a></p>

---

</details>

| :books:  List the ruleset for which conflicts are featured by this guild (if any are set)... |
|-|

<details><summary><bold><kbd>/conflict featured list_rules</kbd><br></bold></summary><p>List the ruleset for which conflicts are featured by this guild (if any are set)<br />This consists of a list of either guilds that created the conflict, or individual conflicts</p><p><code>This command has no arguments</code></p>

---

</details>

# Purging unused conflicts from the website

When a conflict is deleted via command, it will be removed from the conflict list page, but remains accessible via direct url

These conflicts as well as user generated conflicts can be purged in bulk

| :books:  Purge permenent conflicts that aren't in the database |
|-|

<details><summary><bold><kbd>/conflict purge featured</kbd><br></bold></summary><p>Purge permenent conflicts that aren't in the database</p><p><strong>Arguments:</strong></p><p><code>[olderThan]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Purge permenent conflicts on the website that aren't in the database |
|-|

<details><summary><bold><kbd>/conflict purge user_generated</kbd><br></bold></summary><p>Purge permenent conflicts on the website that aren't in the database</p><p><strong>Arguments:</strong></p><p><code>&lt;olderThan&gt;</code> - <a href="arguments#longtimestamp">long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>