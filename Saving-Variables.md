The `storage.gd` script can be used to save variables globally. The storage is cleared when you exit the game.
## Available methods:
* `bool is_saved(key)` - check if there is a key
* `get(key)` - get value by key
* `void save(key, value)` - save value
* `void remove_key(key)` - delete key
## Example:
```GDScript
STORAGE.save("mykey", value)
# Get the value back and delete it
value = STORAGE.get("mykey")
STORAGE.remove_key("mykey")
```
## Player position:
If player.restore_position is true, then player will save position to `STORAGE` when next scene is loading. 
```JSON
"res://path/to/scene.tscn": {
    "player_pos_x": 123.0,
    "player_pos_y": 234.0
}
```