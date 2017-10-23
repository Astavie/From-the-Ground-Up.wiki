FTGU adds CraftTweaker support for Minecraft 1.10 and 1.11. For 1.12 and onwards, you have to create custom technologies using [[JSON files|JSON]].

## Pages
### Adding
You can add pages using the `mods.ftgu.Page.addPage` command.

It has one argument:
- `String name`: The internal name of the new page.

### Removing
You can remove existing pages using the `mods.ftgu.Page.removePage` command. This will also remove all Technologies inside since version 1.1.5.

It has one argument:
- `String name`: The internal name of the page which will be removed.

## Technologies
### Adding
You can add technologies using the `mods.ftgu.Technology.addTechnology` command.

It has nine arguments:
- `String page`: The research book page displaying this technology. The page provided by FTGU is `Minecraft`.
- `String prev`: The technology that needs to be researched prior to researching this one; can be null.
- `String[] secret`: **Optional**, the other technologies which need to be researched.
- `IItemStack icon`: The displayed ItemStack in the research book.
- `boolean hide`: **Optional**, set to true to hide this technology until it is researched.
- `int x`: The x position of this technology inside the research book.
- `int y`: The y position of this technology inside the research book.
- `String name`: The internal name of this technology
- `IIngredient[] item`: The list of items which will get unlocked upon researching this technology.

### Removing
You can remove existing technologies using the `mods.ftgu.Technology.removeTechnology` command.

It has one argument:
- `String tech`: The internal name of the technology which will be removed.

### Adding Items
You can add items to existing technologies using the `mods.ftgu.Technology.addItems` command. You cannot remove items.

It has two arguments:
- `String tech`: The internal name of the technology to add more items to.
- `IIngredient[] item`: The list of items which will also get unlocked upon researching the technology.

### Clearing Items
This command was added in 1.1.5. You can clear all items of an existing technology using `mods.ftgu.Technology.clearItems`.

It has one argument:
- `String tech`: The internal name of the technology to clear all items from.

## Idea Recipes
### Adding
You can add idea recipes using the `mods.ftgu.Idea.addIdea` command.

It has two arguments:
- `String tech`: The internal name of the technology you are adding a recipe for.
- `IIngredient[] recipe`: The list of 1 to 3 items which will form the recipe.

### Removing
You can remove existing idea recipes using the `mods.ftgu.Idea.removeIdea` command.

It has one argument:
- `String tech`: The internal name of the technology of which all its idea recipes will get removed.

## Research Recipes
### Adding
You can add research recipes using the `mods.ftgu.Research.addResearch` command.

It has two arguments:
- `String tech`: The internal name of the technology you are adding a recipe for.
- `IIngredient[][] recipe`: The 3x3 table of items which will form the recipe, made the same way you would add a crafting recipe.

### Removing
You can remove existing research recipes using the `mods.ftgu.Research.removeResearch` command.

It has one argument:
- `String tech`: The internal name of the technology of which its research recipe will get removed.

## Scrambles
### Adding
You can add a scramble to an existing research recipe using the `mods.ftgu.Scramble.addScrambled` command.

It has three arguments:
- `String tech`: The internal name of the technology of which its research recipe is getting scrambled.
- `IIngredient ingredient`: The block you need to inspect in order to unscramble the research recipe.
- `int[] slots`: The list of slots affected by the scramble from 0 to 8.

### Removing
You can remove all scrambles from an existing research using the `mods.ftgu.Scramble.removeScrambled` command.

It has one argument:
- `String tech`: The internal name of the technology of which its scrambles will get removed.