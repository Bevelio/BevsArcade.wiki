## Items in configs
In this plugin you will see a number of times items being used from the configs. but the items have a special format in the configs that must be met for the computer to understand you.

```<ItemMaterial> <Data> <Amount>```

### ItemMaterial
Item material is the name of the item in Bukkit/Spigot's eyes. a list of all material names can be found [List of Bukkit Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html), keep in mind that some blocks are named differently to what you expect such as Glass Pane being called 'THIN_GLASS'

### Data
Data is the date of the item, this is commonly used on blocks with different states, such as Stone, Granite  and Polished Granite, they are all under the name stone but have different Data points. A list of Block Ids and data can be found on [Minecraft Block & Item Ids](http://minecraft-ids.grahamedgecombe.com/)

### Amount
Amount is just the amount of that item