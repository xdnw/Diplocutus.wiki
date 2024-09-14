This bot has tools for bulk communication, and for tracking leaks.
- Create announcements, discord embeds, direct messages and invites that are unique to each user
- Use Optical Character Recognition (OCR) to parse screenshots,
- Search for matching or similar messages or invites

# Prerequisite settings

Set your alliance and api key

| :books:  Your alliance id |
|-|

<details><summary><bold><kbd>/settings_default registeralliance</kbd><br></bold></summary><p>Your alliance id</p><p><strong>Arguments:</strong></p><p><code>&lt;alliances&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />A comma separated list of alliances</p>

---

</details>

| :books:  API key found at the bottom of: <https://diplomacyandstrife.com/account/>... |
|-|

<details><summary><bold><kbd>/settings_default registerapikey</kbd><br></bold></summary><p>API key found at the bottom of: <a href="https://diplomacyandstrife.com/account/"><a href="https://diplomacyandstrife.com/account/">https://diplomacyandstrife.com/account/</a></a><br />Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)<br />Needed for alliance functions and information access, such as calculating resource dispersal, sending mail<br /><img src="https://raw.githubusercontent.com/xdnw/Diplocutus/master/src/main/resources/img/apikey.png" alt="Api Key Example" /></p><p><strong>Arguments:</strong></p><p><code>&lt;apiKeys&gt;</code> - <a href="arguments#listapikey">List<ApiKey></a><br />A list of api keys</p>

---

</details>

# Sending unique announcements

Supports sending dms, mail and clickable discord embeds

| :books:  Send an announcement to multiple nations, with random variations for each receiver |
|-|

