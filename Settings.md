All settings are processed by the `settings.gd` script. When the game starts, it reads them from the file `user://config.json`. Settings are instantly applied. If the file does not exist, the default settings are applied.

### Stored Parameters:
* Music volume
* Effects volume
* Full screen mode
* Vertical sync
* Selected language
* Number of the last available chapter

### Save
In order to save the settings, you can call the `write_settings` method:
```GDScript
GLOBAL.write_settings()
```