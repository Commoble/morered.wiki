Bundled Cable Posts and Bundled Cable Relay Plates are blocks that can be connected to each other via a [Bundled Cable Spool](https://github.com/Commoble/morered/wiki/Wire-Spools) to transmit redstone power on multiple channels across long distances.

| ![Bundled Cable Posts](https://commoble.s3.us-east-1.amazonaws.com/images/morered/blockless_bundled_cables.png)
| ---
| _Bundled Cable Posts being used with [Red Alloy Wires](https://github.com/Commoble/morered/wiki/Red-Alloy-Wire), [Colored Network Cables](https://github.com/Commoble/morered/wiki/Colored-Network-Cables), and [Bundled Cables](https://github.com/Commoble/morered/wiki/Bundled-Cable) to transmit power_

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipe](#crafting-recipe)<ol><li>[Bundled Cable Post Post](#bundled-cable-post)</li><li>[Bundled Cable Relay Plate](#bundled-cable-relay-plate)</li></ol></li></ol></li></li><li>[Usage](#usage)</li><li>[Data](#data)<ol><li>[Block Entity Data](#block-entity-data)</li></ol></li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipe

#### Bundled Cable Post

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shapeless Crafting | <ul><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>1x [Bundled Cable](https://github.com/Commoble/morered/wiki/Bundled-Cable)</li></ul> | 1x [Bundled Cable Post](https://github.com/Commoble/morered/wiki/Bundled-Cable-Posts) | ![Shapeless Crafting Recipe for Bundled Cable Posts](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bundled_cable_post_recipe.png)
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>1x [Bundled Cable](https://github.com/Commoble/morered/wiki/Bundled-Cable)</li></ul> | 1x [Bundled Cable Post](https://github.com/Commoble/morered/wiki/Bundled-Cable-Posts) | ![Soldering Recipe for Bundled Cable Posts](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bundled_cable_post_from_gatecrafting.png)

#### Bundled Cable Relay Plate

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>3x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>3x [Bundled Network Cable](https://github.com/Commoble/morered/wiki/Bundled-Network-Cable)</li><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li></ul> | 1x [Bundled Cable Relay Plate](https://github.com/Commoble/morered/wiki/Bundled-Cable-Posts) | ![Shaped Crafting Recipe for Bundled Cable Relay Plates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bundled_cable_relay_plate_recipe.png)
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>2x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>1x [Bundled Network Cable](https://github.com/Commoble/morered/wiki/Bundled-Network-Cable)</li></ul> | 1x [Bundled Cable Relay Plate](https://github.com/Commoble/morered/wiki/Bundled-Cable-Posts) | ![Soldering Recipe for Bundled Cable Relay Plates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bundled_cable_relay_plate_from_gatecrafting.png)

## Usage

Bundled Cable Posts can be placed in 6 different orientations, on walls, floors, and ceilings. When placing the block, the flat side will be placed against the face clicked by the player.

Bundled Cable Posts and Bundled Cable Relay Plates receive 16-channel power and emit 16-channel power to the posts they are connected to. Bundled Cable Relay Plates additionally connect to [Colored Network Cables](https://github.com/Commoble/morered/wiki/Colored-Network-Cables) and [Bundled Network Cables](https://github.com/Commoble/morered/wiki/Bundled-Network-Cables) adjacent to the skinny sides of their plate.

Like network cables, bundled cable posts emit channeled power on each of 16 channels equal to one less than the highest power they are receiving on each channel. Also like network cables, they store power in a [0-31] range of values, allowing them to transmit power through almost twice as almost many connections as normal redstone would.

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| Bundled Cable Post | `morered:bundled_cable_post` | `block.morered.bundled_cable_post`
| Bundled Cable Relay Plate | `morered:bundled_cable_relay_plate` | `block.morered.bundled_cable_relay_plate`

| Block Properties | Value
| --- | -
| Map Color | Blue
| Blocks Movement | Yes
| Flammable | No
| Liquid | No
| Opaque | No
| Replaceable | No
| Solid | No
| Blast Resistance | 5.0
| Hardness | 2.0
| Light Output | 0
| Tool Required | Pickaxe
| Flammable | No
| Piston Reaction | Pushable
| Render Type | Solid (Bundled Cable Posts) / Cutout (Bundled Cable Relay Plates)

| Item Properties | Value
| --- | -
| Stack Limit | 64

| Blockstate Properties | Values
| --- | -
| `facing` | `{"down", "up", "north", "south", "west", "east"}`

| Block Tags
| ---
| `morered:bundled_cable_post`

| Item Tags
| ---
| None

### Block Entity Data
```
<root>
{
	"connections": [{position}, {position}, {position} . . .]
	"power": [array of 16 power values]
}
```

| Data Field | Format | Description
| --- | - | -
| `"connections"` | <ul><li>List of Block Position Compounds </li><li>e.g. `[{X: 20, Y: 57, Z: -62}, {X: 20, Y: 57, Z: -59}]`</ul> | The block positions of the other posts this post is connected to
| `"power"` | Byte Array (16 values) | Array of the power value stored on each channel ([in wool color order](https://minecraft.gamepedia.com/Wool#ID)); each value has valid range [0,31].

## History
| Version | Changelog
| --- | -
| 1.16.5-2.1.0.0 | Added to game