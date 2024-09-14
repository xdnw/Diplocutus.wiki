- Generate and send out audit reports
- Create sheets of nation info you can review
- player reports
- And more!

# Auditing MMR

| :books:  Set the required MMR based on nation criteria... |
|-|

<details><summary><bold><kbd>/settings_audit required_mmr</kbd><br></bold></summary><p>Set the required MMR based on nation criteria<br />See: <a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders">https://github.com/xdnw/diplocutus/wiki/nation_placeholders</a></a><br />Accepts a list of filters to the required MMR.<br />In the form:</p><pre>#land<60000:30/15/15<br>*:60/30/30<br></pre><p>Use <code>*</code> as the filter to match all nations.</p><p><strong>Arguments:</strong></p><p><code>&lt;mmrMap&gt;</code> - <a href="arguments#mapnationfilter-mmrmatcher">Map&lt;NationFilter, MMRMatcher&gt;</a><br />A map of nation filters to MMR<br />Use X for any military building<br />All nation filters are supported (e.g. roles)<br />Priority is first to last (so put defaults at the bottom)</p>

---

</details>

| :books:  Set the required MMR based on nation criteria... |
|-|

<details><summary><bold><kbd>/settings_audit addrequiredmmr</kbd><br></bold></summary><p>Set the required MMR based on nation criteria<br />See: <a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders">https://github.com/xdnw/diplocutus/wiki/nation_placeholders</a></a><br />Accepts a list of filters to the required MMR.<br />In the form:</p><pre>#land<60000:30/15/15<br>*:60/30/30<br></pre><p>Use <code>*</code> as the filter to match all nations.</p><p><strong>Arguments:</strong></p><p><code>&lt;filter&gt;</code> - <a href="arguments#nationfilter">NationFilter</a><br />A comma separated list of filters (can include nations and alliances)<br /><code>&lt;mmr&gt;</code> - <a href="arguments#mmrmatcher">MMRMatcher</a><br />An string matching for a nation's military buildings (MMR)<br />In the form <code>505X</code> where <code>X</code> is any military building</p>

---

</details>

| :books:  Generate a sheet of alliance/nation/city military unit and building counts (MMR) |
|-|

<details><summary><bold><kbd>/sheets_milcom mmrsheet</kbd><br></bold></summary><p>Generate a sheet of alliance/nation/city military unit and building counts (MMR)</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-f forceUpdate]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Join Leave Alerts

| :books:  The channel to receive alerts when a member leaves |
|-|

<details><summary><bold><kbd>/settings_audit member_leave_alert_channel</kbd><br></bold></summary><p>The channel to receive alerts when a member leaves</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

# Automatic Audits

Set an opt out role on discord

`/role setalias locutusrole: AUDIT_ALERT_OPT_OUT discordrole: @audit_opt_out`

| :books:  The #channel to ping members about audits |
|-|

<details><summary><bold><kbd>/settings_audit member_audit_alerts</kbd><br></bold></summary><p>The #channel to ping members about audits</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

| :books:  Toggle your opt out of audit alerts |
|-|

<details><summary><bold><kbd>/alerts audit optout</kbd><br></bold></summary><p>Toggle your opt out of audit alerts</p><p><code>This command has no arguments</code></p>

---

</details>

# Create or send audit reports

Run audits on a nation, multiple nations, and optionally mail results

| :books:  Generate an audit report of a list of nations |
|-|

<details><summary><bold><kbd>/audit run</kbd><br></bold></summary><p>Generate an audit report of a list of nations</p><p><strong>Arguments:</strong></p><p><code>&lt;nationList&gt;</code> - <a href="arguments#nationlist">NationList</a><br />Nations to audit<br />(A comma separated list of nations, alliances and filters)<br /><code>[audits]</code> - <a href="arguments#setaudittype">Set<AuditType></a><br />Only perform these audits (default: all)<br />(A comma separated list of audit types)<br /><code>[-u pingUser]</code> - <a href="arguments#boolean">boolean</a><br />Ping the user on discord with their audit<br /><code>[-c postInInterviewChannels]</code> - <a href="arguments#boolean">boolean</a><br />Post the audit in the interview channels (if exists)<br /><code>[-s skipUpdate]</code> - <a href="arguments#boolean">boolean</a><br />Skip updating nation info from the game</p>

---

</details>

| :books:  A comma separated list of audit types to ignore:... |
|-|

<details><summary><bold><kbd>/settings_audit disabled_member_audits</kbd><br></bold></summary><p>A comma separated list of audit types to ignore:<br />{ INACTIVE }</p><p><strong>Arguments:</strong></p><p><code>&lt;audits&gt;</code> - <a href="arguments#setautoaudittype">Set<AutoAuditType></a><br />A comma separated list of auto audit types</p>

---

</details>

## Audit sheet

| :books:  Run audits on member nations and generate a google sheet of the results |
|-|

<details><summary><bold><kbd>/audit sheet</kbd><br></bold></summary><p>Run audits on member nations and generate a google sheet of the results</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />The nations to audit<br />Must be in your alliance<br />(A comma separated list of nations, alliances and filters)<br /><code>[-i includeAudits]</code> - <a href="arguments#setaudittype">Set<AuditType></a><br />The audits to include in the sheet<br />Defaults to all audits<br />(A comma separated list of audit types)<br /><code>[-e excludeAudits]</code> - <a href="arguments#setaudittype">Set<AuditType></a><br />The audits to exclude from the sheet<br />Defaults to none<br />(A comma separated list of audit types)<br /><code>[-u forceUpdate]</code> - <a href="arguments#boolean">boolean</a><br />Update nation information before running the audit<br />Otherwise the audit will be run on the last fetched info<br /><code>[-v verbose]</code> - <a href="arguments#boolean">boolean</a><br />Include full descriptions in the audit sheet results<br />Otherwise only raw data will be included<br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>

# New applicant auditing

| :books:  Show an analysis of a nation's risk factors including: Reports, loans, discord & game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors |
|-|

<details><summary><bold><kbd>/report analyze</kbd><br></bold></summary><p>Show an analysis of a nation's risk factors including: Reports, loans, discord &amp; game bans, money trades and proximity with blacklisted nations, multi info, user account age, inactivity predictors</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>

| :books:  List the alliance rank changes of a nation or alliance members |
|-|

<details><summary><bold><kbd>/nation departures</kbd><br></bold></summary><p>List the alliance rank changes of a nation or alliance members</p><p><strong>Arguments:</strong></p><p><code>&lt;nationOrAlliance&gt;</code> - <a href="arguments#nationoralliance">NationOrAlliance</a><br />A nation or alliance name, url or id. Prefix with <code>AA:</code> or <code>nation:</code> to avoid ambiguity if there exists both by the same name or id<br /><code>[time]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />Date to start from<br />(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br /><code>[filter]</code> - <a href="arguments#nationlist">NationList</a><br />Only include these nations<br />(A comma separated list of nations, alliances and filters)<br /><code>[-a ignoreInactives]</code> - <a href="arguments#boolean">boolean</a><br />Ignore inactive nations (7 days)<br /><code>[-v ignoreVM]</code> - <a href="arguments#boolean">boolean</a><br />Ignore nations in vacation mode<br /><code>[-m ignoreMembers]</code> - <a href="arguments#boolean">boolean</a><br />Ignore nations currently a member of an alliance<br /><code>[-i listIds]</code> - <a href="arguments#boolean">boolean</a><br />Attach a list of all nation ids found<br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use</p>

---

</details>