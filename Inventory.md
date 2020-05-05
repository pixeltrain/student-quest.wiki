The inventory system consists of 2 components. The first stores the available objects in itself, is able to save and load them. The second object deals with the display of objects on the screen.
## Currently available object types:
* key

## API

### Loading Saved Data
```GDScript
# This will read GLOBAL.loaded
INVENTORY._load()
```
### Data storage
```GDScript
# This will read GLOBAL.loaded too
INVENTORY._write()
```

### Is there an object in inventory?
```GDScript
INVENTORY.has_item("object_type")
```
### Get the number of items of this type
```GDScript
INVENTORY.item_count("object_type")
```
### Add item
```GDScript
INVENTORY.add_item("object_type")
```
### Remove item
```GDScript
INVENTORY.remove_item("object_type")
```
### Get all types of items available
```GDScript
INVENTORY.get_keys()
```