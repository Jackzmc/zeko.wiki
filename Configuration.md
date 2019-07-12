Most of the configuration at this time is with environmental variables.

**\* Required**
```*TOKEN = discord bot token
LOGGER_DEBUG_LEVEL = debug level of logger. Will be ignored if PRODUCTION is true
LOADER_AUTO_RELOAD = enable auto reloading of modules/commands/events
DATABASE_AUTOSAVE_INTERVAL = duration (ms) to autosave data.db & settings.db
UPDATER_IGNORE_[minor/patch] = Updater will ignore minor or patch updates
OWNER_IDS = gives access to eval command. Comma separated list of ids
```
In newer versions, there might be a new settings system that any module/command could edit, 
which would be stored in the `db/` folder