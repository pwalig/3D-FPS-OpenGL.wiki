# Description
Json file containing scripts in a scene. And scene loader directives. If `"type"` == `"load_scene"` then scene pointed by `"scene"` argument will be loaded too.

# Example
```json
{
  "scripts": [
    {
      "type": "my_script",
      "name": "script1",
      "args": {
      }
    },
    {
      "type": "my_script",
      "name": "script2",
      "args": {
      }
    },
    {
      "type": "load_scene",
      "args": {
            "scene" : "example_scene.json"
      }
    }
  ]
}
```