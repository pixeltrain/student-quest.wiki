There is a TEMP object for this. 
## Available methods:
* `is_saved(key)` - check if there is a key
* `get(key)` - get value by key
* `save(key, value)` - save value
* `remove_key(key)` - delete key
## Example:
```GDScript
TEMP.save("mykey", value)
# Get the value back and delete it
value = TEMP.get("mykey")
TEMP.remove_key("mykey")
```
## Player position:
If player.restore_position is true, then player will save position to `TEMP` when next scene is loading. 
```JSON
"res://path/to/scene.tscn": {
    "player_pos_x": 123.0,
    "player_pos_y": 234.0
}
```