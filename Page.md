# Abstract
Page is a named data container, e.g. it contains a title, size, parent, items and their info.
Every page has a [view](https://github.com/CoffeeHubMC/ToughWiki/wiki/View) (if applicable).

# Modifiers
Every page can have modifiers. Modifiers can be used by views/plugins.
```yml
sample:
  size: 4
  title: 'Sample'
  modifiers:
    my_attr_name: my_attr_value
    ...
```


# Actions
Actions are specified in the item config.  
If the action is specified at the top level, it executes on any interaction with an item.

Currently 2 types of specific interactions supported:
```yaml (example)
leftClickAction:
   goto: pvp
rightClickAction:
   goto: farm
```

## GOTO
Specified as `goto: <view_name>`. Opens a view.
## BACK
Specified as `action: BACK`. Opens a parent view.
## CLOSE
Specified as `action: CLOSE`. Closes the current view.
## COMMAND
Specified as `command: <command_WITHOUT_SLASH>` (example: `command: tp 0 70 0`). 
Executes a command as a viewer.  
Supports placeholders.
## SOUND
Specified as 
```yaml
sound: minecraft:ui.button.click # required
volume: 1 # optional
pitch: 1 # optional
```
Plays the sound. 
## SWITCH
Works only with Default View. Specified as: `switchTo: <reference>`.  

Requires a reference to an item.  
Reference is specified for an item config as such:
```yaml
items:
  ...
  - type: 'OAK_PLANKS'
    switchTo: 'iron'
  - type: 'IRON_INGOT'
    ref: 'iron'
```
So that clicking on OAK_PLANKS will switch an item in the target slot to IRON_INGOT (which has a ref `iron`)

# Item Modifiers (attributes, props)
Every item has their modifiers as the page does. They can be used by views/plugins.

# Example page config
```yaml (plugins/ToughWiki/pages/example.yml)
example:
  title: Example
  size: 4 # 4 x 9
  parent: default # parent of this page
  items: []
```
