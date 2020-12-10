The game has a dialogue system. Each dialogue should be written in json format and saved in the `Dialogs` folder.
### File structure
```JSON
[
    {"name": "Somebody",     "text": "You're breathtaking!"},
    {"name": "Someone else", "text": "You're all breathtaking!"}
]
```

### API
Suppose the file is saved as a `Dialogs/1.json`. To show it to the player, you need to write the command:
```GDScript
DIALOG.show("res://Dialogs/1.json")
```
Or
```GDScript
# Don't forget to select the file
export (String, FILE, "*.json") var path

var _ready() -> void:
    DIALOG.show(path)
```
The second call option allows you to call a method on a specific object after the end of the dialog
```GDScript
func myfunc(arg) -> void:
    pass

DIALOG.show(path, get_path(), "myfunc", "value")
```
### Localization
You can use `id` from the `*.csv` file so that the dialog displays correctly in different languages. Typically, a line of dialogue is written like this:
```
D_<SUBCHAPTER_NAME>_<DIALOG_NAME>_<LINE_NUMBER>
```
For example:
```
D_BEGINNING_SINGER_1
```

### Ready-to-use scripts
The game has a `DialogLoader` class for calling a dialog when loading a scene. It allows you to configure many parameters. In addition, the game has two triggers that can show a dialog when activated. One of them requires confirmation, the other does not.