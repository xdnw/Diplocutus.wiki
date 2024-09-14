Set user nicknames.

Automatically add and remove discord roles:
- Applicant and member roles
- Set city range roles (e.g. `c1-10`, `c11+`)
- Tax bracket roles (e.g. `25/25`)
- Specific or top alliance name roles
- Sync roles (e.g. for a coalition or milcom server)

# Prerequisites

Configure your role aliases, as seen on the [Locutus/Wiki/setup](../wiki/setup) page.

## Alliance, City, Tax related roles

Have an alliance set OR delegate to a server with an alliance OR set the `allies` coalition (and no alliance set)

- `/settings_default registeralliance`

- `/settings_default delegate_server`

- `/coalition add`

# Nicknames

| :books:  Options: { FALSE,LEADER,NATION,DISCORD,NICKNAME }... |
|-|

<details><summary><bold><kbd>/settings_role autonick</kbd><br></bold></summary><p>Options: { FALSE,LEADER,NATION,DISCORD,NICKNAME }<br />See also: &lt;/role clearnicks:1283177442533441545&gt;</p><p><strong>Arguments:</strong></p><p><code>&lt;mode&gt;</code> - <a href="arguments#autonickoption">AutoNickOption</a><br />Mode for automatically giving discord nicknames</p>

---

</details>

| :books:  Clear all nicknames on discord |
|-|

<details><summary><bold><kbd>/role clearnicks</kbd><br></bold></summary><p>Clear all nicknames on discord</p><p><strong>Arguments:</strong></p><p><code>[undo]</code> - <a href="arguments#boolean">Boolean</a><br />Undo the last recent use of this command</p>

---

</details>

# Verified roles

Give a role to all nations registered with the bot using `/register`

`/role setalias locutusrole: REGISTERED discordrole: @registered`

# Manually running the autorole task

### For all users

`/role autoassign`

### For a single user

`/role autorole member: @user`

# Alliance Name Roles

Options
- FALSE: `No roles given`
- ALL: `Alliance roles created for all (see: `AUTOROLE_TOP_X`)`
- ALLIES: `Alliance roles created for allies (see: `allies` coalition)`

`/settings_role autorole_alliances mode: ALL`

| :books:  The ingame rank required to get an alliance role.... |
|-|

<details><summary><bold><kbd>/settings_role autorole_alliance_rank</kbd><br></bold></summary><p>The ingame rank required to get an alliance role.<br />Default: member<br />Options: { NONE,APPLICANT,MEMBER,LEADER }</p><p><strong>Arguments:</strong></p><p><code>&lt;allianceRank&gt;</code> - <a href="arguments#rank">Rank</a><br />One of the default in-game position levels</p>

---

</details>

### Give alliance name roles to the top alliances (or set it to 0)

| :books:  The number of top alliances to provide roles for, defaults to `0`... |
|-|

<details><summary><bold><kbd>/settings_role autorole_top_x</kbd><br></bold></summary><p>The number of top alliances to provide roles for, defaults to <code>0</code><br />Alliances added to <code>MASKED_ALLIANCES:</code>Additional alliances to mask with <code>/role autoassign</code> (if alliance masking is enabled)`` are still included outside this range</p><p><strong>Arguments:</strong></p><p><code>&lt;topScoreRank&gt;</code> - <a href="arguments#integer">Integer</a><br />A whole number</p>

---

</details>

### Add specific alliances

`/coalition add alliances:  coalitionname: MASKED_ALLIANCES`

## Clear alliance roles

Options
- UNUSED: `Alliance name roles which have no members`
- ALLIANCE: `All alliance name roles`
- DELETED_ALLIANCES: `Alliance name roles with no valid in-game alliance`
- INACTIVE_ALLIANCES: `Alliance name roles with no active members`
- NOT_ALLOW_LISTED: `Alliance name roles not in the allow list (defined by settings:`AUTOROLE_ALLIANCES,AUTOROLE_TOP_X` and coalition:`MASKED_ALLIANCES``
- NON_MEMBERS: `Users who are not in the alliance in-game`
- NON_ALLIES: `Users who are not in the alliance, or the `allies` / `offshore` coalition in-game`

`/role clearallianceroles type: `

# Applicant / Member roles

Register your alliance:

`/settings_default registeralliance alliances: `

Create the roles on discord:

`/role setalias locutusrole: APPLICANT discordrole: @applicant`

`/role setalias locutusrole: MEMBER discordrole: @member`

Enable auto role for member and applicant:

`/settings_role autorole_members enabled: true`

# City Range roles

