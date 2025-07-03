This page guide through creating an Item Preset and then using the related Molang functions! The `items.json` file contains all Item Presets created and  is where you can add, edit, or remove existing presets. You can also add them using the related commands, see [Commands and Permissions]() for more info! The `items.json` file is a "map" of Item Preset IDs (strings) with a value of options for that item. See the [Item Options](#Item-Options) section below for all of the available options.
> ```json
> {
>   "example_item": {
>     "item": "minecraft:diamond_sword",
>     "amount": 1,
>     "name": "<blue><b>Example Sword",
>     "lore": [
>       "<gray><!i>This is an example item!",
>       "<gray><!i>It can be used to demonstrate item functionality."
>     ]
>   }
> }
>```

# Item Options
Listed below are the available options for configuring a Item Preset.
> ```json
> "example_item": {
>   "item": "minecraft:diamond_sword",
>   "amount": 1,
>   "name": "<blue><b>Example Sword",
>   "lore": [
>     "<gray><!i>This is an example item!",
>     "<gray><!i>It can be used to demonstrate item functionality."
>   ]
> }
>```

## Item (required)
An item identifier (combination of `modid:itemid`). This can be any item, vanilla or modded. Unknown item stacks will default to `minecraft:air`.
> ```json
> "item": "minecraft:stone"
> ```
### Amount
The amount of this that is needed or given, if not overridden by the functions. Defaults to 1.
> ```json
> "amount": 10
> ```
### Name
The name to override the item with. Defaults to the item's normal name if not provided. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "name": "<red>Example Stone"
> ```
### Lore
A list of lore to override the item with. Defaults to an empty list if not provided. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "lore": [
>   "<gray>Example Line 1",
>   "<gray>Example Line 2"
> ]
> ```
### Custom Model Data
This is a shortcut to adding Custom Model Data NBT to the item. 
> ```json
> "custom_model_data": 10
> ```
### NBT
An NBT Compound that is set onto the item. This follows the same formatting as applying NBT to an item via `/give`. No additional NBT is applied if not provided.
> ```json
> "nbt": {
>   "minecraft:enchantments": {
>     "levels": {
>     "minecraft:unbreaking": 3
>     },
>     "show_in_tooltip": false
>   },
>   "minecraft:hide_additional_tooltip": {}
> }
> ```