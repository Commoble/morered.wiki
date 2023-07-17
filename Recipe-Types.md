More Red adds the following recipe serializers for use in recipe jsons.

## Soldering

Soldering recipes are used by the [Soldering Table](https://github.com/Commoble/morered/wiki/Soldering-Table). Soldering recipe jsons have the following json format:

```json
{
	"type": "morered:soldering",
	"ingredients":
	[
		{ <ingredient> },
		{ <ingredient> },
		{ <ingredient...> }
	],
	"result":
	{
		"item": <namespaced-item-id>,
		"count": <integer>,
		"nbt": <nbt-object>
	}
}
```

Where:
* `"ingredients"` is a list of Ingredient objects
  * This can be a [vanilla ingredient type](https://minecraft.gamepedia.com/Recipe/Ingredient), [an ingredient type added by More Red](https://github.com/Commoble/morered/wiki/Ingredient-Types), or an ingredient type added by other mods
* `"result"` is an object specifying the crafting result of the recipe, defined by the following fields:
 * `"item"` is the namespaced ID of the crafting result item, e.g. `"minecraft:apple"`
 * `"count"` is the stack size of the crafting result itemstack; it defaults to 1 if not specified
 * `"nbt"` is an optional NBT tag to apply to the output itemstack; it is ignored if not specified

Numerous examples of soldering recipe jsons can found in More Red's data files, such as [and_gate_from_soldering](https://github.com/Commoble/morered/blob/main/src/main/resources/data/morered/recipes/and_gate_from_soldering.json).

If an ingredient in the ingredient list specifies matching stacks with stack sizes greater than 1, then that amount of that ingredient will be required to craft the result.

Soldering recipes currently only support up to at most nine ingredients per recipe.

## History

| Version | Changelog
|---|-
| 4.0.0.0 | The gatecrafting_plinth block has been renamed to soldering_table. The gatecrafting recipe type has been renamed to soldering. Gatecrafting recipe files have been renamed accordingly.
| 1.0.0.0 | Added gatecrafting recipes to game