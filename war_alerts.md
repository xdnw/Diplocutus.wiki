Create and configure alerts for:
- War declarations
- War status updates
- Espionage
- Target availability
- Militarization
- Activity

# Prerequisites

Register your alliance

`/settings_default registeralliance alliances: `

# War Declarations

## Defensive Wars

| :books:  The #channel to receive alerts for defensive wars... |
|-|

<details><summary><bold><kbd>/settings_war_alerts defense_war_channel</kbd><br></bold></summary><p>The #channel to receive alerts for defensive wars<br />Members and <code>MILCOM</code> are pinged for defensive wars<br />To set the <code>MILCOM</code> role, see: <code>/role setalias locutusrole: MILCOM discordrole:</code></p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

### Configure defensive wars

Set the milcom role to ping

`/role setalias locutusrole: MILCOM discordrole: @milcom`


---


| :books:  A nation filter to apply to limit what wars milcom gets pinged for. |
|-|

<details><summary><bold><kbd>/settings_war_alerts mention_milcom_filter</kbd><br></bold></summary><p>A nation filter to apply to limit what wars milcom gets pinged for.</p><p><strong>Arguments:</strong></p><p><code>&lt;value&gt;</code> - <a href="arguments#nationfilter">NationFilter</a><br />A comma separated list of filters (can include nations and alliances)</p>

---

</details>

| :books:  Whether to show defensive war alerts for allies (true/false) |
|-|

<details><summary><bold><kbd>/settings_war_alerts show_ally_defensive_wars</kbd><br></bold></summary><p>Whether to show defensive war alerts for allies (true/false)</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Whether to hide war alerts for applicants |
|-|

<details><summary><bold><kbd>/settings_war_alerts hide_applicant_wars</kbd><br></bold></summary><p>Whether to hide war alerts for applicants</p><p><strong>Arguments:</strong></p><p><code>&lt;value&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## Offensive wars

| :books:  The #channel to receive alerts for offensive wars... |
|-|

<details><summary><bold><kbd>/settings_war_alerts offensive_war_channel</kbd><br></bold></summary><p>The #channel to receive alerts for offensive wars<br />Members and <code>FOREIGN_AFFAIRS</code> role are pinged for Do Not Raid (DNR) violations<br />To set the <code>FOREIGN_AFFAIRS</code> role, see: <code>/role setalias locutusrole: FOREIGN_AFFAIRS discordrole:</code><br />Wars against inactive nones do not create alerts</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

### Configure offensive wars

Ping the foreign affairs role when there is a [Locutus/Wiki/do_not_raid](../wiki/do_not_raid) violation

`/role setalias locutusrole: FOREIGN_AFFAIRS discordrole: @foreign_affairs`


---


| :books:  Whether to show offensive war alerts for allies (true/false) |
|-|

<details><summary><bold><kbd>/settings_war_alerts show_ally_offensive_wars</kbd><br></bold></summary><p>Whether to show offensive war alerts for allies (true/false)</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# War Status Updates

## Win/Lose

| :books:  The #channel to post wars when our side loses a war |
|-|

<details><summary><bold><kbd>/settings_war_alerts lost_war_channel</kbd><br></bold></summary><p>The #channel to post wars when our side loses a war</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

| :books:  The #channel to post wars when our side wins a war (only includes actives) |
|-|

<details><summary><bold><kbd>/settings_war_alerts won_war_channel</kbd><br></bold></summary><p>The #channel to post wars when our side wins a war (only includes actives)</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

# Target alerts

## Enemy Leaving Beige Alerts

| :books:  The #channel to receive alerts when an enemy nation leaves beige... |
|-|

<details><summary><bold><kbd>/settings_beige_alerts enemy_alert_channel</kbd><br></bold></summary><p>The #channel to receive alerts when an enemy nation leaves beige<br />Requirements for receiving alerts:</p><ul><li>Must have the <code>ENEMY_ALERT</code> or <code>ENEMY_ALERT_OFFLINE</code> role</li><li>Be in range (score)</li><li>active in the past 24h- Have a free offensive war slot</li><li>Have at least 70% of the target's military</li><li>Are online, away, or DND on discord, or have the <code>ENEMY_ALERT_OFFLINE</code> role</li></ul><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

| :books:  The mode for the enemy alert channel to determine what alerts are posted and who is pinged... |
|-|

<details><summary><bold><kbd>/settings_beige_alerts enemy_alert_channel_mode</kbd><br></bold></summary><p>The mode for the enemy alert channel to determine what alerts are posted and who is pinged<br />Options:</p><ul><li>PING_USERS_IN_RANGE</li><li>PING_ROLE_IN_RANGE</li><li>PING_ROLE_ALL</li></ul><p><strong>Arguments:</strong></p><p><code>&lt;mode&gt;</code> - <a href="arguments#enemyalertchannelmode">EnemyAlertChannelMode</a><br />An alert mode for the ENEMY_ALERT_CHANNEL when enemies leave beige</p>

---

</details>

| :books:  A filter for enemies to alert on when they leave beige... |
|-|

<details><summary><bold><kbd>/settings_beige_alerts enemy_alert_filter</kbd><br></bold></summary><p>A filter for enemies to alert on when they leave beige<br />Defaults to <code>#active_m&lt;7200</code> (active in the past 5 days)</p><p><strong>Arguments:</strong></p><p><code>&lt;filter&gt;</code> - <a href="arguments#nationfilter">NationFilter</a><br />A comma separated list of filters (can include nations and alliances)</p>