<details><summary><bold><kbd>/announcement create</kbd><br></bold></summary><p>Send an announcement to multiple nations, with random variations for each receiver</p><p><strong>Arguments:</strong></p><p><code>&lt;sendTo&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><code>&lt;subject&gt;</code> - <a href="arguments#string">String</a><br />The subject used for sending an in-game mail if a discord direct message fails<br />(A single line of text)<br /><code>&lt;announcement&gt;</code> - <a href="arguments#stringtextarea">String[TextArea]</a><br />The message you want to send<br />(A single line of text)<br /><code>&lt;replacements&gt;</code> - <a href="arguments#stringtextarea">String[TextArea]</a><br />Lines of replacement words or phrases, separated by <code>|</code> for each variation<br />Add multiple lines for each replacement you want<br />You can use \n for newline for discord slash commands<br />(A single line of text)<br /><code>[-c channel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />The channel to post the announcement to (must be same server)<br />(A discord channel name or mention)<br /><code>[-b bottomText]</code> - <a href="arguments#string">String</a><br />The text to post in the channel below the hidden announcement (e.g. mentions)<br />(A single line of text)<br /><code>[-v requiredVariation=0]</code> - <a href="arguments#integer">Integer</a><br />The required number of differences between each message<br />(A whole number)<br /><code>[-r requiredDepth=0]</code> - <a href="arguments#integer">Integer</a><br />The required depth of changes from the original message<br />(A whole number)<br /><code>[-s seed]</code> - <a href="arguments#long">Long</a><br />Variation seed. The same seed will produce the same variations, otherwise results are random<br />(A whole number)<br /><code>[-d sendDM]</code> - <a href="arguments#boolean">boolean</a><br />If messages are sent via discord direct message<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Sending unique invites

Note: Recommended to use `allowCreation`

| :books:  Create, send and record unique invites to a set of nations... |
|-|

<details><summary><bold><kbd>/announcement invite</kbd><br></bold></summary><p>Create, send and record unique invites to a set of nations<br />The invite can be sent via discord direct message, mail, viewed from an embed, or command<br />If <code>allowCreation</code> is not enabled, only a single invite will be created per nation; invites may expire and no new invites are permitted.</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;inviteTo&gt;</code> - <a href="arguments#guild">Guild</a><br />A discord guild id. See: <a href="https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID"><a href="https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID">https://en.wikipedia.org/wiki/Template:Discord_server#Getting_Guild_ID</a></a><br /><code>[sendTo]</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><code>[-e expire]</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />A time difference or unix timestamp which will resolve as a difference relative to the current date<br /><code>[-u maxUsesEach]</code> - <a href="arguments#integer">Integer</a><br />A whole number<br /><code>[-d sendDM]</code> - <a href="arguments#boolean">boolean</a><br />Send the invite via discord direct message<br /><code>[-c allowCreation]</code> - <a href="arguments#boolean">boolean</a><br />Allow creating an invite when any nation matches <code>sendTo</code>, when they don't already have an invite, or theirs has expired<br />Invites can be created by using viewing the announcement embed or running the announcement view command<br />Defaults to false<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Sending unique documents

| :books:  Create an embed to view a google document for multiple nations, with random variations for each receiver |
|-|

<details><summary><bold><kbd>/announcement document</kbd><br></bold></summary><p>Create an embed to view a google document for multiple nations, with random variations for each receiver</p><p><strong>Arguments:</strong></p><p><code>&lt;original&gt;</code> - <a href="arguments#googledoc">GoogleDoc</a><br />A google document id or url<br /><code>&lt;sendTo&gt;</code> - <a href="arguments#nationlist">NationList</a><br />A comma separated list of nations, alliances and filters<br /><code>&lt;replacements&gt;</code> - <a href="arguments#stringtextarea">String[TextArea]</a><br />Lines of replacement words or phrases, separated by <code>|</code> for each variation<br />Add multiple lines for each replacement you want<br />(A single line of text)</p>

---

</details>

# Sending unique polls

Create a new spreadsheet, then add the following google app script:
- <https://gist.github.com/xdnw/10c64fb8f78c7676c581273f04ed5c1a>

App-Script Tutorial: <https://www.benlcollins.com/apps-script/google-apps-script-beginner-guide/>

How to use this script:
- Edit the `title` and `replacements` in the your script file (typically `Code.gs`)
- Add your nations to the `nations` tab
- Add your questions to the `questions` tab. See the `Set Example Questions` from the `Poll` menu. Refresh the page if you dont see the menu.
- Press the `Create Polls` button from the `Poll` menu
- View the created polls in the `nations` tab
- To send the polls via in-game mail, see the `/message sheet` command

Note: Polls will not be created if one already exists in the `nations` tab


# Converting a screenshot to text

| :books:  Get the text from a discord image... |
|-|

<details><summary><bold><kbd>/announcement ocr</kbd><br></bold></summary><p>Get the text from a discord image<br />It is recommended to crop the image first</p><p><strong>Arguments:</strong></p><p><code>&lt;discordImageUrl&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

# Finding a nation from a message or invite

| :books:  Find the announcement closest matching a message |
|-|

<details><summary><bold><kbd>/announcement find</kbd><br></bold></summary><p>Find the announcement closest matching a message</p><p><strong>Arguments:</strong></p><p><code>&lt;announcementId&gt;</code> - <a href="arguments#int">int</a><br />A whole number<br /><code>&lt;message&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

| :books:  Find the announcement for the closest matching invite |
|-|

<details><summary><bold><kbd>/announcement find_invite</kbd><br></bold></summary><p>Find the announcement for the closest matching invite</p><p><strong>Arguments:</strong></p><p><code>&lt;invite&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

# Other announcement commands

| :books:  Set the archive status of the bot's announcement |
|-|

<details><summary><bold><kbd>/announcement archive</kbd><br></bold></summary><p>Set the archive status of the bot's announcement</p><p><strong>Arguments:</strong></p><p><code>&lt;announcementId&gt;</code> - <a href="arguments#int">int</a><br />A whole number<br /><code>[archive]</code> - <a href="arguments#boolean">Boolean</a></p>

---

</details>

| :books:  Mark an announcement by the bot as read/unread |
|-|

<details><summary><bold><kbd>/announcement read</kbd><br></bold></summary><p>Mark an announcement by the bot as read/unread</p><p><strong>Arguments:</strong></p><p><code>&lt;ann_id&gt;</code> - <a href="arguments#int">int</a><br />A whole number<br /><code>[markRead]</code> - <a href="arguments#boolean">Boolean</a></p>

---

</details>

| :books:  View an announcement you have access to |
|-|

<details><summary><bold><kbd>/announcement view</kbd><br></bold></summary><p>View an announcement you have access to</p><p><strong>Arguments:</strong></p><p><code>&lt;ann_id&gt;</code> - <a href="arguments#int">int</a><br />A whole number<br /><code>[-d document]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-n nation]</code> - <a href="arguments#dbnation">DBNation</a><br />nation id, name or url</p>

---

</details>