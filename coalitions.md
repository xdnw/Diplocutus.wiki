- In built coalitions have functionality, such as for do not raid, or banking.
- Create custom coalitions for your own use.
- Mention coalitions in commands using `~coalitionName` e.g.

`/who nationoralliances: ~coalitionName,#position>1`

# In built coalitions

- DNR: `Alliances to inclide members and applicants in the Do Not Raid list`
- DNR_MEMBER: `Alliances to include members of in the Do Not Raid list`
- CAN_RAID: `Alliances to not include in the Do Not Raid list`
- FA_FIRST: `Alliances to e.g. request peace before countering`
- CAN_RAID_INACTIVE: `Alliances to not include inactives in the Do Not Raid list`
- COUNTER: `Alliances to always counter`
- IGNORE_FA: `Alliances to not ping fa for`
- ENEMIES: `Enemies`
- ALLIES: `Allies`
- MASKED_ALLIANCES: `Additional alliances to mask with `/role autoassign` (if alliance masking is enabled)`
- TRACK_DEPOSITS: `Alliances to track the deposits of`
- UNTRACKED: `Dont track war alerts from these alliances`
- WHITELISTED: `Is whitelisted to use Bot commands (root admin)`
- MANAGE_CONFLICTS: `Users with MILCOM role in this coalition can manage the featured conflicts`

# Adding to in-built coalition

`/coalition add alliances: AA:Rose coalitionname: ALLIES`

# Listing your current coalitions

| :books:  List the bot coalitions |
|-|

<details><summary><bold><kbd>/coalition list</kbd><br></bold></summary><p>List the bot coalitions</p><p><strong>Arguments:</strong></p><p><code>[filter]</code> - <a href="arguments#string">String</a><br />Only list alliances or guilds containing this filter<br />(A single line of text)<br /><code>[-i listIds]</code> - <a href="arguments#boolean">boolean</a><br />List the alliance and guild ids instead of names<br /><code>[-d ignoreDeleted]</code> - <a href="arguments#boolean">boolean</a><br />Ignore deleted alliances</p>

---

</details>

# Removing a coalition

## Removing a single alliance

`/coalition remove alliances: AA:Rose coalitionname: ALLIES`

## Removing an entire coalition

`/coalition delete coalitionname: ALLIES`

# Creating a custom coaltion

`/coalition create alliances: AA:Camelot,AA:Aurora coalitionname: big_bois`

# Generating a coalition from treaty web

| :books:  Generate a named coalition by the treaty web of an alliance |
|-|

<details><summary><bold><kbd>/coalition generate</kbd><br></bold></summary><p>Generate a named coalition by the treaty web of an alliance</p><p><strong>Arguments:</strong></p><p><code>&lt;coalition&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;rootAlliance&gt;</code> - <a href="arguments#dballiance">DBAlliance</a><br />An alliance name id or url<br /><code>[topX=80]</code> - <a href="arguments#int">int</a><br />Include only the top alliances<br />(A whole number)</p>

---

</details>

# Using guilds in coalitions

Guilds will resolve to their currently registered alliance when used in nation or alliance commands

e.g. Offshores which frequently change alliance, but may have the same guild

Copy and use the guild id in the coalition commands above: [How To Obtain Guild Id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

# See also

- [Locutus/Wiki/do_not_raid](../wiki/do_not_raid)