---

</details>

#### Roles

`/role setalias locutusrole: ENEMY_ALERT discordrole: @member`

#### Opt out of enemy alerts:

`/alerts enemy optout`

## Raiding Beige Alerts (raid targets)

`/role setalias locutusrole: PROTECTION_ALERT discordrole: @member`

| :books:  The #channel to receive alerts when an enemy nation leaves beige... |
|-|

<details><summary><bold><kbd>/settings_beige_alerts enemy_alert_channel</kbd><br></bold></summary><p>The #channel to receive alerts when an enemy nation leaves beige<br />Requirements for receiving alerts:</p><ul><li>Must have the <code>ENEMY_ALERT</code> or <code>ENEMY_ALERT_OFFLINE</code> role</li><li>Be in range (score)</li><li>active in the past 24h- Have a free offensive war slot</li><li>Have at least 70% of the target's military</li><li>Are online, away, or DND on discord, or have the <code>ENEMY_ALERT_OFFLINE</code> role</li></ul><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

| :books:  Opt out of beige alerts |
|-|

<details><summary><bold><kbd>/alerts beige beigealertoptout</kbd><br></bold></summary><p>Opt out of beige alerts</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  View and test that the current automatic beige alert settings allow for notification |
|-|

<details><summary><bold><kbd>/alerts beige test_auto</kbd><br></bold></summary><p>View and test that the current automatic beige alert settings allow for notification</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Set the types of nations to receive automatic beige alerts for |
|-|

<details><summary><bold><kbd>/alerts beige beigealertmode</kbd><br></bold></summary><p>Set the types of nations to receive automatic beige alerts for</p><p><strong>Arguments:</strong></p><p><code>&lt;mode&gt;</code> - <a href="arguments#protectionalertmode">ProtectionAlertMode</a><br />A mode for receiving alerts when a nation leaves beige</p>

---

</details>

| :books:  Set a reminder for when a nation leaves beige or VM |
|-|

<details><summary><bold><kbd>/alerts beige beigealert</kbd><br></bold></summary><p>Set a reminder for when a nation leaves beige or VM</p><p><strong>Arguments:</strong></p><p><code>&lt;targets&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>[-s allowOutOfScore]</code> - <a href="arguments#boolean">boolean</a><br />Allow targets this much ns below your score range</p>

---

</details>

| :books:  Set the required amount of loot for automatic beige alerts... |
|-|

<details><summary><bold><kbd>/alerts beige beigealertrequiredloot</kbd><br></bold></summary><p>Set the required amount of loot for automatic beige alerts<br />Defaults to $15m</p><p><strong>Arguments:</strong></p><p><code>&lt;requiredLoot&gt;</code> - <a href="arguments#double">double</a><br />Require the target to have at least this much estimated loot<br />Resources are valued at weekly market average prices<br />(A decimal number)</p>

---

</details>

| :books:  Only get the automatic beige alerts if you have the online status on discord... |
|-|

<details><summary><bold><kbd>/alerts beige beigealertrequiredstatus</kbd><br></bold></summary><p>Only get the automatic beige alerts if you have the online status on discord<br />Note: You will still receive alerts for targets you have subscribed to via <code>!alerts beige beigereminders</code></p><p><strong>Arguments:</strong></p><p><code>&lt;status&gt;</code> - <a href="arguments#beigealertrequiredstatus">BeigeAlertRequiredStatus</a><br />A discord status for receiving alerts when a nation leaves beige</p>

---

</details>

| :books:  List your current beige reminders |
|-|

<details><summary><bold><kbd>/alerts beige beigereminders</kbd><br></bold></summary><p>List your current beige reminders</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Remove your beige reminders |
|-|

<details><summary><bold><kbd>/alerts beige removebeigereminder</kbd><br></bold></summary><p>Remove your beige reminders</p><p><strong>Arguments:</strong></p><p><code>&lt;nationsToRemove&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters</p>

---

</details>

| :books:  Allow receiving automatic beige alerts a certain nation score below your current war range |
|-|

<details><summary><bold><kbd>/alerts beige setbeigealertscoreleeway</kbd><br></bold></summary><p>Allow receiving automatic beige alerts a certain nation score below your current war range</p><p><strong>Arguments:</strong></p><p><code>&lt;scoreLeeway&gt;</code> - <a href="arguments#double">double</a><br />A decimal number</p>

---

</details>

# Militarization

| :books:  The #channel to receive alerts for activity (e.g. pre blitz) |
|-|

<details><summary><bold><kbd>/settings_orbis_alerts activity_alerts</kbd><br></bold></summary><p>The #channel to receive alerts for activity (e.g. pre blitz)</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

# Login Alerts

| :books:  Get an alert on discord when a target logs in within the next 5 days... |
|-|

<details><summary><bold><kbd>/alerts login</kbd><br></bold></summary><p>Get an alert on discord when a target logs in within the next 5 days<br />Useful if you want to know when they might defeat you in war or perform an attack</p><p><strong>Arguments:</strong></p><p><code>&lt;target&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>[-w doNotRequireWar]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>