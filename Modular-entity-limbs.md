All entity hitbox definitions are being loaded from data directory: `/data/<namespace>/tarkovcraft/health/`.

You can check already prepared hitbox definitions as example - [data directory](https://github.com/T-T-Team/TarkovCraft-HealthSystem/tree/development/src/main/resources/data/medsystem/tarkovcraft/health)

# Schema
Since full schema is complicated, it will be broken down into several smaller blocks to help you understand the schema
```js
{
  // targets specify for which entities this schema will be applied
  targets: array(entityID), // mandatory

  // limb configuration contains all custom limbs with health pools and more
  limb_configuration: LimbConfiguration, // mandatory

  // state definitions allow you to configure different hitbox positioning/scaling based on entity attributes - for example baby mobs, crouching...
  custom_state_definitions: map(stateName, EntityStateMatcher), // optional, map of named state to matcher - name can be "crouched" for example

  // configuration of all hitboxes for each state defined above and for each limb
  hitbox_configuration: HitboxContainer, // mandatory, each limb must have defined "default" hitbox transforms

  // GUI configuration for HUD and screen positioning of all limbs
  display_configuration: map(limbCode, DisplayData), // mandatory, each limb from "limb_configuration" must have defined display

  // Configuration for blood decal colors
  blood_decals: BloodDecalSettings // optional
}
```

## Limb configuration
```js
{
  // Which limb is treated as root, usually head
  root_limb: string(), // Mandatory

  // map containing all entity limbs
  // mandatory
  limbs: map(string(), object({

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
  }))
}
```