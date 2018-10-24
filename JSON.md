FTGU allows you to create custom technologies using [JSON files](http://json.org/). These files are also what vanilla Minecraft uses for custom [advancements](https://minecraft.gamepedia.com/Advancements) and [loot tables](https://minecraft.gamepedia.com/Loot_table). Technology files are similar to advancement files and use some of the same mechanics.

### Folder Structure
FTGU follows a strict folder structure, consisting of `domain`, `tree`, `name`. These come together to form the internal id of the technology: `domain:tree/name`. Technologies can be placed in three locations: inside the config folder, inside the world save folder, and inside a mod .jar file.

Inside the config folder it is structured like so:
 - config
   - ftgumod
     - technologies
       - `domain`
         - [_constants.json](Constants)
         - `tree`
           - `name`.json
           - `name`.json
         - `tree`
           - `name`.json
           - `name`.json

Inside a world save folder it is structured similarly:
 - *world save folder*
   - data
     - technologies
       - `domain`
         - [_constants.json](Constants)
         - `tree`
           - `name`.json
           - `name`.json
         - `tree`
           - `name`.json
           - `name`.json

When adding technologies inside of a mod, the mod id will be used as the domain of the technology. The folder structure is also slightly different:
 - resources
   - assets
     - `modid`
       - technologies
         - [_constants.json](Constants)
         - `tree`
           - `name`.json
           - `name`.json
         - `tree`
           - `name`.json
           - `name`.json

Domain, tree, and technology names can be shared, but the final id of a technology has to be unique.

### Root Technologies
Some technologies are the beginning of a new technology tree. These technologies are called **roots**. A technology is a root, if either:
 - It has no parent
 - Its parent is inside a different tree folder

---
##### Continue: [[Technologies]]
