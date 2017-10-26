This only applies for Minecraft 1.12 and higher. For adding technologies before 1.12, see the [[CraftTweaker support|CraftTweaker]] page. If you don't know how JSON files are structured, you can look at the [Wikipedia article](https://en.wikipedia.org/wiki/JSON#Data_types.2C_syntax_and_example) about it.

## Folder structure
In FTGU, each technology has its own unique id. This id is built from three parts: `domain:tree/name`.
For example, the id of the technology 'stonecraft' is `ftgumod:survival/stonecraft`.

The folder structure is similar to this id. Inside your save folder, you can find a 'data' folder. Inside that folder is a folder called 'technologies'. To start creating new technologies, create a new folder inside the 'technologies' folder. This folder will be the domain. Every folder inside that domain folder will correspond to a separate tree in the Research Book. In vanilla FTGU, these trees are called `survival`, `research`, `construction` and `power`.

Inside one of these tree folders, you can start creating new JSON files.

## JSON structure
Every technology is an object: the first and last characters of the file are always `{` and `}`. Inside the object come five values.

Key | Type | Description
--- | --- | ---
"display" | Object | Display data for the Research Book
"parent" | String | The id of the parent of the technology (optional)
"idea" | Object | The idea recipe
"research" | Object | The research recipe (optional)
"unlock" | Array of [items](https://minecraft.gamepedia.com/Advancements/Conditions/item) | The items unlocked when researched

All together, that forms this JSON structure:

```javascript
{
  "display": {
    // Display data
  },
  "parent": "insert id here",
  "idea": {
    // Idea recipe
  },
  "research": {
    // Research recipe
  },
  "unlock": [
    {
      // Item 1
    },
    {
      // Item 2
    }
  ]
}
```

## Display
Key | Type | Description
--- | --- | ---
"icon" | [Item](https://minecraft.gamepedia.com/Advancements/Conditions/item) | The icon
"title" | [Text](https://minecraft.gamepedia.com/Commands#Raw_JSON_text) | The title
"description" | [Text](https://minecraft.gamepedia.com/Commands#Raw_JSON_text) | The description
"background" | String | Only for technologies that are the root of a tree<br>Points to a texture to be used as the background of the tree page
"x" | Number | The horizontal position on the research tree
"y" | Number | The vertical position on the research tree

```javascript
"display": {
  "icon": {
    // Item data
  },
  "title": "text", // OR:
  "title": {
    // Text data
  },
  "description": "text", // OR:
  "description": {
    // Text data
  },
  "background": "texture",
  "x": 0,
  "y": 0
}
```

## Idea
Key | Type | Description
--- | --- | ---
"amount" | Number | The amount of items required for the idea recipe (1, 2 or 3)
"ingredients" | Array of [items](https://minecraft.gamepedia.com/Advancements/Conditions/item) | The list of items to choose from

```javascript
"idea" {
  "amount": 1,
  "ingredients": [
    {
      // Item 1
    },
    {
      // Item 2
    }
  ]
}
```

## Research
Key | Type | Description
--- | --- | ---
"pattern" | Array of 3 strings | The 3x3 pattern of the recipe<br>Each unique character represents a different item
"key" | Object of [items](https://minecraft.gamepedia.com/Advancements/Conditions/item) | Tells which characters represent what items in the pattern

Items in the research key can have two extra objects

Key | Type | Description
--- | --- | ---
"hint" | [Text](https://minecraft.gamepedia.com/Commands#Raw_JSON_text) | The hint displayed in the Research Table
"decipher" | Object containing a block, its state and [location](https://minecraft.gamepedia.com/Advancements/Conditions/location) | A decipher

```javascript
"research": {
  "pattern": [
    "AAA", // Top row has 3 identical items
    " BB", // Space represents no item: empty
    "CCB"  // Bottom row contains 3 items, 2 of which are unique
  ],
  "key": {
    "A": {
      // Item 1
      // ...
      "hint": "text"
    },
    "B": {
      // Item 2
      // ...
      "hint": {
        // Text data
      }
    },
    "C": {
      // Item 3
      // ...
      "hint": "text",
      "decipher": {
        "block": "minecraft:dirt", // Required if no location
        "state": { // Optional
          "key": "value"
        },
        "location": { // Required if no block
          // Location data
        }
      }
    }
  }
}
```

## Item Types
With forge, [item objects](https://minecraft.gamepedia.com/Advancements/Conditions/item) are of multiple types. These include:

Type | Description
--- | ---
minecraft:item | The item type provided by vanilla Minecraft
forge:ore_dict | An oredictionary entry
immersiveengineering:multiblock | A multiblock from Immersive Engineering (item type added by FTGU)<br>Should only be used in the `unlock` array

Of course, other mods can add other item types (like immersiveengineering:fluid, added by IE).

#### forge:ore_dict
```javascript
{
  "type": "forge:ore_dict",
  "ore": "ingotIron"
}
```

#### immersiveengineering:multiblock
```javascript
{
  "type": "immersiveengineering:multiblock",
  "multiblock": "IE:CokeOven",
  "item": "immersiveengineering:stone_device",
  "data": 0
}
```
Apart from the multiblock, you will also have to specify which item will be used as the icon. This is then structured as a vanilla item type.