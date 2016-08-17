# Templates
**First of all, you can't combine every WorldProvider with each WorldType!**

I'll provide a list with known combinations but it isn't done yet.

## Default Templates

```json
{
  "templates": [
    {
      "name": "overworld", 
      "settings": [
        { "type": "worldProvider", "name": "overworld" }
      ]
    },
    {
      "name": "nether",
      "settings": [
        { "type": "worldProvider", "name": "nether" }
      ]
    },
    {
      "name": "end",
      "settings": [
        { "type": "worldProvider", "name": "end" }
      ]
    }
  ]
}
```

## Template Configuration 
The minimal configuration for a template is a name and WorldProvider. ( See default templates )

**Example "Void World"**
```json
{
  "templates": [
    {
      "name": "void",
      "settings": [
        { "type": "worldProvider", "name": "overworld" },
        { "type": "worldType", "name": "flat" },
        { "type": "generatorOptions", "value": "255x0" },
        { "type": "seed", "value": "12345" }
      ]
    }
  ]
}
```
### Template Name (Required)
```json 
"name": "void"
```
Blanks are not allowed. All other signs should work. :)

### WorldProviderSetting (Required)
```json 
{ "type": "worldProvider", "name": "overworld" }
```
You can list ingame all available WorldProvider with the `/yadm list provider` Command.

Next TODO :)