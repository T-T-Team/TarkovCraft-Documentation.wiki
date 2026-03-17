All entity hitbox definitions are being loaded from data directory: `/data/<namespace>/tarkovcraft/health/`.

You can check already prepared hitbox definitions as example - [data directory](https://github.com/T-T-Team/TarkovCraft-HealthSystem/tree/development/src/main/resources/data/medsystem/tarkovcraft/health)

# Tips
After changing entity hitbox you can always run `/reload` command which will reload your datapacks and use F3+B combination to visualize hitboxes - it should update immediately, however it is VISUAL ONLY - if you want to test health, spawn new entity after the reload!

# Schema
Since full schema is complicated, it will be broken down into several smaller blocks to help you understand the schema
```js
{
  // targets specify for which entities this schema will be applied
  targets: array(entityID), // mandatory
  // limb configuration contains all custom limbs with health pools and more
  limb_configuration: LimbConfiguration, // mandatory
  // state definitions allow you to configure different hitbox positioning/scaling based on entity attributes - for example baby mobs, crouching...
  custom_state_definitions: map( // optional, map of named state to matcher - name can be "crouched" for example
    string(), // entity state name, e.g. "crouching"
    registry(EntityStateMatcher)
  ),
  // configuration of all hitboxes for each state defined above and for each limb
  hitbox_configuration: map( // mandatory, each limb must have defined "default" hitbox transforms
    string(), // limb code from limb configuration, e.g. "head"
    LimbHitboxContainer
  ),
  // GUI configuration for HUD and screen positioning of all limbs
  display_configuration: map( // mandatory, each limb from "limb_configuration" must have defined display
    string(), // limb code from limb_configuration, e.g. "head"
    DisplayData
  ), 
  // Configuration for blood decal colors
  blood_decals: BloodDecalSettings // optional
}
```

## LimbConfiguration
```js
{
  // Which limb is treated as root, usually head
  root_limb: string(), // Mandatory
  // map containing all entity limbs
  // mandatory
  limbs: map(
    string(), // limb code, e.g. "head"
    limbDefinition({
      // limb type, see Enums table for valid values
      type: enum("LIMB_TYPE"), // mandatory
      // whether losing this limb will cause death
      vital: boolean(), // optional, defaults to false
      // health pool for limb - 1 heart = 2
      base_health: positive_float(), // mandatory
      // additional damage configuration attributes, optional
      damage_configuration: damage_configuration({
        // Scale for incoming damage, setting to 0.5 will mean you will receive only 50% of the damage
        scale: float(), // optional, defaults to 1
        // Scaling for transferring damage to other limbs when this limb is already disabled
        // combines with "scale" attribute on the target limb
        transfer_scale: float(), // optional, defaults to 1
        // tag ID for blocking application of specific status effects on this limb
        // you can for example use tag "medsystem:is_fracture" for excluding fractures on limbs as stomach etc
        excluded_status_effects: tag("STATUS_EFFECT") // optional
      })
    })
  )
}
```

## LimbHitboxContainer
```js
map(
  // Each limb has to contain configuration for "default" state!
  string(), // entity state code from custom_state_definitions configuration
  // hitbox definition for selected entity state
  limbHitboxDefinition({
    // configuration for hitbox rotation calculation on X axis - vertical
    pitch: enum("ROTATION_MODE"), // optional, defaults to NONE
    // configuration for hitbox rotation calculation on Y axis - horizontal
    yaw: enum("ROTATION_MODE"), // optional, defaults to NONE
    // actual hitbox definition - position + size
    aabb: aabb({ // mandatory
      // relative hitbox position, list of exactly 3 integers (x, y, z)
      pos: array(integer(), 3), // mandatory
      // hitbox size (radius), list of exactly 2 integers (width, height)
      size: array(integer(), 2) // mandatory
    })
  })
)
```

## DisplayData
```js
{
  // integer list for GUI pos, must contain exactly 2 values (x, y)
  pos: array(integer(), 2),
  // integer list for GUI size, must contain exactly 2 values - (width, height)
  size: array(integer(), 2)
}
```

## BloodDecalSettings
```js
{
  // all possible RGB color codes (#RRGGBB) to be used for decals. Picked randomly from the list
  colors: array(rgbColorCode), // mandatory
  // In case you have defined health file for multiple entities at once, you can override specific entities
  entity_overrides: map(
    entityId, // ID of entity, like "minecraft:skeleton"
    array(rgbColorCode) // list of possible RGB color codes for the entity
  )
}
```

# Example - Husk - with some explanatory comments
<details>
<summary>Click here to see example file</summary>

```json5
{
  // file is applied only for Husk entity
  "targets": "minecraft:husk",

  // defining 3 custom limbs - head, body, legs - with head being the root limb
  // total entity health will be 38HP - 19 hearts
  // losing head or body will kill the entity as these limbs are defined as vital
  "limb_configuration": {
    "root_limb": "head",
    "limbs": {
      "head": {
        "type": "head",
        "vital": true,
        "base_health": 8.0,
        "damage_configuration": {
          "scale": 0.75 // head will receive only 75% of incoming damage
        }
      },
      "body": {
        "type": "torso",
        "vital": true,
        "base_health": 20.0
      },
      "legs": {
        "type": "leg",
        "base_health": 10.0,
        "damage_configuration": {
          "transfer_scale": 0.7 // only 70% damage is transferred to other limbs when legs are disabled - transferred into torso body and head
        }
      }
    }
  },
  // define custom entity states, in this case we have "default" and "baby" hitbox variants
  "custom_state_definitions": {
    "baby": {
      "type": "medsystem:is_baby"
    }
  },
  // define hitboxes for each limb and state
  "hitbox_container": {
    "head": {
      "default": {
        "aabb": {
          "pos": [ 0.0, 1.85, 0.0 ],
          "size": [ 0.275, 0.275 ]
        }
      },
      "baby": {
        "aabb": {
          "pos": [ 0.0, 1.0, 0.0 ],
          "size": [ 0.2, 0.2 ]
        }
      }
    },
    "body": {
      "default": {
        "aabb": {
          "pos": [ 0.0, 1.2, 0.0 ],
          "size": [ 0.25, 0.4 ]
        }
      },
      "baby": {
        "aabb": {
          "pos": [ 0.0, 0.55, 0.0 ],
          "size": [ 0.16, 0.25 ]
        }
      }
    },
    "legs": {
      "default": {
        "aabb": {
          "pos": [ 0.0, 0.4, 0.0 ],
          "size": [ 0.25, 0.4 ]
        }
      },
      "baby": {
        "aabb": {
          "pos": [ 0.0, 0.15, 0.0 ],
          "size": [ 0.1625, 0.15 ]
        }
      }
    }
  },
  // define how the limbs are displayed on HUD or in various health screens
  "display_configuration": {
    "head": {
      "pos": [ 0, -48 ],
      "size": [ 24, 24 ]
    },
    "body": {
      "pos": [ 0, -24 ],
      "size": [ 18, 28 ]
    },
    "legs": {
      "pos": [ 0, 4 ],
      "size": [ 18, 22 ]
    }
  },
  "blood_decals": {
    // husks have greenish blood color
    "colors": "#00722F"
  }
}
```

</details>