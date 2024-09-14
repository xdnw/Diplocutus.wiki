# Reporting overview

The goal of the report system is for alliances and player corps to report and access accurate information about problematic behavior of a user/nation.


# What can be reported

If someone is breaking game rules, create a report on the D&S discord, or forums
- <https://discord.gg/zPBms9dJhK>

If there is a violation of discord terms of service, report to discord:
- <https://discord.com/safety/360044103651-reporting-abusive-behavior-to-discord>

You can additionally report the above to the bot, however reports are solely informational, and will not result in administrative action.
Please refrain from reporting normal game politics and declarations of war, as these are not reportable offenses.

The following are reportable offenses:

- `MULTI`: Suspected or confirmed multi boxing, where a user controls or accesses multiple nations simultaneously
- `REROLL`: Has created a new nation after their previous one has been reset, deleted, banned or forgotten
- `FRAUD`: Deceptive actions such as not paying for an agreed trade or service, investment frauds such as ponzi schemes, embezzlement of funds, selling worthless services, fake lotteries, auctions, charity appeals
- `BANK_DEFAULT`: When a player defaults on their financial commitments or obligations such as loans or trade agreements
- `COUPING`: A player attempting to overthrow or seize control of an alliance or bank
- `THREATS_COERCION`: Threatening action which violates the sovereignty of a nation or alliance unless demands are met. This can include alliance disbandment, subjugation, forced merges, permanent war. Reparations and peace negotiations for a war are not considered notable threats or coercion.
- `LEAKING`: when a player is suspected of sharing sensitive or confidential in-game information with unauthorized individuals or groups. This can include revealing military plans, alliance strategies, or private announcements.
- `DEFAMATION`: When a player engages in false or damaging statements about another player or alliance with the intent to harm their reputation
- `SPAMMING`: when a player excessively and repeatedly posts the same or similar content in game or on a discord server. 
- `IMPERSONATING`: When a player is pretending to be someone else, either by adopting their identity or by falsely claiming to represent another user, alliance or group.
- `PHISHING`: When a player attempts to deceive others by creating fake pages, messages, or communications that appear legitimate but are designed to access sensitive information.
- `BEHAVIOR_OOC`: This report is for out-of-character (OOC) actions such as racism, harassment, doxxing, and other behaviors that are not related to in-game actions but instead involve real-world misconduct.

# Creating and editing a report

| :books:  Report a nation or user's game behavior to the bot for things such as fraud... |
|-|

<details><summary><bold><kbd>/report add</kbd><br></bold></summary><p>Report a nation or user's game behavior to the bot for things such as fraud<br />Note: Submitting spam or maliciously false reports may result in being locked out of reporting commands</p><p><strong>Arguments:</strong></p><p><code>&lt;type&gt;</code> - <a href="arguments#reporttype">ReportType</a><br /><code>&lt;message&gt;</code> - <a href="arguments#stringtextarea">String[TextArea]</a><br />Description of report<br />(A single line of text)<br /><code>[nation]</code> - <a href="arguments#dbnation">DBNation</a><br />Nation to report<br />(nation id, name or url)<br /><code>[discord_user_id]</code> - <a href="arguments#long">Long</a><br />Discord user to report<br />(A whole number)<br /><code>[-i imageEvidenceUrl]</code> - <a href="arguments#string">String</a><br />Image evidence of report<br />(A single line of text)<br /><code>[-m news_post]</code> - <a href="arguments#string">String</a><br />Link to relevant news post<br />(A single line of text)<br /><code>[-u updateReport]</code> - <a href="arguments#report">Report</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Remove a report of a nation or user |
|-|

<details><summary><bold><kbd>/report remove</kbd><br></bold></summary><p>Remove a report of a nation or user</p><p><strong>Arguments:</strong></p><p><code>&lt;report&gt;</code> - <a href="arguments#reportreportperms">Report[ReportPerms]</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Add a short comment to a report |
|-|

<details><summary><bold><kbd>/report comment add</kbd><br></bold></summary><p>Add a short comment to a report</p><p><strong>Arguments:</strong></p><p><code>&lt;report&gt;</code> - <a href="arguments#report">Report</a><br /><code>&lt;comment&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Remove a comment on a report |
|-|

<details><summary><bold><kbd>/report comment delete</kbd><br></bold></summary><p>Remove a comment on a report</p><p><strong>Arguments:</strong></p><p><code>&lt;report&gt;</code> - <a href="arguments#reportreportperms">Report[ReportPerms]</a><br /><code>[nationCommenting]</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>



# Viewing reports

