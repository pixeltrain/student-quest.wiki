In order to switch to another scene through a smooth transition, you can use the SCENES object.
```GDScript
SCENES.load_scene(path: String, fade_in := true, fade_out := true) -> void
```
Example:
```GDScript
SCENES.load_scene("res://Scenes/scene.tscn")
```
Optionally, you can disable the animation before or after.
```GDScript
# Show the next scene instantly, without animation
SCENES.load_scene("res://Scenes/scene.tscn", false, false)
```
The loading script will automatically check whether the player's position needs to be saved.