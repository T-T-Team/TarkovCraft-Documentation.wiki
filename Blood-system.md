# Blood system
Blood system is responsible for managing entity blood pool and unconscious/downed state. Currently implemented only for players, but can be extended to other entities via datapacks.

## Blood
As mentioned, entities have their own blood pools within blood system. This means when bleeding, blood is slowly taken out from the pool which then yields various debuffs such as slower movement up to falling unconscious and dying.

For example, players have 5L of blood max. Losing 1L of blood won't have any major effects on you except losing bit of movement speed and weight limit, but losing more will scale these effects. Losing ~2L of blood will cause you to randomly lose consciousness, most of your vision and you will be constantly in pain. Lose a bit more and you'll fall into permanent unconscious state from which you won't easily wake up. You will either need to wait for a long period time before bit of blood is regenerated again (unless bleeding) or your friends will have to perform blood transfusion on you.

We suggest to prepare at least one blood bag with your compatible blood type to use in emergency situations. To extract blood into blood bag, left click with the blood bag until you get into `Extraction` mode and then hold right mouse button. Transfusion can be performed similarly by selection `Transfusion` mode and holding right mouse button. And lastly, you can use `Drain` mode to discard unwanted blood from the blood bag.

You can check entity blood level via `/tarkovcraft blood @s` command and set custom blood volume via `/tarkovcraft blood @s 3.5`, but without commands the current blood level is not visualized anywhere (but can be estimated when having the blood loss [status effect](https://github.com/T-T-Team/TarkovCraft-Documentation/wiki/Status-effects) after losing some amount of blood)

### Blood types
Along with blood pool, each entity gets assigned random blood type (by default only AB+ is enabled to not overcomplicate the gameplay, but this can be adjusted via datapacks). You can check your blood type via [Health tab](https://github.com/T-T-Team/TarkovCraft-Documentation/wiki/Health-system) where it will be displayed in bottom left corner above your health.

Receiving incompatible blood type will eventually lead to death, so be extra careful when performing transfusions.