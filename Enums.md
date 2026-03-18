Enums are enumeration values usually used within data files - for datapack development. Below you should find list of all enum types and values which can be used within datapacks

## LOGICAL_OPERATOR
- `not`
- `or`
- `and`

## NUMBER_RANGE_MODE
- `inclusive`
- `exclusive`
- `inclusive_exclusive`
- `exclusive_inclusive`

## LIMB_TYPE
Limb types are used within health definition files to specify how the limb behaves
- `head`
- `torso`
- `stomach`
- `arm`
- `leg`
- `animal`
- `other`

## ROTATION_MODE
Rotation modes are used to calculate hitbox orientations based on entity rotations
- `none` - no rotation applied
- `pitch_view` - takes entity head x rotation and rotates it with pivot point of hitbox center
- `yaw_view` - takes entity head y rotation
- `yaw_body` - takes entity body y rotation

## BLOOD_LOSS_STAGE
- `mild`
- `moderate`
- `severe`