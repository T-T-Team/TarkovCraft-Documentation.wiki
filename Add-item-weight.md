### Prerequisities/Dependencies
| Mod               | Download                                                              | Note                                |
|-------------------|-----------------------------------------------------------------------|-------------------------------------|
| TarkovCraft: Core | [link](https://www.curseforge.com/minecraft/mc-mods/tarkovcraft-core) | For weight subsystem                |
| KubeJS            | [link](https://www.curseforge.com/minecraft/mc-mods/kubejs)           | For modification of item components |

# KubeJS setup
First install [KubeJS mod](https://www.curseforge.com/minecraft/mc-mods/kubejs) and launch Minecraft - this is needed so that KubeJS directories are generated in your game directory.

After closing the game and checking the game directory, you should see kubejs directory between common directories like config, mods, etc. Full folder structure is described on [KubeJS wiki](https://kubejs.com/wiki/folder-structure).

We only need the `kubejs/startup_scripts` directory as item modification happens on game startup. After initial generation there should be only file called `main.js` within the directory - open it with any text editor, I prefer Visual Studio Code.

# Modifying weight
So we got KubeJS installed and prepared for modification, now we need to tell it which item we want to modify. For demonstration purposes we will modify weight for Apple item.

I have prepared simple script which sets apple weight to 650g - you can take the entire content and paste it into the `main.js` file and it should work without any additional modifications. Obviously this is only an example and you can add as many custom items as you want :)
```js
// Log message into logs/kubejs/startup.log for debugging purposes
console.log("Loading weight modification startup scripts");

// imports - we need to import Integer as all weight components use int values
const Integer = Java.loadClass("java.lang.Integer");

// constants - just so we do not have to repeat the ID over and over again
const WEIGHT = "tarkovcraft_core:weight";

// Item modification
ItemEvents.modification(event => {
    // you need to give full item ID into the function along with the value - values are in grams, so 1000g = 1kg
    event.modify("minecraft:apple", item => item.set(WEIGHT, Integer.valueOf(650)));
    // you can modify blocks the same way as items - we use 2kg for single stone item - but beware as item weights
    // are multiplied by stack size - 64x stone in inventory will mean 128kg of total weight
    event.modify("minecraft:stone", item => item.set(WEIGHT, Integer.valueOf(2000)));
});
```

And thats it - now you can restart your game and when hovering over the items in inventory you should now see the item weight