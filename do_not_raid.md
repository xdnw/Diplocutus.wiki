Mark an alliance's members or applicants as Do Not Raid (DNR). Ping `FOREIGN_AFFAIRS` for violations.Prevent DNR nations appearing in war and raid find commands, as well as target alerts.
Set the DNR by alliance rank or activity

# Violation Alerts

## Member violations

Set the `FOREIGN_AFFAIRS` role to be pinged for violations

`/role setalias locutusrole: FOREIGN_AFFAIRS discordrole: @foreign_affairs`

Members will be pinged in offensive war channel and sent an ingame mail if they violate the dnr

See: [Locutus/Wiki/war_alerts](../wiki/war_alerts)

# Ignore another alliance's violations

Alliances to not ping fa for

`/coalition create alliances: AA:Camelot coalitionname: IGNORE_FA`

# Ping milcom for an alliances violations

Alliances to always counter

`/coalition create alliances: AA:Guardian coalitionname: COUNTER`

# Instruct FA to attempt peace

Alliances to e.g. request peace before countering

`/coalition create alliances: AA:Arrgh coalitionname: FA_FIRST`

# Set DNR to top alliances

| :books:  The number of top alliances to include in the Do Not Raid (DNR) list... |
|-|

<details><summary><bold><kbd>/settings_foreign_affairs do_not_raid_top_x</kbd><br></bold></summary><p>The number of top alliances to include in the Do Not Raid (DNR) list<br />Members are not permitted to declare on members of these alliances or their direct allies<br />Results in the DNR will be excluded from commands, and will alert Foreign Affairs if violated<br />Defaults to <code>0</code></p><p><strong>Arguments:</strong></p><p><code>&lt;topAllianceScore&gt;</code> - <a href="arguments#integer">Integer</a><br />A whole number</p>

---

</details>

# Check the DNR

`/coalition list filter: dnr`

| :books:  Check if declaring war on a nation is allowed by the guild's Do Not Raid (DNR) settings |
|-|

<details><summary><bold><kbd>/war dnr</kbd><br></bold></summary><p>Check if declaring war on a nation is allowed by the guild's Do Not Raid (DNR) settings</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>

# DNR an alliance and its applicants

`/coalition create alliances: AA:Rose coalitionname: DNR`

# Remove an alliance from the DNR coalition

`/coalition remove alliances: AA:Eclipse coalitionname: DNR`

If they are not added, but are DNR by `DO_NOT_RAID_TOP_X`:

`/coalition create alliances: AA:Rose coalitionname: CAN_RAID`

Exclude inactives (1w):

`/coalition create alliances: AA:Rose coalitionname: CAN_RAID_INACTIVE`

Note: Adding to `ENEMIES` will also exclude them from the DNR

# DNR only members

Use the coalition `DNR_MEMBER` to only add members to the DNR

`/coalition create alliances: AA:The Knights Radiant coalitionname: DNR_MEMBER`

# DNR only inactive

Add a time difference to the coalition name, like so: `DNR_1w` or `DNR_MEMBER_30d`

`/coalition create alliances: AA:Aurora coalitionname: DNR_1w`

# See also

You can also add DNR information to the war declaration message in-game on your alliance management page