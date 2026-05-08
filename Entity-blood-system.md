Blood system is entity based - each entity needs to have its own configuration file.

These files need to be in: `/data/<namespace>/tarkovcraft/blood_system/entity/` - see [examples](https://github.com/T-T-Team/TarkovCraft-HealthSystem/tree/development/src/main/resources/data/medsystem/tarkovcraft/blood_system/entity)

# Schema
```js
{
  // list of entities for which this config file is applied
  entity_types: array(entityId), // mandatory

  // weighted list of all available blood types for entity
  blood_types: map( // mandatory
    bloodTypeId, // blood type ID from blood configuration
    positive_integer() // weight (chance) for this blood type to be assigned. Bigger number = bigger chance
  ),

  // max blood volume in litres
  blood_volume: float(), // mandatory

  // blood recovery per tick - either constant number or attribute based
  blood_recovery: attributeNumber({ // mandatory
    constant: float(), // constant recovery value
    attribute: attributeId // attribute based recovery value
  }),

  // additional attributes, mostly visuals. All float values work with blood level percentage
  blood_effect_attributes: bloodEffectAttributes({ // optional
    // at which % blood volume pain effect appears after bloodloss
    pain_threshold: float(), // optional, defaults to 0.0 - no pain effect

    // at which blood volume % grayscale effect starts appearing
    grayscale_start: float(), // optional, defaults to 1.0
    
    // at which blood volume % grayscale effect stops getting more intense
    grayscale_end: float(), // optional, defaults to 0.0

    // stage configuration for bloodloss status effect - at which blood volume % which stage is applied
    blood_loss_effect: map( // optional, default to empty - no blood loss effect
      enum("BLOOD_LOSS_STAGE"),
      float()
    )
  }), 

  // unconscious mode configuration for this entity
  unconscious_mode: unconsciousMode({ // optional
    // if unconscious mode can be applied to this entity
    enabled: boolean(), // optional, defaults to true

    // if entity should become downed instead of immediately dying
    downed_on_death: boolean(), // optional, defaults to false

    // experimental, if entity has custom renderer for unconscious mode
    custom_pose: boolean(), // optional, defaults to false

    // new entity size when unconscious - width, height
    unconscious_dimensions: array(float(), 2) // optional, defaults to [1.0, 1.0]
  }),

  // shock attributes for entering pain shock unconscious mode based on damage and effects received
  shock_attributes: shockAttributes({ // optional
    // multiplier for all shock values received
    reception_multiplier: float(), // optional, defaults to 1.0

    // how much shock amount is recovered on each tick
    recovery_rate: float(), // optional, defaults to 0.0005

    // how much shock amount is recovered on each tick while already unconscious due to pain shock
    in_shock_recovery_multiplier: float(), // optional, defaults to 0.1

    // how much shock must be accumulated to enter pain shock unconscious mode
    unconscious_threshold: float(), // optional, defaults to 0.75

    // at what shock value you must be in order to recover from pain shock
    unconscious_wake_up_threshold: float() // optional, defaults to 0.15
  }),

  // additional effects which should be applied based on entity blood level
  effect_list: array(bloodEffect({ // optional
    volume_range: numberRange({
      mode("NUMBER_RANGE_MODE"), // optional, defaults to "inclusive"
      from: registry(NumberProvider), // mandatory
      to: registry(NumberProvider) // mandatory
    }),
    // list of effects applied when entity blood level is within the specified range
    effects: array(registry(BloodLevelEffect))
  }))
}
```

## Example file - player
<details>
<summary>Click here to see full file</summary>

```json5
{
  // Applied to players
  "entity_types": [
    "minecraft:player"
  ],
  // available blood types
  "blood_types": {
    // by default, all players have only AB+ blood type
    "medsystem:ab_positive": 1
  },
  // 5L blood pool
  "blood_volume": 5.0,
  // Recovery is based on attribute - which can then be influenced by skills and so on
  "blood_recovery": {
    "attribute": "medsystem:blood_regeneration_amount"
  },
  // custom visual effects
  "blood_effect_attributes": {
    // Losing 20% of blood will start causing pain
    "pain_threshold": 0.8,
    // Losing 10% of blood will start applying grayscale effect
    "grayscale_start": 0.9,
    // Grayscale effect won't get more intense after losing 35% and more of blood
    "grayscale_end": 0.65,
    // players will get bloodloss status effect
    "bloodloss_effect": {
      "mild": 0.9, // after losing 10% of blood you will get Mild blood loss
      "moderate": 0.8, // losing 20% of blood is Moderate blood loss
      "severe": 0.65 // and losing 35% of blood is Severe blood loss
    }
  },
  "unconscious_mode": {
    // players can be unconscious
    "enabled": true,
    // players become downed instead of dying
    "downed_on_death": true,
    // override renderer with custom unconscious pose
    "custom_pose": true
  },
  "shock_attributes": {
    "reception_multiplier": 1.0,
    "recovery_rate": 0.0025,
    "in_shock_recovery_multiplier": 0.35,
    "unconscious_threshold": 0.75,
    "unconscious_wake_up_threshold": 0.15
  },
  // list of debuffs applied based on blood volume
  "effect_list": [
    {
      // [0.0L, 1.25L)
      "volume_range": {
        "mode": "inclusive_exclusive",
        "from": 0.0,
        "to": 1.25
      },
      "effects": [
        // player starts dying
        {
          "type": "medsystem:death"
        },
        // player is unconscious
        {
          "type": "medsystem:unconscious",
          "duration": "15s",
          "options": {
            "allow_skip": false,
            "allow_downed": false,
            "label": {
              "translate": "label.medsystem.unconscious.info.low_blood_level"
            }
          }
        }
      ]
    },
    {
      // [1.25L, 2.0L)
      "volume_range": {
        "mode": "inclusive_exclusive",
        "from": 1.25,
        "to": 2.0
      },
      "effects": [
        // player is unconscious
        {
          "type": "medsystem:unconscious",
          "duration": "5s",
          "options": {
            "allow_skip": true,
            "allow_downed": false,
            "label": {
              "translate": "label.medsystem.unconscious.info.low_blood_level"
            }
          }
        },
        // if unconscious mode prevents waiting in empty server for example, player will die instead
        {
          "type": "medsystem:apply_unconscious_config"
        }
      ]
    },
    {
      // [2.0L, 3.25L)
      "volume_range": {
        "mode": "inclusive_exclusive",
        "from": 2.0,
        "to": 3.25
      },
      "effects": [
        // player has random (from config) chance to lose consciousness
        {
          "type": "medsystem:configurable_unconscious",
          "chance": {
            "attribute": "medsystem:random_blackout_chance"
          },
          "options": {
            "allow_skip": false,
            "label": {
              "translate": "label.medsystem.unconscious.info.random_unconsciousness"
            }
          }
        },
        // reduce movement speed
        {
          "type": "medsystem:add_vanilla_attribute_modifier",
          "attribute": "minecraft:movement_speed",
          "modifier": {
            "id": "medsystem:blood_system",
            "amount": -0.3,
            "operation": "add_multiplied_total"
          }
        },
        // reduce weight limit
        {
          "type": "medsystem:add_attribute_modifier",
          "attribute": "tarkovcraft_core:weight_limit",
          "modifier": {
            "type": "tarkovcraft_core:multiply",
            "id": "6079d919-84b8-4e8b-9639-bbfd8d313ee1",
            "value": 0.5
          }
        }
      ]
    },
    {
      // [3.25L, 4.0L)
      "volume_range": {
        "mode": "inclusive_exclusive",
        "from": 3.25,
        "to": 4.0
      },
      "effects": [
        // Reduce movement speed
        {
          "type": "medsystem:add_vanilla_attribute_modifier",
          "attribute": "minecraft:movement_speed",
          "modifier": {
            "id": "medsystem:blood_system",
            "amount": -0.2,
            "operation": "add_multiplied_total"
          }
        },
        // Reduce weight limit by 25%
        {
          "type": "medsystem:add_attribute_modifier",
          "attribute": "tarkovcraft_core:weight_limit",
          "modifier": {
            "type": "tarkovcraft_core:multiply",
            "id": "6079d919-84b8-4e8b-9639-bbfd8d313ee1",
            "value": 0.75
          }
        }
      ]
    },
    {
      // [4.0L, 4.5L)
      "volume_range": {
        "mode": "inclusive_exclusive",
        "from": 4.0,
        "to": 4.5
      },
      "effects": [
        // Reduce movement speed
        {
          "type": "medsystem:add_vanilla_attribute_modifier",
          "attribute": "minecraft:movement_speed",
          "modifier": {
            "id": "medsystem:blood_system",
            "amount": -0.1,
            "operation": "add_multiplied_total"
          }
        },
        // Reduce weight limit
        {
          "type": "medsystem:add_attribute_modifier",
          "attribute": "tarkovcraft_core:weight_limit",
          "modifier": {
            "type": "tarkovcraft_core:multiply",
            "id": "6079d919-84b8-4e8b-9639-bbfd8d313ee1",
            "value": 0.9
          }
        }
      ]
    },
    {
      // [4.5L, 5.0L]
      "volume_range": {
        "mode": "inclusive",
        "from": 4.5,
        "to": 5.0
      },
      "effects": [
        // clear movement speed reduction attribute
        {
          "type": "medsystem:remove_vanilla_attribute_modifier",
          "attribute": "minecraft:movement_speed",
          "modifier": "medsystem:blood_system"
        },
        // clear weight limit reduction attribute
        {
          "type": "medsystem:remove_attribute_modifier",
          "attribute": "tarkovcraft_core:weight_limit",
          "modifier": "6079d919-84b8-4e8b-9639-bbfd8d313ee1"
        }
      ]
    }
  ]
}
```

</details>