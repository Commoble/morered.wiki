The XOR Gate is a block that outputs maximum-strength redstone power from its output side while one (but not both) of its input sides is receiving redstone power.

![XOR Gate](https://commoble.s3.us-east-1.amazonaws.com/images/morered/xor_gate.png)

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipe](#crafting-recipe)</li></ol></li><li>[Usage](#usage)</li><li>[Data](#data)</li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipe

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>5x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>3x [Redstone Torch](https://minecraft.gamepedia.com/Redstone_Torch)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li></ul> | 1x [XOR Gate](https://github.com/Commoble/morered/wiki/XOR-Gate) | ![Shaped Crafting Recipe for XOR Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/xor_gate_recipe.png)
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>1x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>4x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li></ul> | 1x [XOR Gate](https://github.com/Commoble/morered/wiki/XOR-Gate) | ![Soldering Recipe for XOR Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/xor_gate_from_gatecrafting.png)

## Usage

The XOR Gate can be placed in 24 different orientations, on floors, walls, and ceilings.

When placing the block, the flat side will be placed against the face clicked by the player, and the output side will point to the edge of the clicked face nearest to where the player clicked. A transparent preview is rendered to assist with orienting the block; this can be disabled in the [Client Config](https://github.com/Commoble/morered/wiki/Client-Config) if this is undesired.

![A preview of an XOR Gate about to be placed against a wall with the output facing up](https://commoble.s3.us-east-1.amazonaws.com/images/morered/xor_gate_preview.png)

While one (but not both) of the XOR Gate's input sides is receiving power, the XOR Gate outputs redstone power at maximum strength. While neither or both of the input sides are powered, the XOR Gate does not output power.

![XOR Gates in all four input combinations](https://commoble.s3.us-east-1.amazonaws.com/images/morered/xor_gate_combinations.png)

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| XOR Gate | `morered:xor_gate` | `block.morered.xor_gate`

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
| 1.0.0.0 | Added to game