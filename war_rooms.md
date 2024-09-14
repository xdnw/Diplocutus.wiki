- War channels are for coordinating wars against a target or attacking enemy.
- One room is generated automatically by the bot per enemy (not per war).
- Sort into categories based on enemy city count (`warcat-c1-10`)
- Create rooms manually for a counter, or from a blitz sheet
- Messages mentioning the bot are shared with war rooms in allies' servers.
- War rooms close automatically when the war ends

# Known limitations

War rooms are only for registered alliances

Users must be registered with the bot: `/register nation: `

Guilds are limited to 500 channels

War rooms are only created if both attacker and defender are active members

# Enabling war rooms

Please ensure the can manage channels and create categories. 

If you would like to restrict bot permissions, you may manually create the warroom categories, and give the bot permission to manage only those categories.

`/settings_war_room enable_war_rooms enabled: true`

# Using a war server

Have war rooms in another server you are admin in (e.g. a milcom or coalition server)

Multiple servers can share the same war server

1. Disable war rooms in your main server: `/settings_war_room enable_war_rooms enabled: false`

2. Copy the guild id of the war server ([How To Obtain Guild Id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-))

3. In your main server, set the war server:

| :books:  The guild to defer war rooms to |
|-|

<details><summary><bold><kbd>/settings_war_room war_server</kbd><br></bold></summary><p>The guild to defer war rooms to</p><p><strong>Arguments:</strong></p><p><code>&lt;guild&gt;</code> - <a href="arguments#guild">Guild</a><br />A discord guild id. See: <a href="https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID"><a href="https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID">https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID</a></a></p>

---

</details>

4. Enable war rooms in the war server: `/settings_war_room enable_war_rooms enabled: true`

Set the `ALLIES` coalition in your war server: [Locutus/Wiki/coalitions](../wiki/coalitions)

# Creating a war room

It is recommended to create a test war room to ensure it is setup properly

| :books:  Create a war room... |
|-|

<details><summary><bold><kbd>/war room create</kbd><br></bold></summary><p>Create a war room<br />Add <code>-p</code> to ping users that are added<br />Add <code>-a</code> to skip adding users<br />Add <code>-f</code> to force create channels (if checks fail)<br />Add <code>-m</code> to send standard counter messages</p><p><strong>Arguments:</strong></p><p><code>&lt;enemy&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>&lt;attackers&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />Nations to counter with<br />Default: This guild's alliance nations<br />(A comma separated list of nations, alliances and filters)<br /><code>[max=3]</code> - <a href="arguments#int">int</a><br />Max number of nations to counter with<br />(A whole number)<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-w excludeWeakAttackers]</code> - <a href="arguments#boolean">boolean</a><br />Remove countering nations weaker than the enemy<br /><code>[-d requireDiscord]</code> - <a href="arguments#boolean">boolean</a><br />Remove countering nations NOT registered with Locutus<br /><code>[-o allowAttackersWithMaxOffensives]</code> - <a href="arguments#boolean">boolean</a><br />Show counters from nations at max offensive wars<br />i.e. They can counter when they finish a war<br /><code>[-p pingMembers]</code> - <a href="arguments#boolean">boolean</a><br />Ping the countering nations on discord<br /><code>[-a skipAddMembers]</code> - <a href="arguments#boolean">boolean</a><br />Do not add countering nations to a war room for the enemy<br /><code>[-m sendMail]</code> - <a href="arguments#boolean">boolean</a><br />Send counter message ingame to the nations countering</p>

---

</details>

e.g.

`/war room create enemy: Borg attackers: @User pingmembers: True sendmail: True`

See: [Locutus/Wiki/counters](../wiki/counters) for finding, or auto assigning counters

To manually set the category:

| :books:  Run this command in a war room to assign it to a category... |
|-|

<details><summary><bold><kbd>/war room setcategory</kbd><br></bold></summary><p>Run this command in a war room to assign it to a category<br /><code>!war room setcategory category:raid</code></p><p><strong>Arguments:</strong></p><p><code>&lt;category&gt;</code> - <a href="arguments#category">Category</a><br />The category to move this channel to<br />(A discord category name or mention)</p>

---

</details>

# War room pins

War rooms have an updating pin of the current war info

Use the war pin command to update the current one

| :books:  Update the pin in the current war room channel |
|-|

<details><summary><bold><kbd>/war room pin</kbd><br></bold></summary><p>Update the pin in the current war room channel</p><p><code>This command has no arguments</code></p>

---

</details>

Or use the war info command

| :books:  Show war info for a nation |
|-|

<details><summary><bold><kbd>/war info</kbd><br></bold></summary><p>Show war info for a nation</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>

# Manually closing war rooms

War rooms are automatically closed if all attackers, or the enemy is inactive, or if those wars are concluded

Manually close a rooom by deleting it, or using the command

| :books:  Close a war room, interview or embassy discord channel |
|-|

<details><summary><bold><kbd>/channel close current</kbd><br></bold></summary><p>Close a war room, interview or embassy discord channel</p><p><strong>Arguments:</strong></p><p><code>[-f forceDelete]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

Note: The channel close command can only close war rooms and interviews

# Force update/delete war rooms

| :books:  Sync and debug war rooms |
|-|

<details><summary><bold><kbd>/admin sync warrooms</kbd><br></bold></summary><p>Sync and debug war rooms</p><p><strong>Arguments:</strong></p><p><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Delete planning war rooms with no participants |
|-|

<details><summary><bold><kbd>/war room delete_planning</kbd><br></bold></summary><p>Delete planning war rooms with no participants</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Delete war rooms against the enemies specified |
|-|

<details><summary><bold><kbd>/war room delete_for_enemies</kbd><br></bold></summary><p>Delete war rooms against the enemies specified</p><p><strong>Arguments:</strong></p><p><code>&lt;enemy_rooms&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters</p>

---

</details>