Create a discord role.
All city name roles start with `c`, and are inclusive:
- To create range, use a dash: `c1-10`
- For a single city count, use a number: `c11`
- For a range to infinity, use a plus: `c12+`

Overlapping ranges are not supported. Run the auto role command to assign.

# Tax roles

Ensure you have provided your api key

`/settings_default registerapikey apikeys: `

To create and assign a tax role:
- Create a discord role named as the tax rate, i.e. `25/25`.
- Run the auto role command.

No other formats are currently supported.

# Conditional roles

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
Use `/role autoassign` to auto assign

| :books:  Auto assign roles based on conditions... |
|-|

<details><summary><bold><kbd>/settings_role addconditionalrole</kbd><br></bold></summary><p>Auto assign roles based on conditions<br />See: <a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders">https://github.com/xdnw/diplocutus/wiki/nation_placeholders</a></a><br />Accepts a list of filters to a role.<br />In the form:</p><pre>#land<10:@someRole<br>#land>=10:@otherRole<br></pre><p>Use <code>*</code> as the filter to match all nations.<br />Only alliance members can be given roles<br />Use &lt;/role autoassign:1283177442533441545&gt; to auto assign</p><p><strong>Arguments:</strong></p><p><code>&lt;filter&gt;</code> - <a href="arguments#nationfilter">NationFilter</a><br />A comma separated list of filters (can include nations and alliances)<br /><code>&lt;role&gt;</code> - <a href="arguments#role">Role</a><br />A discord role name or mention</p>

---

</details>

# Sync roles

Give the aliased bot roles to all members based on the roles they have in their respective alliance server

This cannot be enabled on an alliance server, and is intended for coalitions

Set the allies coalition:

`/coalition add alliances:  coalitionname: ALLIES`

`/coalition list`

Enable ally gov roles:

`/settings_role autorole_ally_gov enabled: true`

Specify the roles

| :books:  List of roles to autorole from ally servers... |
|-|

<details><summary><bold><kbd>/settings_role autorole_ally_roles</kbd><br></bold></summary><p>List of roles to autorole from ally servers<br />(this is intended for coalition servers to give gov roles to allies)</p><p><strong>Arguments:</strong></p><p><code>&lt;roles&gt;</code> - <a href="arguments#setroles">Set<Roles></a><br />A comma separated list of bot Roles</p>

---

</details>

# Bulk role add/remove

Bulk add/remove a specific role

| :books:  Add or remove a role from a set of members on discord |
|-|

<details><summary><bold><kbd>/role mask</kbd><br></bold></summary><p>Add or remove a role from a set of members on discord</p><p><strong>Arguments:</strong></p><p><code>&lt;members&gt;</code> - <a href="arguments#setmember">Set<Member></a><br />A comma separated list of discord user mentions, or if a nation name, id or url if they are registered<br /><code>&lt;role&gt;</code> - <a href="arguments#role">Role</a><br />A discord role name or mention<br /><code>&lt;value&gt;</code> - <a href="arguments#boolean">boolean</a><br /><code>[-r toggleMaskFromOthers]</code> - <a href="arguments#boolean">boolean</a><br />If the role should be added or removed from all other members<br />If <code>value</code> is true, the role will be removed, else added</p>

---

</details>

Bulk add/remove multiple roles via a sheet

| :books:  Add or remove a role from a set of members on discord based on a spreadsheet... |
|-|

<details><summary><bold><kbd>/role mask_sheet</kbd><br></bold></summary><p>Add or remove a role from a set of members on discord based on a spreadsheet<br />By default only roles will be added, specify <code>removeRoles</code> to remove roles from users not assigned the role in the sheet<br />Specify <code>listMissing</code> to list nations that are not assigned a role in the sheet<br />Columns:</p><ul><li><code>nation</code>, <code>leader</code>, <code>user</code>, <code>member</code> (at least one)</li><li><code>role</code>, <code>role1</code>, <code>roleN</code> (multiple, or use comma separated values in one cell)</li></ul><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-u removeRoles]</code> - <a href="arguments#setrole">Set<Role></a><br />Remove these roles from users not assigned the role in the sheet<br />(A comma separated list of discord role names or mentions)<br /><code>[-ra removeAll]</code> - <a href="arguments#boolean">boolean</a><br />Remove all roles mentioned in the sheet<br /><code>[-ln listMissing]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />List nations that are not assigned a role in the sheet<br />(A comma separated list of nations, alliances and filters)<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# See also

[Locutus/Wiki/self_roles](../wiki/self_roles)