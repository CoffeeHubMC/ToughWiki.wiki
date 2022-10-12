# Abstract

View can be attached to a page. Currently there is no way to attach multiple views to a single page.

Generally speaking view is a component that visualises the page. 
Every page has a default view attached to it.

# Default view
Default view is a chest inventory handled using [IF](https://github.com/stefvanschie/IF).

Example page config:
```yaml
sample:
  title: 'Sample section'
  size: 4
  parent: default
  items:
    - type: 'SPONGE' # supports everything listed here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
      title: 'My Sponge'
      lore:
        - ''
        - '<gradient>Main Page</gradient>'
        - ''
        - '&c&lCLICK HERE'
      slot: 12
      action: BACK # on any interaction send user back to the specified parent
```

