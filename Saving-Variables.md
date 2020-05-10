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
## Existing keys:
* `player_pos_id` - used by character
* `player_pos_x` - used by character
* `player_pos_y` - used by character
* `facility` - string with faculty number from 0 to 2. First saved when choosing a faculty.