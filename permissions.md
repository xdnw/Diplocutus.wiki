Some commands and placeholders may require certain permissions to use.
This page lists the types of permissions used.
See each respective command or placeholder page for more details.

---

## Coalition
Must be run in a guild added to a coalition by the bot developer

**Arguments:**

- `value`: [Coalition](arguments#coalition) | Options: DNR, DNR_MEMBER, CAN_RAID, FA_FIRST, CAN_RAID_INACTIVE, COUNTER, IGNORE_FA, ENEMIES, ALLIES, MASKED_ALLIANCES, TRACK_DEPOSITS, UNTRACKED, WHITELISTED, MANAGE_CONFLICTS
> The coalition the guild or alliance must be added to in the Bot Owner's root guild

---

## Deny
Deny all use

---

## HasApi
Must be used in a guild with a valid API_KEY configured

---

## HasKey
Must be run in a guild that has configured the provided settings

**Arguments:**

`checkPermission`: [boolean](arguments#boolean)

- `value`: [String\[\]](arguments#string)
> A list of guild settings required to be set (default = none)

---

## IsAlliance
Must be used in a guild registered to a valid in-game alliance

---

## IsGuild
Must be run in a guild matching the provided ids

**Arguments:**

- `value`: [long\[\]](arguments#long)
> A list of guild IDs allowed (default = any)

---

## NotGuild
Cannot be run in guilds matching the provided ids

**Arguments:**

- `value`: [long\[\]](arguments#long)
> A list of guild IDs that are denied (default = none)

---

## Role
Has the aliased roles on discord. 
`any` = has any of the roles. 
`root` = has role on bot's main guild. 
`guild` = has role on that guild. 
`alliance` = has role on alliance's guild.

**Arguments:**

- `alliance`: [boolean](arguments#boolean)
> Whether to allow any alliance specific roles
> Otherwise only the guild global roles are allowed

- `any`: [boolean](arguments#boolean)
> Only one of the provided roles are needed to pass

- `guild`: [long](arguments#long)
> The guild to check roles in (default = same as command)

- `root`: [boolean](arguments#boolean)
> If to use the root guild
> (not compatible with guild )

- `value`: [Roles\[\]](arguments#roles) | Options: REGISTERED, MEMBER, ADMIN, MILCOM, MILCOM_NO_PINGS, ECON, ECON_STAFF, FOREIGN_AFFAIRS, FOREIGN_AFFAIRS_STAFF, INTERNAL_AFFAIRS, INTERNAL_AFFAIRS_STAFF, APPLICANT, INTERVIEWER, MENTOR, GRADUATED, ENEMY_ALERT, ENEMY_ALERT_OPT_OUT, ENEMY_ALERT_OFFLINE, PROTECTION_ALERT, PROTECTION_ALERT_OPT_OUT, AUDIT_ALERT_OPT_OUT, NO_GRANT, MAIL, AI_COMMAND_ACCESS, ESPIONAGE_ALERTS, BLITZ_PARTICIPANT, BLITZ_PARTICIPANT_OPT_OUT
> The roles required to execute the command
> (all are required unless any = true)

---

## Whitelist
Must be run in a guild whitelisted by the bot developer

---