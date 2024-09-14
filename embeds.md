- Create or update embeds with custom title, description, and buttons
- Buttons can run commands, either directly, or open prompts for input from the user
- Buttons can submit arguments with set values or use placeholders based on the nation using it
- Run one or more commands in other channels via a button
- Set the behavior to remove the embed, allow single use, or show the result only to the user

[Locutus/Wiki/nation_placeholders](../wiki/nation_placeholders)

# Embed templates

Create an embed with preset title, description and command buttons.
See:

# View the commands for an embed

To show the commands needed to create or copy an embed

| :books:  Show the title, description and commands for a bot embed |
|-|

<details><summary><bold><kbd>/embed info</kbd><br></bold></summary><p>Show the title, description and commands for a bot embed</p><p><strong>Arguments:</strong></p><p><code>&lt;embedMessage&gt;</code> - <a href="arguments#message">Message</a><br />A discord message url<br /><code>[copyToMessage]</code> - <a href="arguments#message">Message</a><br />Show commands to update<code>copyToMessage</code> with the info from the <code>embedMessage</code><br />(A discord message url)</p>

---

</details>

# Create an embed with title and description

`/embed create title: Your Title description: Your Description`

# Update the title and description

Copy the message url for an embed

`/embed title discmessage:  title: New Title`

`/embed description discmessage:  description: New Description`

# Remove a button from an embed

Copy the message url for an embed, and use the name of the button

`/embed remove button message:  labels: button name`

# Add a button to an embed

| :books:  Add a button to a discord embed from this bot which runs a command |
|-|

<details><summary><bold><kbd>/embed add command</kbd><br></bold></summary><p>Add a button to a discord embed from this bot which runs a command</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="arguments#message">Message</a><br />A discord message url<br /><code>&lt;label&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;behavior&gt;</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button<br /><code>&lt;command&gt;</code> - <a href="arguments#icommand">ICommand</a><br />A discord slash command reference for the bot<br /><code>[arguments]</code> - <a href="arguments#string">String</a><br />The arguments and values you want to submit to the command<br />Example: <code>myarg1:myvalue1 myarg2:myvalue2</code><br />For placeholders: <a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders">https://github.com/xdnw/diplocutus/wiki/nation_placeholders</a></a><br />(A single line of text)<br /><code>[-c channel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

Example: `/embed add command message: <url> label: Blah behavior: EPHEMERAL command: who arguments: nationoralliances`

# Add a modal (prompt button) to an embed

| :books:  Add a modal button to a discord embed from this bot, which creates a prompt for a command |
|-|

<details><summary><bold><kbd>/embed add modal</kbd><br></bold></summary><p>Add a modal button to a discord embed from this bot, which creates a prompt for a command</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="arguments#message">Message</a><br />A discord message url<br /><code>&lt;label&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;behavior&gt;</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button<br /><code>&lt;command&gt;</code> - <a href="arguments#icommand">ICommand</a><br />A discord slash command reference for the bot<br /><code>&lt;arguments&gt;</code> - <a href="arguments#string">String</a><br />A comma separated list of the command arguments to prompt for<br />Arguments can be one of the named arguments for the command, or the name of any <code>{placeholder}</code> you have for <code>defaults</code><br />(A single line of text)<br /><code>[defaults]</code> - <a href="arguments#string">String</a><br />The default arguments and values you want to submit to the command<br />Example: <code>myarg1:myvalue1 myarg2:myvalue2</code><br />For placeholders: <a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/diplocutus/wiki/nation_placeholders">https://github.com/xdnw/diplocutus/wiki/nation_placeholders</a></a><br />(A single line of text)<br /><code>[-c channel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

Example with default:

`/embed add modal message: <url> label: Who behavior: EPHEMERAL command: who arguments: nationoralliances defaults: list: True`

Example with placeholder, and default

`/embed add modal message: <url> label: Who Cities behavior: EPHEMERAL command: who arguments: num_cities,position defaults: nationoralliances: Rose,#cities>{num_cities},#position={position=1}`

# Multiple commands in one button

Use `\n` for newlines between commands

| :books:  Add a button to a discord embed from this bot which runs a command... |
|-|

<details><summary><bold><kbd>/embed add raw</kbd><br></bold></summary><p>Add a button to a discord embed from this bot which runs a command<br />Supports legacy commands and user command syntax.<br />Unlike <code>embed add button</code>, this does not parse and validate command input.</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="arguments#message">Message</a><br />A discord message url<br /><code>&lt;label&gt;</code> - <a href="arguments#string">String</a><br />A single line of text<br /><code>&lt;behavior&gt;</code> - <a href="arguments#commandbehavior">CommandBehavior</a><br />The behavior for a command button<br /><code>&lt;command&gt;</code> - <a href="arguments#string">String</a><br /><code>[-c channel]</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>