# Weight system
Weight system is basically pretty simple - more heavier items in inventory mean bigger impact on your movement.

However since normal Minecraft would quickly become unplayable with having to carry hundreds of blocks and items we decided to define weights only for modded items from other modules (such as medicine from Medical system), but nothing prevents you from customizing it to your liking - see [guide](https://github.com/T-T-Team/TarkovCraft-Documentation/wiki/Add-item-weight) for adding weight to items.

## How it works
Game calculates weight of your entire inventory by taking each item weight, multiplying it by stack count and then calculating weight effects based off total weight. The system also includes container items (such as shulker boxes, bundles) in the calculation, so even contents held within these items are considered for total weight calculation.

Since weight is defined as item data component, you can give yourself items with custom weight defined like this:
`/give @a minecraft:brick[tarkovcraft_core:weight=5000]` - weight is defined in grams

Weight is then displayed within item tooltip (shows total item value, so if you had 3 bricks it would show 15kg)
![item_weight](https://github.com/T-T-Team/TarkovCraft-Documentation/blob/main/images/core/item_weight.png?raw=true)

## Weight effects
Weight effects kick in after carrying more items than is your weight limit (by default 20kg). Being overweight affects these following attributes:
- Movement speed
- Jump height
- Safe fall distance - you will be hurt when falling for example from just 2 block height instead of 5
- Step height - when being massively overweight, you won't be able to jump on a single block for example

To see your total weight, open the Character menu using the `O` key. You can also check your actual weight limit attribute when you have command permissions - use command:
`/tarkovcraft attribute tarkovcraft_core:weight_limit @s`
![total_weight](https://github.com/T-T-Team/TarkovCraft-Documentation/blob/main/images/core/total_weight.png?raw=true)