| :books:  Show an analysis of a nation's risk factors including: Reports, loans, discord & game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors |
|-|

<details><summary><bold><kbd>/report analyze</kbd><br></bold></summary><p>Show an analysis of a nation's risk factors including: Reports, loans, discord &amp; game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>

| :books:  List all reports about or submitted by a nation or user |
|-|

<details><summary><bold><kbd>/report search</kbd><br></bold></summary><p>List all reports about or submitted by a nation or user</p><p><strong>Arguments:</strong></p><p><code>[-n nationIdReported]</code> - <a href="arguments#integer">Integer</a><br />A whole number<br /><code>[-d userIdReported]</code> - <a href="arguments#long">Long</a><br /><code>[-i reportingNation]</code> - <a href="arguments#integer">Integer</a><br /><code>[-u reportingUser]</code> - <a href="arguments#long">Long</a></p>

---

</details>

| :books:  View a report and its comments |
|-|

<details><summary><bold><kbd>/report show</kbd><br></bold></summary><p>View a report and its comments</p><p><strong>Arguments:</strong></p><p><code>&lt;report&gt;</code> - <a href="arguments#report">Report</a></p>

---

</details>

| :books:  Generate a sheet of all the community reports for players |
|-|

<details><summary><bold><kbd>/report sheet generate</kbd><br></bold></summary><p>Generate a sheet of all the community reports for players</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

| :books:  The channel to receive alerts when any nation or user is reported to the bot... |
|-|

<details><summary><bold><kbd>/settings_orbis_alerts report_alert_channel</kbd><br></bold></summary><p>The channel to receive alerts when any nation or user is reported to the bot<br />See &lt;/report add:1283177442722316288&gt;</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

# A report of me is false or no longer valid

You can add a comment to your report, which may result in a review

| :books:  Add a short comment to a report |
|-|

<details><summary><bold><kbd>/report comment add</kbd><br></bold></summary><p>Add a short comment to a report</p><p><strong>Arguments:</strong></p><p><code>&lt;report&gt;</code> - <a href="arguments#report">Report</a><br /><code>&lt;comment&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

Alternatively, you can join the Locutus server and create a ticket

- <https://discord.gg/cUuskPDrB7>

# I've been banned from creating reports

This is likely due to reporting false information or misusing the report system.
Create a ticket in the Locutus server to appeal the ban
- <https://discord.gg/cUuskPDrB7>

# I would like to help verify reports

Join the Locutus server and create a ticket to request the IA role
- <https://discord.gg/cUuskPDrB7>


# Administrating reports (Locutus server only)

| :books:  Approv a report for a nation or user |
|-|

<details><summary><bold><kbd>/report approve</kbd><br></bold></summary><p>Approv a report for a nation or user</p><p><strong>Arguments:</strong></p><p><code>&lt;report&gt;</code> - <a href="arguments#reportreportperms">Report[ReportPerms]</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Mass delete reports about or submitted by a user or nation |
|-|

<details><summary><bold><kbd>/report purge</kbd><br></bold></summary><p>Mass delete reports about or submitted by a user or nation</p><p><strong>Arguments:</strong></p><p><code>[-n nationIdReported]</code> - <a href="arguments#integer">Integer</a><br />A whole number<br /><code>[-d userIdReported]</code> - <a href="arguments#long">Long</a><br /><code>[-i reportingNation]</code> - <a href="arguments#integer">Integer</a><br /><code>[-u reportingUser]</code> - <a href="arguments#long">Long</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Ban a nation from submitting new reports... |
|-|

<details><summary><bold><kbd>/report ban</kbd><br></bold></summary><p>Ban a nation from submitting new reports<br />Reports they have already submitted will remain<br />Use the purge command to delete existing reports</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>&lt;timestamp&gt;</code> - <a href="arguments#longtimestamp">long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>&lt;reason&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Remove a ban on a nation submitting new reports |
|-|

<details><summary><bold><kbd>/report unban</kbd><br></bold></summary><p>Remove a ban on a nation submitting new reports</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Import the legacy sheet of reports from a google sheet... |
|-|

<details><summary><bold><kbd>/report upload legacy_reports</kbd><br></bold></summary><p>Import the legacy sheet of reports from a google sheet<br />Expects the columns: <code>Discord ID</code>, <code>Nation ID</code>, <code>Reason</code>, <code>Reporting Entity</code></p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

| :books:  Generate a sheet of all the community reports for players |
|-|

<details><summary><bold><kbd>/report sheet generate</kbd><br></bold></summary><p>Generate a sheet of all the community reports for players</p><p><strong>Arguments:</strong></p><p><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>