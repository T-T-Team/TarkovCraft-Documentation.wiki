Number providers are custom implementations of values - it can be constants, random numbers, numbers from config and so on. Each number provider supports simple constant definitions - you can have schema like:
```js
{
  number: registry(NumberProvider)
}
```

and if you want to define simple constant value, you can do simply:
```js
{
  number: 123.45
}
```

Some number providers also support durations:
```js
{
  number: "5h30m" // 5.5 hours, internally calculated into ticks
}
```

Default number providers:
1. `tarkovcraft_core:constant` - constant value
2. `tarkovcraft_core:ranged` - generates random value in specified range
3. `tarkovcraft_core:duration` - allows you to insert values such as `1h20m` for time based values
4. `tarkovcraft_core:config` - reads number from specific config file (needs to be config from Configuration library)

## 1. Constant
Identifier: `tarkovcraft_core:constant`

Schema
```js
{
  value: float()
}
```
Example
```json
{
  "type": "tarkovcraft_core:constant"
  "value": 5.123
}
```

## 2. Ranged
Identifier: `tarkovcraft_core:ranged`

Schema
```js
{
  min: float(),
  max: float()
}
```
Example
```json
{
  "type": "tarkovcraft_core:ranged",
  "min": 2,
  "max": 10
}
```

## 3. Duration
Identifier: `tarkovcraft_core:duration`

Schema
```js
{
  value: duration()
}
```

Example
```json
{
  "type": "tarkovcraft_core:duration"
  "value": "16h15m30s"
}
```

## 4. Config
Identifier: `tarkovcraft_core:config`

Schema
```js
{
  location: configPath(),
  default: float() // optional fallback value when value does not exist in config, defaults to 0.0
}
```

Example
```json
{
  "type": "tarkovcraft_core:config",
  "location": "medicalsystem:bloodSystem/someField",
  "default": 3
}
```