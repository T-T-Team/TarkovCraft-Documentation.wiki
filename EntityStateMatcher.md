# Entity State Matcher
Entity state matchers are used to resolve current entity state e.g. crouching, swimming, unconscious, baby mobs, you name it. This is then further utilized for hitbox position calculations.

There are several entity state matches provided out of the box:
1. `medsystem:pose` - used to detect vanilla entity poses such as crouching, swimming, ...
2. `medsystem:unconscious` - checks if entity is in laying unconscious pose
3. `medsystem:sitting_passenger` - check if entity is passenger of any vehicle and is sitting
4. `medsystem:is_baby` - checks if entity is in their baby state
5. `medsystem:logical` - allows you to combine multiple matchers and compare them via logical ops

## 1. Pose
Identifier: `medsystem:pose`
Schema
```js
{
  // list of poses to match
  "targets": array(enum("POSE"))
}
```

Example
```json
{
  "type": "medsystem:pose",
  "targets": [
    "CROUCHING"
  ]
}
```

## 2. Unconscious
Identifier: `medsystem:unconscious`

Schema:
```js
// there are no custom attributes
{}
```

Example usage:
```json
{
  "type": "medsystem:unconscious"
}
```

## 3. Sitting passenger
Identifier: `medsystem:sitting_passenger`

Schema:
```js
// there are no custom attributes
{}
```

Example usage:
```json
{
  "type": "medsystem:sitting_passenger"
}
```

## 4. Is baby
Identifier: `medsystem:is_baby`

Schema:
```js
// there are no custom attributes
{}
```

Example usage:
```json
{
  "type": "medsystem:is_baby"
}
```

## 5. Logical
Identifier: `medsystem:logical`

Schema:
```js
{
  // which logical operator should be applied for the nested matchers
  "operator": enum("LOGICAL_OPERATOR"), // mandatory
  
  // list of nested matchers. For NOT operator exactly 1 value must be defined, for the others at least 2 entries should be present!
  "values": array(EntityStateMatcher) // mandatory
}
```

Example usage (checks when entity IS NOT unconscious):
```json
{
  "type": "medsystem:logical",
  "operator": "not",
  "values": [
    {
      "type": "medsystem:unconscious"
    }
  ]
}
```