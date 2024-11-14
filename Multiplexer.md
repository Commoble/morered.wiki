The Multiplexer is a block with three sides capable of receiving redstone input and one side that may emit maximum-strength redstone power; the input side opposite to the output determines which of the other two inputs the output is.

![Multiplexer](https://commoble.s3.us-east-1.amazonaws.com/images/morered/multiplexer.png)

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipe](#crafting-recipe)</li></ol></li><li>[Usage](#usage)</li><li>[Data](#data)</li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipe

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>4x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>4x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li></ul> | 1x [Multiplexer](https://github.com/Commoble/morered/wiki/Multiplexer) | ![Shaped Crafting Recipe for Multiplexers](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/multiplexer_recipe.png)
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>1x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li></ul> | 1x [Multiplexer](https://github.com/Commoble/morered/wiki/Multiplexer) | ![Soldering Recipe for Multiplexers](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/multiplexer_from_gatecrafting.png)

## Usage

The Multiplexer can be placed in 24 different orientations, on floors, walls, and ceilings.

When placing the block, the flat side will be placed against the face clicked by the player, and the output side will point to the edge of the clicked face nearest to where the player clicked. A transparent preview is rendered to assist with orienting the block; this can be disabled in the [Client Config](https://github.com/Commoble/morered/wiki/Client-Config) if this is undesired.

![A preview of an Multiplexer about to be placed against a wall with the output facing up](https://commoble.s3.us-east-1.amazonaws.com/images/morered/multiplexer_preview.png)

The multiplexer has three input sides, designated A, B, and C (the sides 90, 180, and 270 degrees from the output while facing the top of the block, respectively). While input B is off, the output side emits power while side A is powered. While input B is on, the output side emits power while side C is powered.

![Multiplexers in all eight input combinations](https://commoble.s3.us-east-1.amazonaws.com/images/morered/multiplexer_combinations.png)

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| Multiplexer | `morered:multiplexer` | `block.morered.multiplexer`

| Block Properties | Value
| --- | -
| Map Color | Stone
| Blocks Movement | Yes
| Flammable | No
| Liquid | No
| Opaque | No
| Replaceable | No
| Solid | No
| Blast Resistance | 0
| Hardness | 0
| Light Output | 0
| Tool Required | No
| Flammable | No
| Piston Reaction | Pushable
| Render Type | Cutout

| Item Properties | Value
| --- | -
| Stack Limit | 64

| Blockstate Properties | Values
| --- | -
| `facing` | `{"down", "up", "north", "south", "west", "east"}`
| `rotation` | `[0,3]`
| `input_a` | `{false, true}`
| `input_b` | `{false, true}`
| `input_c` | `{false, true}`
* The Input A, B, and C properties indicate whether the block is receiving power from the input sides located 90, 180, and 270 degrees from the output side while looking at the top of the block, respectively.

| Block Tags
| ---
| None

| Item Tags
| ---
| None

| Tint Index | Tint Value
| --- | -
| 1+ | [See Logic Plate Tintindexes](https://github.com/Commoble/morered/wiki/Tintindexes#Logic-Plates)

## History
| Version | Changelog
| --- | -
| 1.16.3-2.0.0.0 | More Red recipes now use tag ingredients instead of specific items in more places
| 1.0.0.0 | Added to game