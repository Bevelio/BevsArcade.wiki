# Kits
Kits are a set of items, weapons and abilities given to a player. simply put, it's a name to a group of properties that you want to apply to a player.

## How to create a basic kit


```
# this is inside the file kits.yml
Kits:
  example: #Id Name, this is what the plugin sees (Used in permissions)
    DisplayName: 'Example'
    Icon: COOKIE 0 1
    Slots:
      '0': COOKIE 0 1
```
The kit above is called 'example' with a display name (The name player will only see) 'Example' with the icon of the kit being a cookie and when this kit is applied to the player they get one cookie in their first hot bar slot


Notes: 
      - the user will never see the id name 
      - To learn more about items configs go to the [BevsArcade Item Config Wiki](https://github.com/Bevelio/BevsArcade/wiki/Items)