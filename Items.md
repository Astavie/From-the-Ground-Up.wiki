### Basic items

In the FTGU technology JSON format, the most basic Item is a string `""`. This can either be in the format `"modid:itemid"` or in the format `"#constant"` (see [[Constants]]). Examples:

* `"minecraft:fishing_rod"`
* `"#tool"`

Some items have multiple metadata values. If this is the case, the metadata *must* be specified. This is done like so:

```javascript
{
    "item": "minecraft:sapling"
    "data": 0
}
```

To specify that *any* data is valid, you use the wildcard value `32767`.

```javascript
{
    "item": "minecraft:sapling",
    "data": 32767
}
```

### Other item types

To match items that cannot be matched with the method above, you can use different item types.

##### `"minecraft:item"`

The default type, same as above.

```javascript
{
    "type": "minecraft:item", // Can be omitted
    "item": "minecraft:sapling",
    "data": 32767
}
```

##### `"minecraft:empty"`

Matches an empty item stack. Not sure when you'd want to use this.

```javascript
{
    "type": "minecraft:empty"
}
```

##### `"minecraft:item_nbt"`

Matches an item stack with the exact nbt data specified.

```javascript
{
    "type": "minecraft:item_nbt",
    "item": "minecraft:skull",
    "data": 3,
    "nbt": { "SkullOwner": "Astavie" }
}
```

##### `"forge:ore_dict"`

Matches all items in the ore dictionary.

```javascript
{
    "type": "forge:ore_dict",
    "ore": "ingotCopper"
}
```

##### `"ftgumod:fluid"`

Matches all items that have a specific fluid.

```javascript
{
    "type": "ftgumod:fluid",
    "fluid": "water",
    "count": 250 // optional, must have at least this amount of mB inside
}
```

##### `"ftgumod:enchantment"`

Matches all items that are enchanted.

```javascript
{
    "type": "ftgumod:enchantment",
}
```

##### `"ftgumod:mod"`

Matches all items of a mod.

```javascript
{
    "type": "ftgumod:mod",
    "modid": "immersiveengineering"
}
```