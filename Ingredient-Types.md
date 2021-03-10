More Red adds new types of Ingredient serializers for use with recipe jsons or other things that would use Ingredients.

## Tag Stack

The `morered:tag_stack` ingredient defines an Ingredient using a tag and a stack size. The format of this ingredient is as follows:

```json
{
	"type": "morered:tag_stack",
	"tag": <item-tag-identifier>,
	"count": <integer>
}
```

Where
* `"tag"` is a namespaced item tag ID, e.g. "minecraft:planks"
* `"count"` is the stack size of the Ingredient's matching itemstacks

Examples of this can be found in many of More Red's recipes, such as [and_gate_from_gatecrafting](https://github.com/Commoble/morered/blob/1.16.5/src/main/resources/data/morered/recipes/and_gate_from_gatecrafting.json).

This Ingredient is represented as a collection of itemstacks -- one for each Item belonging to the specified tag -- each with the given stack size. This Ingredient is primarily designed for [gatecrafting](https://github.com/Commoble/morered/wiki/Recipe-Types#gatecrafting) recipes used by the [Gatecrafting Plinth](https://github.com/Commoble/morered/wiki/Gatecrafting-Plinth), though the tag stack ingredient is theoretically useable by any recipe type that supports ingredients with multiple matching itemstacks with counts greater than 1.

## History

| Version | Changelog
| --- | -
| 1.16.3-2.0.0.0 | Added a new ingredient type: "morered:tag_stack"