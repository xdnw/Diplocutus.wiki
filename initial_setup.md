Locutus is a bot on the discord server which assists with war calculations and alliance affairs for the game Diplomacy and Strife.

Support Server: [<kbd> <br> Discord Support Server <br> </kbd>][Link]

[Link]: https://discord.gg/cUuskPDrB7 'Discord Support Server'

Created by Borg (nation: <https://diplomacyandstrife.com/nation/3963> discord: `xdnw` )

# Inviting the bot to your discord server

Click this link:
https://discord.com/oauth2/authorize?client_id=1283157592771657858&permissions=395606879321&scope=bot


# Registering your nation

Use the register command to link your in-game nation to your discord.
This allows you to use nation related commands.

`/register`

<details><summary><bold><kbd>/register</kbd><br></bold></summary><p>Register your discord user with your Diplomacy and Strife nation.</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>[user]</code> - <a href="arguments#user">User</a><br />A discord user mention, or if a nation name, id or url if they are registered</p>

---

</details>

Example:

`/register nation: https://diplomacyandstrife.com/nation/3963`

You can verify by using:

`/me`

# Registering your alliance

Your alliance id

`/settings_default registeralliance`

# Creating and registering roles

The bot uses discord roles to manage notifications and access to commands
You must register these discord roles using

<details><summary><bold><kbd>/role setalias</kbd><br></bold></summary><p>Set the discord roles the bot uses for command permissions</p><p><strong>Arguments:</strong></p><p><code>[locutusRole]</code> - <a href="arguments#roles">Roles</a><br />A discord role name, mention or id<br /><code>[discordRole]</code> - <a href="arguments#role">Role</a><br />A discord role name or mention<br /><code>[alliance]</code> - <a href="arguments#dballiance">DBAlliance</a><br />If the role mapping is only for a specific alliance (WIP)<br />(An alliance name id or url)<br /><code>[-r removeRole]</code> - <a href="arguments#boolean">boolean</a><br />Remove the existing mapping instead of setting it</p>

---

</details>

Let's register three discord roles to the bot (first create the discord roles if they do not exist)

- REGISTERED - auto role for anyone who is verified with the bot

- MEMBER - Members can run commands

- ADMIN - Admin has access to alliance / guild management commands

Register them using:

- `/role setalias locutusrole: REGISTERED discordrole: @registered`

- `/role setalias locutusrole: MEMBER discordrole: @member`

- `/role setalias locutusrole: ADMIN discordrole: @admin`

There are roles which correspond to alliance departments

You can register all of them, or only the main ones you need

- `MILCOM`  | requires setting `ALLIANCE_ID` - Access to milcom related commands
- `ECON`  - Has access to econ gov commands
- `FOREIGN_AFFAIRS`  | requires setting `ALLIANCE_ID` - Role required to see other alliance's embassy channel
- `INTERNAL_AFFAIRS`  | requires setting `ALLIANCE_ID` - Access to IA related commands
- `MILCOM_NO_PINGS`  | requires setting `ALLIANCE_ID` - Access to milcom related commands- doesn't receive pings
- `ECON_STAFF`  | requires setting `ALLIANCE_ID` - Has access to economy information commands
- `FOREIGN_AFFAIRS_STAFF`  | requires setting `ALLIANCE_ID` - Role for some basic FA commands
- `INTERNAL_AFFAIRS_STAFF`  | requires setting `ALLIANCE_ID` - Role for some basic IA commands, such as accepting applicants


Other roles work for specific configuration options

To view a config option, use:

`/settings info key: `

Here is a list of all the roles:

- `ADMIN`  - Admin has access to alliance / guild management commands
- `APPLICANT`  | requires setting `INTERVIEW_PENDING_ALERTS` - Applying to join the alliance in-game
- `INTERVIEWER`  | requires setting `INTERVIEW_PENDING_ALERTS` - Role to get pinged when a user requests an interview to join the alliance
- `MENTOR`  | requires setting `INTERVIEW_PENDING_ALERTS` - Role for mentoring applicants who have completed their interview
- `GRADUATED`  | requires setting `INTERVIEW_PENDING_ALERTS` - Members with this role can have their interview channels archived
- `ENEMY_ALERT`  | requires setting `ENEMY_ALERT_CHANNEL` - Gets pinged when a nation leaves protection (in their score range), and they have a slot free
- `ENEMY_ALERT_OPT_OUT`  | requires setting `ENEMY_ALERT_CHANNEL` - Opt out of received war target alerts
- `ENEMY_ALERT_OFFLINE`  | requires setting `ENEMY_ALERT_CHANNEL` - Able to receive enemy alerts when offline or invisible on discord (unless opt out, or player setting overrides)
- `PROTECTION_ALERT`  | requires setting `PROTECTION_ALERT_CHANNEL` - Gets pinged when a nation leaves protection (in their score range), and they have a slot free
- `PROTECTION_ALERT_OPT_OUT`  | requires setting `PROTECTION_ALERT_CHANNEL` - Opt out of received war target alerts
- `AUDIT_ALERT_OPT_OUT`  | requires setting `MEMBER_AUDIT_ALERTS` - Opt out of received audit alerts
- `NO_GRANT`  | requires setting `ALLIANCE_ID` - Role to signify temporary member, not elligable for grants
- `MAIL`  | requires setting `API_KEY` - Can use mail commands
- `AI_COMMAND_ACCESS`  - Access to AI commands on the discord server
- `ESPIONAGE_ALERTS`  | requires setting `DEFENSE_WAR_CHANNEL` - Role to receive pings when an alliance member gets spied
- `BLITZ_PARTICIPANT`  | requires setting `ALLIANCE_ID` - Opt in to blitz participation (clear this regularly)
- `BLITZ_PARTICIPANT_OPT_OUT`  | requires setting `ALLIANCE_ID` - Opt in to blitz participation (clear this regularly)


# Remove a role alias

Here is an example of unlinking the registered role

`/role setalias locutusrole: REGISTERED removerole: true`

# Setting your API Key

API key found at the bottom of: <https://diplomacyandstrife.com/account/>
Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)
Needed for alliance functions and information access, such as calculating resource dispersal, sending mail
![Api Key Example](https://raw.githubusercontent.com/xdnw/Diplocutus/master/src/main/resources/img/apikey.png)

To set your API key, use:

`/settings_default registerapikey`