When you save the game, a folder is created with a number 1 greater than the last. 
There should be 3 files in the folder: `config.json`, `data.json` and `screenshot.png`. 
The date and name of the game are saved in the config.
In the `data.json` file there is a path to the scene, as well as copies of inventory and TEMP.
### config.json example
```JSON
{
    "date":"2020-05-10 12:00", "name":"Test"
}
```
### data.json example
```JSON
{
    "inventory":{}, "scene":"res://path/to/scene.tscn", "temp":{}
}
```