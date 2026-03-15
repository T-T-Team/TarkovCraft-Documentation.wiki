# Skill system
Skill system allows you to progressively level up your abilities by performing certain actions. This can be for example increasing your weight limit for carrying items, more efficient armor repairs or basically anything you can think of.

Your skills can be seen via Skill tab within Character menu - `O` key by default
![skills](https://github.com/T-T-Team/TarkovCraft-Documentation/blob/main/images/core/skills.png?raw=true)

Hovering over skill icon (left side) will show you what levels up the skill and hovering over the buff icons (right above exp progress) will show you gained bonuses

_Skill system can be disabled in config_

## Memory
As in real life, not performing action for longer time period means you will forget it and get worse at the action. We simulate it for selected skills by tracking when was the last time you leveled each skill and slowly lose skill progress if you have not progressed the skill in specified time interval. You can completely disable the memory functionality via config.

## Default skills
### Memory
Leveled up with each XP pickup either from exp bottles, crafting or mob loot. Increases time interval for forgetting skills and also decreases the forget amount.
On max level completely disables the skill forgetting feature.

### Strength
Leveled up by sprinting while overweight (carrying more weight than your weight limit allows) as long as [weight system](https://github.com/T-T-Team/TarkovCraft-Documentation/wiki/Weight-system) is enabled in config. Leveling this skill will increase your weight limit (up to +30kg) and reduce the overweight effects (up to 25% reduction)

## Commands
For testing purposes, you can give yourself any skill level using the tarkovcraft command:
`/tarkovcraft skill tarkovcraft_core:strength @s level 100` - this will give you level 100 strength