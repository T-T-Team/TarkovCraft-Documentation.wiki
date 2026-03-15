# Status Effects
Status effects are essential part of the [health system](https://github.com/T-T-Team/TarkovCraft-Documentation/wiki/Health-system). Each limb can get various status effects like bleeds, fractures, you name it.
Each status effect obviously yields different effects associated to it, but some act as just indicator of some state.

Indicator status effects simply indicate some state of the entity. It can be for example [overweight status](https://github.com/T-T-Team/TarkovCraft-Documentation/wiki/Weight-system) when carrying some items.

Active status effects are actively either harming or helping you depending on the type. Lets go over the most common status effects you will most likely encounter

### Bleed
Bleeds have chance for occurring when taking any type of physical/ranged damage and are further divided into 2 types - light and heavy. Both bleed types are infinite, i.e. won't heal on their own. Light bleeds are not critical injuries and you can live with it for quite a long time, but you will be still slowly losing blood and eventually bleed out (~10-15 minutes).

Heavy bleeds on the other hand should be stopped as soon as possible as otherwise you will bleed out within 1-2 minutes.

Light bleeds can be healed either via Bandages or First Aid Kits, Heavy bleeds must be stopped via tourniquets and healing heavy bleeds then adds "Wound" effect on the limb. You risk reopening the wound and causing new bleeding by sprinting a lot.

### Fracture
Fractures have chance for occurring when taking physical/projectile damage or by falling from large distances (chance is scaled by fall distance). Fracturing your legs will impair your movement and prevent you from sprinting.
You can temporarily "ignore" fractures by taking painkillers, which will allow you to sprint and jump again, but you will be taking damage so make sure to fix the fracture as soon as possible via Splint

### Injury recovery
Occurs after performing surgery on any limb. Reduces the limb max health for several minutes and cannot be healed.