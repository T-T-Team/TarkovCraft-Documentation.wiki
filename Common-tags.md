Here you can find full overview of custom defined tags which can be used by datapack/modpack/mod devs to accomplish specific functionalities.

# Registries and their tags
- [medsystem:status_effect](https://github.com/T-T-Team/TarkovCraft-Documentation/wiki/Common-tags#status-effects---datamedsystemtagsmedsystemstatus_effect)
  - `medsystem:disabled`
  - `medsystem:movement_restricting`
  - `medsystem:is_pain_causing`
  - `medsystem:is_pain_relief`
  - `medsystem:is_bleed`
  - `medsystem:is_fracture`
- [minecraft:damage_type](https://github.com/T-T-Team/TarkovCraft-Documentation/wiki/Common-tags#damage-types---datamedsystemtagsdamage_type)
  - `medsystem:bleed_causing`
  - `medsystem:fracture_causing`
  - `medsystem:is_generic`
  - `medsystem:movement_restricted`
- [minecraft:entity_type](https://github.com/T-T-Team/TarkovCraft-Documentation/wiki/Common-tags#entity-types---datamedsystemtagsentity_type)
  - `medsystem:no_limb_hit_approximation`

## Status effects - `data/medsystem/tags/medsystem/status_effect/`
### medsystem:disabled
```json
{
  "values": []
}
```
Acts as global toggle for disabling certain status effects. Does not affect already existing status effects on entities

### `medsystem:movement_restricting`
```json
{
  "values": [
    "#medsystem:is_fracture"
  ]
}
```
Having status effect with this tag prevents sprinting and causes damage on jumping (or sprinting with pain relief effect)

### `medsystem:is_pain_causing`
```json
{
  "values": [
    "medsystem:fracture",
    "medsystem:wound",
    "medsystem:injury_recovery"
  ]
}
```
These effects cause the pain blur effect

### `medsystem:is_pain_relief`
```json
{
  "values": [
    "medsystem:pain_relief"
  ]
}
```
These effects cancel pain blur effect and allow sprinting while having any movement restricting condition active

### `medsystem:is_bleed`
```json
{
  "values": [
    "medsystem:bleed"
  ]
}
```
Having any bleed effects active prevent blood regeneration

### `medsystem:is_fracture`
```json
{
  "values": [
    "medsystem:fracture"
  ]
}
```
Used for status effect exclusion on stomach/body/head limbs for players (only in default health container, could be changed to any other tag)

## Damage types - `data/medsystem/tags/damage_type/`
### `medsystem:bleed_causing`
```json
{
  "values": [
    "#minecraft:is_projectile",
    "#minecraft:is_explosion",
    "#minecraft:is_fall",
    "#neoforge:is_physical"
  ],
  "remove": [
    "minecraft:sweet_berry_bush",
    "minecraft:cactus",
    "minecraft:sting",
    "minecraft:in_wall",
    "minecraft:ender_pearl"
  ]
}
```
Getting damaged from any of these damage types has chance to cause bleeds

### `medsystem:fracture_causing`
```json
{
  "values": [
    "#minecraft:is_explosion",
    "#neoforge:is_physical"
  ],
  "remove": [
    "minecraft:sweet_berry_bush",
    "minecraft:cactus",
    "minecraft:sting",
    "minecraft:in_wall",
    "#minecraft:is_fall"
  ]
}
```
Getting damaged from any of these damage types has chance to cause fractures. Falls are disabled as that damage type is handled and calculated separately.

### `medsystem:is_generic`
```json
{
  "replace": false,
  "values": [
    "#neoforge:is_magic",
    "medsystem:toxic_side_effect",
    "medsystem:bleed"
  ]
}
```
Forces usage of generic damage calculator where incoming damage is split evenly between all available limbs

### `medsystem:movement_restricted`
```json
{
  "values": [
    "medsystem:fracture"
  ]
}
```
Used to correctly target movement restricted limbs when taking damage from movement with fractures for example

## Entity Types - `data/medsystem/tags/entity_type/`
### `medsystem:no_limb_hit_approximation`
```json
{
  "values": [
    "minecraft:player"
  ]
}
```
Enforces strict hit detection for specified entities. Meaning that missing the modular hitbox will not cause any damage at all instead of approximating the nearest hitbox for damage