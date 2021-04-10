##### Previous: [Folder Structure](JSON)

---

Examples of technology files: [click here](https://github.com/Astavie/From-the-Ground-Up/tree/1.12/src/main/resources/assets/ftgumod/technologies)

Technology files are similar to Minecraft advancement files. They have a display tag, can have requirements, and can even have rewards. Everything in the file is inside an object `{}`. These are the possible tags inside that object:

| **Name** | **Type** | **Description** |
|-|-|-|
| `display` | Object `{}` | **Required:** Contains how the technology should be displayed in the research book |
| `parent` | String `""` | The id of this technology's parent |
| `start` | Boolean `true`/`false` | If set to true, the technology is automatically researched at the start of a new game |
| `copy` | Boolean `true`/`false` | If set to false, the technology cannot be copied using the research book |
| `criteria` | Object `{}` | A list of advancement criteria that need to be fulfilled to unlock this technology |
| `requirements` | Array `[]` | An array of arrays of criteria. If all of the arrays inside the requirements array have at least one criterion met, the technology is unlocked |
| `idea` | Object `{}` | Contains the idea recipe of the technology |
| `research` | Object `{}` | Contains the research recipe of the technology |
| `unlock` | Array `[]` | A list of items that can be crafted when the research is finished |
| `rewards` | Object `{}` | A list of advancement rewards that are given when the research is finished |

`display`, `criteria`, `requirements`, and `rewards` are directly taken from the [Advancement JSON Format](https://minecraft.gamepedia.com/Advancements#JSON_Format), with one difference: inside the `display` tag, you can set the x and y coordinates of a technology inside the research book, e.g.
```javascript
{
    "display": {
        "x": 10,
        "y": 6
    }
}
```

### Idea Recipe
The idea recipe is set with the `idea` object. The object contains two tags: `amount` and `ingredients`. `amount` is a number from 1 to 3. It says how many unique items in the idea table the idea needs to complete. `ingredients` is a list of [Items](Items) that can be chosen from. It needs to include at least `amount` amount of items.

Example:
```javascript
{
   "idea": {
       "amount": 2,
       "ingredients": [
            {
                "item": "minecraft:stone",
                "data": 0
            },
            {
                "item": "minecraft:cobblestone"
            },
            {
                "item": "minecraft:dirt",
                "data": 0
            }
       ]
   } 
}
```

### Research Recipe
The research recipe is set with the `research` object. If not set, the idea table will give the player the research parchment directly. There are two types of puzzles you can choose from: `ftgumod:match` and `ftgumod:connect`. Which one you're using is specified with the `type` tag.

#### Match Puzzle
Apart from the `type` tag, a match puzzle also contains a `pattern` and a `key` tag.

The `pattern` tag is an array of strings, where each unique character is a different item. The pattern must be an array of 3 strings, and string needs to be 3 characters long. Each string is a row in the research table. A space can be used if a spot should contain no items.

The `key` tag is an object that encodes what character belongs to what item. Each object inside can contain another three tags: `item`, `hint`, and `decipher`. `item` is an [Item](Items), `hint` is a text component containing the starting hint, and `decipher` is optional and contains the clearer hints when you inspect a block. `decipher` is an array of objects. Each object contains a `hint` and a `decipher`. The `decipher` is a [Location](https://minecraft.fandom.com/wiki/Template:Nbt_inherit/conditions/location/template).

Example:
```javascript
{
    "research": {
        "type": "ftgumod:match",
        "pattern": [
            "   ",
            "CIC",
            "CFC"
        ],
        "key": {
            "C": {
                "item": {
                    "item": "minecraft:cobblestone"
                },
                "hint": "Insulator"
            },
            "I": {
                "item": {
                    "item": "minecraft:iron_ore"
                },
                "hint": "Smelt"
            },
            "F": {
                "item": {
                    "item": "minecraft:furnace"
                },
                "hint": "Heat",
                "decipher": [
                    {
                        "hint": "Smelter",
                        "decipher": {
                            "block": "minecraft:coal_block"
                        }
                    },
                    {
                        "hint": "Furnace",
                        "decipher": {
                            "block": "minecraft:furnace"
                        }
                    }
                ]
            }
        }
    }
}
```

#### Connecting Puzzle
Apart from the `type` tag, a connecting puzzle contains a `left` and `right` tag. Both of these are [Items](Items).

Example:
```javascript
{
    "research": {
        "type": "ftgumod:connect"
        "left": {
            "item": "minecraft:planks",
            "data": 0
        },
        "right": {
            "item": "minecraft:wool",
            "data": 0
        }
    }
}
```

### Unlocks
The `unlock` tag is an array of [Items](Items). These items are unlocked when the technology is researched.

Example:
```javascript
{
    "unlock": [
        {
            "item": "minecraft:glass"
        },
        {
            "item": "minecraft:stained_glass",
            "data": 32767 // Wildcard value, all stained glass will be unlocked
        }
    ]
}
```

### Mod Compatability
#### Game Stages
If you have [Game Stages](https://minecraft.curseforge.com/projects/game-stages) installed, technologies be unlocked by or unlock stages. Locking a technology until a stage is reached is easy: just add the `gamestage` tag, e.g. `{ "gamestage": "iron_age" }`

To make a technology unlock a stage, you need to add an unlock of type `gamestages:stage`. Inside you have a `stage` tag (what stage is unlocked) and a `message` tag (what message is sent to the player). If `message` is missing, it will send the default Game Stage message.

Example:
```javascript
{
    "unlock": [
        {
            "type": "gamestages:stage",
            "stage": "iron_age",
            "message": "You have now entered the Iron Age!"
        }
    ]
}
```

#### Immersive Engineering
If you have [Immersive Engineering](https://minecraft.curseforge.com/projects/immersive-engineering) installed, technologies are able to lock the forming of multiblock structures. To do this, you add an unlock of type `immersiveengineering:multiblock`. Inside is also a `multiblock` tag.

Example:
```javascript
{
    "unlock": [
        {
            "type": "immersiveengineering:multiblock",
            "multiblock": "IE:CokeOven"
        }
    ]
}
```
