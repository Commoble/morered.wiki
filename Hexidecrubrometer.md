The Hexidecrubrometer is a block that displays the amount of redstone power being supplied to its backside; the power is displayed in hexidecimal format (16 possible values, using 0-9 and A through F).

![An unpowered Hexidecrubrometer, displaying 0 on its front face](https://commoble.s3.us-east-1.amazonaws.com/images/morered/hexidecrubrometer.png)

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipe](#crafting-recipe)</li></ol></li><li>[Usage](#usage)</li><li>[Data](#data)</li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipe

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>8x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>9x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>4x [Nether Quartz](https://minecraft.gamepedia.com/Nether_Quartz)</li></ul> | 1x Hexidecrubrometer | ![Hexidecrubrometer Recipe](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/hexidecrubrometer_recipe.png)

## Usage

The hexidecrubrometer displays the redstone power or comparator output of the block behind it, whichever is higher.

When the hexidecrubrometer blockitem is used to place a block into the world, the block will be placed with its display face facing toward the player.

![Hexidecrubrometers being used to measure redstone power and chest fullness](https://commoble.s3.us-east-1.amazonaws.com/images/morered/hexidecrubrometer_uses.png)

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| Hexidecrubrometer | `morered:hexidecrubrometer` | `block.morered.hexidecrubrometer`

| Block Properties | Value
| --- | -
| Map Color | Red
| Blocks Movement | Yes
| Flammable | No
| Liquid | No
| Opaque | Yes
| Replaceable | No
| Solid | Yes
| Blast Resistance | 5.0
| Hardness | 2.0
| Light Output | 0
| Tool Required | Pickaxe
| Flammable | No
| Piston Reaction | Pushable
| Render Type | Solid

| Item Properties | Value
| --- | -
| Stack Limit | 64

| Blockstate Properties | Values
| --- | -
| `power` | `[0, 15]`
| `face` | `{"floor", "wall", "ceiling"}`
| `rotation` | `{"north", "south", "west", "east"}`

| Block Tags
| ---
| None

| Item Tags
| ---
| None

## History
| Version | Changelog
| --- | -
| 1.16.3-2.0.0.0 | Added to game