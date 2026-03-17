Blood configuration file is used for definition of available blood types and their compatibilities. It is a single JSON file located in

`data/medsystem/tarkovcraft/blood_system/blood_configuration.json` - [example](https://github.com/T-T-Team/TarkovCraft-HealthSystem/blob/development/src/main/resources/data/medsystem/tarkovcraft/blood_system/blood_configuration.json)

# Schema
```js
{
  // contains definition of each blood type
  blood_types: map(
    string(), // id, e.g. "medsystem:ab_positive"
    BloodTypeOptions // see schema below
  ),

  // mapping of blood types compatible with the given blood type
  // you do not need to define compatibility for same type as same blood types are always compatible by default
  receiver_compatibility_map: map(
    string(), // id from table above, e.g. "medsystem:ab_positive"
    array(string()) // list of ids of compatible blood types
  )
}
```

## BloodTypeOptions
```js
{
  // blood color in RGB hex format - #RRGGBB
  color: rgbColorCode,

  // blood type name visible in GUI etc
  // see https://minecraft.wiki/w/Text_component_format for all text formatting options
  label: textComponent
}
```

## Example - common blood types
<details>
<summary>Click here to see example file</summary>

```json5
{
  // collection of all available blood types
  "blood_types": {
    "medsystem:unknown": {
      "color": "#B20000",
      "label": {
        "translate": "blood_type.medsystem.unknown"
      }
    },
    "medsystem:o_positive": {
      "color": "#B20000",
      "label": {
        "translate": "blood_type.medsystem.o_positive"
      }
    },
    "medsystem:o_negative": {
      "color": "#B20000",
      "label": {
        "translate": "blood_type.medsystem.o_negative"
      }
    },
    "medsystem:a_positive": {
      "color": "#B20000",
      "label": {
        "translate": "blood_type.medsystem.a_positive"
      }
    },
    "medsystem:a_negative": {
      "color": "#B20000",
      "label": {
        "translate": "blood_type.medsystem.a_negative"
      }
    },
    "medsystem:b_positive": {
      "color": "#B20000",
      "label": {
        "translate": "blood_type.medsystem.b_positive"
      }
    },
    "medsystem:b_negative": {
      "color": "#B20000",
      "label": {
        "translate": "blood_type.medsystem.b_negative"
      }
    },
    "medsystem:ab_positive": {
      "color": "#B20000",
      "label": {
        "translate": "blood_type.medsystem.ab_positive"
      }
    },
    "medsystem:ab_negative": {
      "color": "#B20000",
      "label": {
        "translate": "blood_type.medsystem.ab_negative"
      }
    }
  },
  "receiver_compatibility_map": {
    "medsystem:o_positive": [
      "medsystem:o_negative"
    ],
    "medsystem:a_positive": [
      "medsystem:o_positive",
      "medsystem:o_negative",
      "medsystem:a_negative"
    ],
    "medsystem:a_negative": [
      "medsystem:o_negative"
    ],
    "medsystem:b_positive": [
      "medsystem:b_negative",
      "medsystem:o_positive",
      "medsystem:o_negative"
    ],
    "medsystem:b_negative": [
      "medsystem:o_negative"
    ],
    "medsystem:ab_positive": [
      "medsystem:o_positive",
      "medsystem:o_negative",
      "medsystem:a_positive",
      "medsystem:a_negative",
      "medsystem:b_positive",
      "medsystem:b_negative",
      "medsystem:ab_negative"
    ],
    "medsystem:ab_negative": [
      "medsystem:o_negative",
      "medsystem:a_negative",
      "medsystem:b_negative"
    ]
  }
}
```

</details>