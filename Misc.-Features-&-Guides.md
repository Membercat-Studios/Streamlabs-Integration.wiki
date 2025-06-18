This page will go over some of the smaller, but useful features of the plugin that don't fit within any of the other pages.

# Named Collections
A **named collection** is a collection of specific elements within the game that have an associated **name** and (in most cases), an associated ID. Named collections can be used in a few places through the plugin (currently only the [`random_element`](https://github.com/Membercat-Studios/Streamlabs-Integration/wiki/Steps#random_element) and [`extract`](https://github.com/Membercat-Studios/Streamlabs-Integration/wiki/Steps#extract) queries) to interact with certain game features.

The following types of collections are currently supported:
- **`PLAYER`**: A collection of every online player on the server, with the ID being the player's name
- **`ENTITY_TYPE`**: Every available entity type in the game (includes entities like boats and item frames)
- **`LIVING_ENTITY_TYPE`**: Every available **living** entity type in the game (only includes living entities/mobs like pigs and zombies)
- **`ENCHANTMENT`**: Every enchantment available in the game, this might work with **some** custom enchantment plugins (most likely paper plugins), depending on how they register their enchantments
- **`ITEM`**: Every item available in the game
- **`BLOCK`**: Every block in the game (includes blocks like air)
- **`NON_AIR_BLOCK`**: Every block in the game that isn't any kind of air
- **`BIOME`**: Every biome available in the game
- **`STRUCTURE`**: Every structure available in the game

Most queries using named collections will return the ID of the selected collection item. For all collections except **`PLAYER`**, this will be their corresponding minecraft ID, meaning the output of those queries can directly be used in a related command. If a query requires the name of a named collection, most collections will use the English translation of the item in question.