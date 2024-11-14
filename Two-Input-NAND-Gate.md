The Two Input NAND Gate is a block that outputs maximum-strength redstone power from its output side unless both of its input sides are receiving redstone power.

![Two Input NAND Gate](https://commoble.s3.us-east-1.amazonaws.com/images/morered/two_input_nand_gate.png)

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipe](#crafting-recipe)</li></ol></li><li>[Usage](#usage)</li><li>[Data](#data)</li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipe

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>5x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>2x [Redstone Torch](https://minecraft.gamepedia.com/Redstone_Torch)</li><li>2x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li></ul> | 1x [Two Input NAND Gate](https://github.com/Commoble/morered/wiki/Two-Input-NAND-Gate) | ![Shaped Crafting Recipe for Two Input NAND Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/two_input_nand_gate_recipe.png)
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>1x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>3x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li></ul> | 1x [Two Input NAND Gate](https://github.com/Commoble/morered/wiki/Two-Input-NAND-Gate) | ![Soldering Recipe for Two Input NAND Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/two_input_nand_gate_from_gatecrafting.png)

## Usage

The Two Input NAND Gate can be placed in 24 different orientations, on floors, walls, and ceilings.

When placing the block, the flat side will be placed against the face clicked by the player, and the output side will point to the edge of the clicked face nearest to where the player clicked. A transparent preview is rendered to assist with orienting the block; this can be disabled in the [Client Config](https://github.com/Commoble/morered/wiki/Client-Config) if this is undesired.

![A preview of an Two Input NAND Gate about to be placed against a wall with the output facing up](https://commoble.s3.us-east-1.amazonaws.com/images/morered/two_input_nand_gate_preview.png)

While either of its two input sides are not receiving redstone power, the Two Input NAND Gate emits maximum-strength redstone power from its output side. If both of its two input sides are receiving redstone power, the Two Input NAND Gate emits no power.

![Two Input NAND Gates in all four input combinations](https://commoble.s3.us-east-1.amazonaws.com/images/morered/two_input_nand_gate_combinations.png)

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| Two Input NAND Gate | `morered:two_input_nand_gate` | `block.morered.two_input_nand_gate`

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
| `input_c` | `{false, true}`
* The Input A and C properties indicate whether the block is receiving power from the input sides located 90 and 270 degrees from the output side while looking at the top of the block, respectively.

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
| 1.15.2-1.0.1.0 | Added two-input AND and NAND gates from porl! Many thanks to porl.