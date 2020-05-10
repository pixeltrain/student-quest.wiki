All settings are processed by the `GLOBAL` script. When the game starts, it reads them from the file `user://config.json`. Settings are instantly applied. If the file does not exist, the default settings are applied.

### Stored Parameters:
* Music volume
* Effects volume
* Full screen mode
* Vertical sync
* Selected language
* The largest number of saved game
* The path to the player *(not saved)*

### Save
In order to save the settings, you can call the `write_settings` method:
```GDScript
GLOBAL.write_settings()
```