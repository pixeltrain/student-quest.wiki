The game has a dialogue system. Each dialogue should be written in json format and saved in the `Dialogs` folder.
### File structure
```JSON
{
    "0": {"name": "Somebody",     "text": "You're breathtaking!",    "next":"1"},
    "1": {"name": "Someone else", "text": "You're all breathtaking!"}
}
```
The `next` field is optional. If it is not found, then the dialogue will end.

### API
Suppose the file is saved as a `Dialogs/1.json`. To show it to the player, you need to write the command:
```GDScript
DIALOG.show("res://Dialogs/1.json")
```
Or
```GDScript
# Don't forget to select the file
export (String, FILE, "*.json") var path
DIALOG.show(path)
```
The second call option allows you to call a method on a specific object after the end of the dialog
```GDScript
# Script is attached to /root/Control node

func myfunc(arg) -> void:
    pass

DIALOG.show(path, "/root/Control", "myfunc", "value")
```
### Localization
You can use `id` from the `strings.csv` file so that the dialog displays correctly in different languages.