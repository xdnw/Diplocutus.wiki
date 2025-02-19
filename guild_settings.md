This page lists all the settings that can be set on a guild.
    To view a setting:


| :books:  Configure any alliance or guild settings |
|-|

<details><summary><bold><kbd>/settings info</kbd><br></bold></summary><p>Configure any alliance or guild settings</p><p><strong>Arguments:</strong></p><p><code>[key]</code> - <a href="arguments#guildsetting">GuildSetting</a><br />The setting to change or view<br />(Bot guild settings)<br /><code>[value]</code> - <a href="arguments#stringtextarea">String[TextArea]</a><br />The value to set the setting to<br />(A single line of text)<br /><code>[-a listAll]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

To delete a setting

| :books:  Delete an alliance or guild setting |
|-|

<details><summary><bold><kbd>/settings delete</kbd><br></bold></summary><p>Delete an alliance or guild setting</p><p><strong>Arguments:</strong></p><p><code>&lt;key&gt;</code> - <a href="arguments#guildsetting">GuildSetting</a><br />Bot guild settings</p>

---

</details>

---

### Categories
- [DEFAULT](#category-default)
- [FOREIGN_AFFAIRS](#category-foreign_affairs)
- [WAR_ALERTS](#category-war_alerts)
- [PROTECTION_ALERTS](#category-protection_alerts)
- [GAME_ALERTS](#category-game_alerts)
- [WAR_ROOM](#category-war_room)
- [BANK_ACCESS](#category-bank_access)
- [BANK_INFO](#category-bank_info)
- [TAX](#category-tax)
- [AUDIT](#category-audit)
- [ROLE](#category-role)
- [REWARD](#category-reward)
- [RECRUIT](#category-recruit)
- [INTERVIEW](#category-interview)
- [BOUNTY](#category-bounty)
- [ARTIFICIAL_INTELLIGENCE](#category-artificial_intelligence)


---

# Settings
## Category DEFAULT

### `ALLIANCE_ID`
type: `Set<Integer>`

category: `DEFAULT`

Desc:
```
Your alliance id
```

commands:
- `/settings_default registeralliance`



---

### `API_KEY`
type: `List<ApiKey>`

category: `DEFAULT`

Desc:
```
API key found at the bottom of: <https://diplomacyandstrife.com/account/>
Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)
Needed for alliance functions and information access, such as calculating resource dispersal, sending mail
![Api Key Example](https://raw.githubusercontent.com/xdnw/Diplocutus/master/src/main/resources/img/apikey.png)
```

commands:
- `/settings_default registerapikey`



---

### `DELEGATE_SERVER`
type: `Map<Integer, Long>`

category: `DEFAULT`

Desc:
```
The guild to delegate unset settings to
```

commands:
- `/settings_default delegate_server`



---

## Category FOREIGN_AFFAIRS

### `ALLIANCE_CREATE_ALERTS`
type: `MessageChannel`

category: `FOREIGN_AFFAIRS`

Desc:
```
The #channel to receive alerts for alliance creation
```

commands:
- `/settings_foreign_affairs alliance_create_alerts`



---

### `DO_NOT_RAID_TOP_X`
type: `Integer`

category: `FOREIGN_AFFAIRS`

Desc:
```
The number of top alliances to include in the Do Not Raid (DNR) list
Members are not permitted to declare on members of these alliances or their direct allies
Results in the DNR will be excluded from commands, and will alert Foreign Affairs if violated
Defaults to `0`
```

commands:
- `/settings_foreign_affairs do_not_raid_top_x`



---

### `EMBASSY_CATEGORY`
type: `Category`

category: `FOREIGN_AFFAIRS`

Desc:
```
The name or id of the CATEGORY you would like embassy channels created in (for </embassy:1334801695330275341>)
```

commands:
- `/settings_foreign_affairs embassy_category`



---

### `FA_SERVER`
type: `GuildDB`

category: `FOREIGN_AFFAIRS`

Desc:
```
The guild to defer coalitions to
```

commands:
- `/settings_foreign_affairs fa_server`



---

### `TREATY_ALERTS`
type: `MessageChannel`

category: `FOREIGN_AFFAIRS`

Desc:
```
The #channel to receive alerts for treaty changes
```

commands:
- `/settings_foreign_affairs treaty_alerts`



---

## Category WAR_ALERTS

### `DEFENSE_WAR_CHANNEL`
type: `MessageChannel`

category: `WAR_ALERTS`

Desc:
```
The #channel to receive alerts for defensive wars
Members and `MILCOM` are pinged for defensive wars
To set the `MILCOM` role, see: `/role setalias locutusrole: MILCOM discordrole: `
```

commands:
- `/settings_war_alerts defense_war_channel`



---

### `HIDE_APPLICANT_WARS`
type: `Boolean`

category: `WAR_ALERTS`

Desc:
```
Whether to hide war alerts for applicants
```

commands:
- `/settings_war_alerts hide_applicant_wars`



---

### `LOST_WAR_CHANNEL`
type: `MessageChannel`

category: `WAR_ALERTS`

Desc:
```
The #channel to post wars when our side loses a war
```

commands:
- `/settings_war_alerts lost_war_channel`



---

### `MENTION_MILCOM_COUNTERS`
type: `Boolean`

category: `WAR_ALERTS`

Desc:
```
If the MILCOM role is pinged for defensive wars that are counters
```

commands:
- `/settings_war_alerts mention_milcom_counters`



---

### `MENTION_MILCOM_FILTER`
type: `NationFilter`

category: `WAR_ALERTS`

Desc:
```
A nation filter to apply to limit what wars milcom gets pinged for. 
```

commands:
- `/settings_war_alerts mention_milcom_filter`



---

### `OFFENSIVE_WAR_CHANNEL`
type: `MessageChannel`

category: `WAR_ALERTS`

Desc:
```
The #channel to receive alerts for offensive wars
Members and `FOREIGN_AFFAIRS` role are pinged for Do Not Raid (DNR) violations
To set the `FOREIGN_AFFAIRS` role, see: `/role setalias locutusrole: FOREIGN_AFFAIRS discordrole: `
Wars against inactive nones do not create alerts
```

commands:
- `/settings_war_alerts offensive_war_channel`



---

### `SHOW_ALLY_DEFENSIVE_WARS`
type: `Boolean`

category: `WAR_ALERTS`

Desc:
```
Whether to show defensive war alerts for allies (true/false)
```

commands:
- `/settings_war_alerts show_ally_defensive_wars`



---

### `SHOW_ALLY_OFFENSIVE_WARS`
type: `Boolean`

category: `WAR_ALERTS`

Desc:
```
Whether to show offensive war alerts for allies (true/false)
```

commands:
- `/settings_war_alerts show_ally_offensive_wars`



---

### `WAR_ROOM_FILTER`
type: `NationFilter`

category: `WAR_ALERTS`

Desc:
```
A an additional filter to limit which nations are allowed for a war room.
War rooms are only created and maintained when attacker and defender match this filter

```

commands:
- `/settings_war_alerts war_room_filter`



---

### `WON_WAR_CHANNEL`
type: `MessageChannel`

category: `WAR_ALERTS`

Desc:
```
The #channel to post wars when our side wins a war (only includes actives)
```

commands:
- `/settings_war_alerts won_war_channel`



---

## Category PROTECTION_ALERTS

### `ENEMY_ALERT_CHANNEL`
type: `MessageChannel`

category: `PROTECTION_ALERTS`

Desc:
```
The #channel to receive alerts when an enemy nation leaves beige
Requirements for receiving alerts:
- Must have the `ENEMY_ALERT` or `ENEMY_ALERT_OFFLINE` role
- Be in range (score)
- active in the past 24h- Have a free offensive war slot
- Have at least 70% of the target's military
- Are online, away, or DND on discord, or have the `ENEMY_ALERT_OFFLINE` role
```

commands:
- `/settings_beige_alerts enemy_alert_channel`



---

### `ENEMY_ALERT_CHANNEL_MODE`
type: `EnemyAlertChannelMode`

category: `PROTECTION_ALERTS`

Desc:
```
The mode for the enemy alert channel to determine what alerts are posted and who is pinged
Options:
- PING_USERS_IN_RANGE
- PING_ROLE_IN_RANGE
- PING_ROLE_ALL
```

commands:
- `/settings_beige_alerts enemy_alert_channel_mode`



---

### `ENEMY_ALERT_FILTER`
type: `NationFilter`

category: `PROTECTION_ALERTS`

Desc:
```
A filter for enemies to alert on when they leave beige
Defaults to `#active_m<7200` (active in the past 5 days)
```

commands:
- `/settings_beige_alerts enemy_alert_filter`



---

### `ENEMY_PROTECTION_ALERT`
type: `MessageChannel`

category: `PROTECTION_ALERTS`

Desc:
```
The #channel to receive alerts when an enemy enters protection
```

commands:
- `/settings_protection_alerts enemy_protection_alert`



---

### `PROTECTION_ALERT_CHANNEL`
type: `MessageChannel`

category: `PROTECTION_ALERTS`

Desc:
```
The #channel to receive alerts when a raid target leaves protection.
`/role setalias locutusrole: PROTECTION_ALERT` must also be set and have members in range
```

commands:
- `/settings_protection_alerts protection_alert_channel`



---

## Category GAME_ALERTS

### `ACTIVITY_ALERTS`
type: `MessageChannel`

category: `GAME_ALERTS`

Desc:
```
The #channel to receive alerts for activity (e.g. pre blitz)
```

commands:
- `/settings_game_alerts activity_alerts`

requirements:
- function:Please follow the public channels for this <https://discord.gg/cUuskPDrB7> (this is to reduce unnecessary discord calls)



---

### `ALLIANCE_EXODUS_TOP_X`
type: `Integer`

category: `GAME_ALERTS`

Desc:
```
The rank threshold to post exodus alerts for
```

commands:
- `/settings_game_alerts alliance_exodus_top_x`



---

### `DELETION_ALERT_CHANNEL`
type: `MessageChannel`

category: `GAME_ALERTS`

Desc:
```
The channel to receive alerts when any nation in the game deletes
```

commands:
- `/settings_game_alerts deletion_alert_channel`

requirements:
- function:Please follow the public channels for this <https://discord.gg/cUuskPDrB7> (this is to reduce unnecessary discord calls)
- function:Guild owner must be registered to an active nation, or registered to an alliance with an active nation in a leader/heir position



---

### `ESCALATION_ALERTS`
type: `MessageChannel`

category: `GAME_ALERTS`

Desc:
```
The #channel to receive alerts for war escalation alerts in orbis
```

commands:
- `/settings_game_alerts escalation_alerts`

requirements:
- function:Please follow the public channels for this <https://discord.gg/cUuskPDrB7> (this is to reduce unnecessary discord calls)



---

### `GAME_ALLIANCE_EXODUS_ALERTS`
type: `MessageChannel`

category: `GAME_ALERTS`

Desc:
```
The #channel to receive alerts when multiple 5+ members leave an alliance
See also: </settings_game_alerts alliance_exodus_top_x:1334801695024091164>
```

commands:
- `/settings_game_alerts game_alliance_exodus_alerts`

requirements:
- function:Please follow the public channels for this <https://discord.gg/cUuskPDrB7> (this is to reduce unnecessary discord calls)



---

### `GAME_LEADER_CHANGE_ALERT`
type: `MessageChannel`

category: `GAME_ALERTS`

Desc:
```
The #channel to receive alerts when a nation is promoted to leader in an alliance (top 80)
```

commands:
- `/settings_game_alerts game_leader_change_alert`

requirements:
- function:Please follow the public channels for this <https://discord.gg/cUuskPDrB7> (this is to reduce unnecessary discord calls)



---

### `REPORT_ALERT_CHANNEL`
type: `MessageChannel`

category: `GAME_ALERTS`

Desc:
```
The channel to receive alerts when any nation or user is reported to the bot
See </report add:1334801695112167466>
```

commands:
- `/settings_game_alerts report_alert_channel`

requirements:
- function:Guild owner must be registered to an active nation, or registered to an alliance with an active nation in a leader/heir position
- function:Please follow the public channels for this <https://discord.gg/cUuskPDrB7> (this is to reduce unnecessary discord calls)



---

### `REROLL_ALERT_CHANNEL`
type: `MessageChannel`

category: `GAME_ALERTS`

Desc:
```
The #channel to receive alerts for nation rerolls
```

commands:
- `/settings_game_alerts reroll_alert_channel`

requirements:
- function:Please follow the public channels for this <https://discord.gg/cUuskPDrB7> (this is to reduce unnecessary discord calls)
- function:Guild owner must be registered to an active nation, or registered to an alliance with an active nation in a leader/heir position



---

## Category WAR_ROOM

### `ENABLE_WAR_ROOMS`
type: `Boolean`

category: `WAR_ROOM`

Desc:
```
If war rooms should be enabled (i.e. auto generate a channel for wars against active nations)
Note: Defensive war channels must be enabled to have auto war room creation
```

commands:
- `/settings_war_room enable_war_rooms`



---

### `WAR_SERVER`
type: `Guild`

category: `WAR_ROOM`

Desc:
```
The guild to defer war rooms to
```

commands:
- `/settings_war_room war_server`



---

## Category BANK_INFO

### `ADDBALANCE_ALERT_CHANNEL`
type: `MessageChannel`

category: `BANK_INFO`

Desc:
```
The #channel to receive alerts when there is a large tranfer in the game or a nation VMs with resources
```

commands:
- `/settings_bank_info addbalance_alert_channel`



---

### `DEPOSIT_ALERT_CHANNEL`
type: `MessageChannel`

category: `BANK_INFO`

Desc:
```
The #channel to receive alerts when a nation makes a deposit (this will no longer reliably alert)
```

commands:
- `/settings_bank_info deposit_alert_channel`



---

### `DISPLAY_CONDENSED_DEPOSITS`
type: `Boolean`

category: `BANK_INFO`

Desc:
```
Display deposits in a condensed format
```

commands:
- `/settings_bank_info display_condensed_deposits`



---

### `DISPLAY_ITEMIZED_DEPOSITS`
type: `Boolean`

category: `BANK_INFO`

Desc:
```
Whether members's deposits are displayed by default with a breakdown of each category (true/false)
```

commands:
- `/settings_bank_info display_itemized_deposits`



---

### `GRANT_REQUEST_ALERTS`
type: `MessageChannel`

category: `BANK_INFO`

Desc:
```
The #channel to receive alerts for grant requests
`ECON` are pinged for grant requests
`/role setalias locutusrole: ECON discordrole: `
```

commands:
- `/settings_bank_info grant_request_alerts`



---

### `LOAN_REQUEST_ALERTS`
type: `MessageChannel`

category: `BANK_INFO`

Desc:
```
The #channel to receive alerts for loan requests
`ECON` are pinged for loan requests
`/role setalias locutusrole: ECON discordrole: `
```

commands:
- `/settings_bank_info loan_request_alerts`



---

### `WITHDRAW_ALERT_CHANNEL`
type: `MessageChannel`

category: `BANK_INFO`

Desc:
```
The #channel to receive alerts when a nation requests a transfer
```

commands:
- `/settings_bank_info withdraw_alert_channel`



---

## Category AUDIT

### `DISABLED_MEMBER_AUDITS`
type: `AutoAuditType`

category: `AUDIT`

Desc:
```
A comma separated list of audit types to ignore:
{ INACTIVE }
```

commands:
- `/settings_audit disabled_member_audits`



---

### `MEMBER_AUDIT_ALERTS`
type: `MessageChannel`

category: `AUDIT`

Desc:
```
The #channel to ping members about audits
```

commands:
- `/settings_audit member_audit_alerts`



---

### `MEMBER_LEAVE_ALERT_CHANNEL`
type: `MessageChannel`

category: `AUDIT`

Desc:
```
The channel to receive alerts when a member leaves
```

commands:
- `/settings_audit member_leave_alert_channel`



---

### `REQUIRED_MMR`
type: `Map<NationFilter, MMRMatcher>`

category: `AUDIT`

Desc:
```
Set the required MMR based on nation criteria
See: <https://github.com/xdnw/diplocutus/wiki/nation_placeholders>
Accepts a list of filters to the required MMR.
In the form:
```
#land<60000:30/15/15
*:60/30/30
```
Use `*` as the filter to match all nations.
```

commands:
- `/settings_audit required_mmr`
- `/settings_audit addrequiredmmr`



---

### `WARCHEST_PER_INFRA`
type: `Map<ResourceType, Double>`

category: `AUDIT`

Desc:
```
Amount of warchest to recommend per infra in form `{fuel=1.0}`
```

commands:
- `/settings_audit warchest_per_infra`



---

## Category ROLE

### `ASSIGNABLE_ROLES`
type: `Map<Role, Set<Role>>`

category: `ROLE`

Desc:
```
Map roles that can be assigned (or removed). See </self create:1334801695112167463> </role removeassignablerole:1334801695112167465> </self add:1334801695112167463> </self remove:1334801695112167463>
```

commands:
- `/settings_role assignable_roles`
- `/settings_role addassignablerole`



---

### `AUTONICK`
type: `AutoNickOption`

category: `ROLE`

Desc:
```
Options: { FALSE,LEADER,NATION,DISCORD,NICKNAME }
See also: </role clearnicks:1334801695112167465>
```

commands:
- `/settings_role autonick`



---

### `AUTOROLE_ALLIANCES`
type: `AutoRoleOption`

category: `ROLE`

Desc:
```
Options: { FALSE,ALL,ALLIES }
See also:
- `/coalition create coalitionname: MASKED_ALLIANCES`
- </role clearallianceroles:1334801695112167465>
- </settings_role autorole_members:1334801695024091160>
- </settings_role autorole_top_x:1334801695024091160>
```

commands:
- `/settings_role autorole_alliances`



---

### `AUTOROLE_ALLIANCE_RANK`
type: `Rank`

category: `ROLE`

Desc:
```
The ingame rank required to get an alliance role.
Default: member
Options: { NONE,APPLICANT,MEMBER,LEADER }
```

commands:
- `/settings_role autorole_alliance_rank`



---

### `AUTOROLE_ALLY_GOV`
type: `Boolean`

category: `ROLE`

Desc:
```
Whether to give gov/member roles to allies (this is intended for coalition servers), `true` or `false`
```

commands:
- `/settings_role autorole_ally_gov`



---

### `AUTOROLE_ALLY_ROLES`
type: `Roles`

category: `ROLE`

Desc:
```
List of roles to autorole from ally servers
(this is intended for coalition servers to give gov roles to allies)
```

commands:
- `/settings_role autorole_ally_roles`



---

### `AUTOROLE_MEMBERS`
type: `Boolean`

category: `ROLE`

Desc:
```
Whether member and applicant roles are automatically added or removed.
Cannot be used in conjuction with `AUTOROLE_ALLY_GOV`
```

commands:
- `/settings_role autorole_members`



---

### `AUTOROLE_TOP_X`
type: `Integer`

category: `ROLE`

Desc:
```
The number of top alliances to provide roles for, defaults to `0`
Alliances added to `MASKED_ALLIANCES: `Additional alliances to mask with `/role autoassign` (if alliance masking is enabled)`` are still included outside this range
```

commands:
- `/settings_role autorole_top_x`



---

### `CONDITIONAL_ROLES`
type: `Map<NationFilter, Role>`

category: `ROLE`

Desc:
```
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
```

commands:
- `/settings_role conditional_roles`
- `/settings_role addconditionalrole`



---

## Category INTERVIEW

### `ARCHIVE_CATEGORY`
type: `Category`

category: `INTERVIEW`

Desc:
```
The name or id of the CATEGORY you would like </channel close current:1334801695435128833> to move channels to
```

commands:
- `/settings_interview archive_category`



---

### `INTERVIEW_INFO_SPAM`
type: `MessageChannel`

category: `INTERVIEW`

Desc:
```
The channel to receive info spam about expired interview channels
```

commands:
- `/settings_interview interview_info_spam`



---

### `INTERVIEW_PENDING_ALERTS`
type: `MessageChannel`

category: `INTERVIEW`

Desc:
```
The channel to receive alerts when a member requests an interview
```

commands:
- `/settings_interview interview_pending_alerts`



---

## Category ARTIFICIAL_INTELLIGENCE

### `ENABLE_GITHUB_COPILOT`
type: `Boolean`

category: `ARTIFICIAL_INTELLIGENCE`

Desc:
```
Enable GitHub Copilot for generating AI text responses
See: <https://github.com/features/copilot>
This is an alternative to an open ai key
```

commands:
- `/settings_artificial_intelligence enable_github_copilot`

requirements:
- function:No valid alliance is setup (see: </settings_default registeralliance:1334801695112167457>)



---

### `GPT_USAGE_LIMITS`
type: `int[]`

category: `ARTIFICIAL_INTELLIGENCE`

Desc:
```
gpt user and guild usage limits, by turn and day
Used to limit costs incurred from excessive usageUsage is only tracked per session, and is reset each time the bot restarts
```

commands:
- `/settings_artificial_intelligence gpt_usage_limits`



---

### `OPENAI_KEY`
type: `String`

category: `ARTIFICIAL_INTELLIGENCE`

Desc:
```
OpenAI API key
Used for chat responses and completion
Get a key from: <https://platform.openai.com/account/api-keys>
```

commands:
- `/settings info key: OPENAI_KEY value: <value>`



---

### `OPENAI_MODEL`
type: `ModelType`

category: `ARTIFICIAL_INTELLIGENCE`

Desc:
```
OpenAI model type
Used for chat responses and completion
Valid values: GPT_4, GPT_4_32K, GPT_3_5_TURBO, GPT_3_5_TURBO_16K, TEXT_DAVINCI_003, TEXT_DAVINCI_002, TEXT_DAVINCI_001, TEXT_CURIE_001, TEXT_BABBAGE_001, TEXT_ADA_001, DAVINCI, CURIE, BABBAGE, ADA, CODE_DAVINCI_002, CODE_DAVINCI_001, CODE_CUSHMAN_002, CODE_CUSHMAN_001, DAVINCI_CODEX, CUSHMAN_CODEX, TEXT_DAVINCI_EDIT_001, CODE_DAVINCI_EDIT_001, TEXT_EMBEDDING_ADA_002, TEXT_SIMILARITY_DAVINCI_001, TEXT_SIMILARITY_CURIE_001, TEXT_SIMILARITY_BABBAGE_001, TEXT_SIMILARITY_ADA_001, TEXT_SEARCH_DAVINCI_DOC_001, TEXT_SEARCH_CURIE_DOC_001, TEXT_SEARCH_BABBAGE_DOC_001, TEXT_SEARCH_ADA_DOC_001, CODE_SEARCH_BABBAGE_CODE_001, CODE_SEARCH_ADA_CODE_001
```

commands:
- `/settings_artificial_intelligence register_openai_key`



---