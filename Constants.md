# Constants

FTGU allows the user to create constants for their custom technologies. A constant is a list of items which can be given a name and used with a technology JSON file using the prefix `#`.

## Constant JSON file

To create the constants file you **MUST** name it `_constants.json` or it will not work. FTGU follows a strict folder structure similar to that of vanilla advancements. In this case, the `_constants.json` goes inside your domain folder. So for the structure of `domain:tab/tech` you would place the constants inside `domain:_constants.json`

* domain/
  * _constants.json
  * tab/
     * tech1.json
     * tech2.json
  * tab2/
     * tech1.json
     * tech2.json

## Creation of a Constant

```javascript
[
  {
    "ingredient": [ // A list of items
      {
        "item": "minecraft:stone_slab",
	"data": 3
      },
      {
        "item": "minecraft:stone_stairs"
      },
      {
        "item": "minecraft:cobblestone_wall",
	"data": 0
      },
	  {
        "item": "minecraft:cobblestone_wall",
	"data": 1
      }
    ],
    "name": "cobble" // The name of the constant
  }
]
```
## Usage

You can use the constant in any technology file as long it is inside the same domain folder.

```javascript
{
   "item": "#cobble"
}
```

For a large constant file as a reference take a look [here](https://github.com/Astavie/From-the-Ground-Up/tree/1.12/src/main/resources/assets/ftgumod/technologies). **In this case, _constants.json is inside the technologies folder. This is because inside mod .jar files **`domain`** and **`technologies`** are flipped. (This will also become the norm in 1.13.)**
