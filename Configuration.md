Most of the configuration at this time is with environmental variables.

### Setup
To create these settings, you need to create a `.env` file.

Then in the file you can put the keys below in the format `KEY=VALUE`

Quotes are only required if there are symbols or want to keep white spaces on the edges

### Environmental Variables
* **TOKEN [required]** - Your discord bot token from https://discordapp.com/developers
* **PREFIX** - The prefix to use for the bot. Word based need a space with quotes around it
* **LOGGER_DEBUG_LEVEL** - Debug Level of logger. Will be ignored if PRODUCTION is set
* **LOADER_AUTO_RELOAD** - Enable auto reloading of modules, commands, and events
* **DATABASE_AUTOSAVE_INTERVAL** - Duration (ms) to autosave data.db & settings.db [not used atm]
* **OWNER_IDS** - A comma separated list of discord account ids
* **UPDATER_IGNORE_[MINOR/PATCH]** - Tell updater to ignore minor or patch updates

In newer versions, there might be a new settings system that any module/command could edit, 
which would be stored in the `db/` folder

#### Prefix Information
The prefix is optional and will default to `>`
If you want to just use a symbol, simply make the prefix that symbol
```env
PREFIX=;
```
but if you want to use a word like "alexa" or "zeko":
```env
PREFIX="zeko "
```