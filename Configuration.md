Most of the configuration at this time is with environmental variables.

**\* Required**
```
*TOKEN = discord bot token
PREFIX = the prefix to use for the bot. Word based need a space with quotes around it
LOGGER_DEBUG_LEVEL = debug level of logger. Will be ignored if PRODUCTION is true
LOADER_AUTO_RELOAD = enable auto reloading of modules/commands/events
DATABASE_AUTOSAVE_INTERVAL = duration (ms) to autosave data.db & settings.db
UPDATER_IGNORE_[minor/patch] = Updater will ignore minor or patch updates
OWNER_IDS = gives access to eval command. Comma separated list of ids
```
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