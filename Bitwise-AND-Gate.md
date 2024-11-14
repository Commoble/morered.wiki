The Bitwise AND Gate is a two-input, single-output bitwise logic block, applying the AND operator to individual channels of bundled cable signals.

![Bitwise AND Gate](https://commoble.s3.us-east-1.amazonaws.com/images/morered/bitwise_and_gate.png)

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipe](#crafting-recipe)</li></ol></li><li>[Usage](#usage)</li><li>[Data](#data)<ol><li>[Block Entity Data](#block-entity-data)</li></ol></li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipe

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>2x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Nether Quartz](https://minecraft.gamepedia.com/Nether_Quartz)</li></ul> | 1x [Bitwise AND Gate](https://github.com/Commoble/morered/wiki/Bitwise-AND-Gate) | ![Soldering Recipe for Bitwise AND Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bitwise_and_gate_from_gatecrafting.png)

## Usage

The Bitwise AND Gate can be placed in 24 different orientations, on floors, walls, and ceilings.

When placing the block, the flat side will be placed against the face clicked by the player, and the output side will point to the edge of the clicked face nearest to where the player clicked. A transparent preview is rendered to assist with orienting the block; this can be disabled in the [Client Config](https://github.com/Commoble/morered/wiki/Client-Config) if this is undesired.

Bitwise logic plates can connect to [Bundled Network Cables](https://github.com/Commoble/morered/wiki/Bundled-Network-Cable), [Colored Network Cables](https://github.com/Commoble/morered/wiki/Colored-Network-Cables), or similar blocks. For each color channel, if the Bitwise AND gate is receiving power from both inputs on that channel, the output side will output a full-strength signal on that channel.

![Bitwise AND Gate with input combinations](https://commoble.s3.us-east-1.amazonaws.com/images/morered/bitwise_and_gate_combinations.png)

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| Bitwise AND Gate | `morered:bitwise_and_gate` | `block.morered.bitwise_and_gate`

| Block Properties | Value
| --- | -
| Map Color | Quartz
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

| Block Tags
| ---
| None

| Item Tags
| ---
| None

### Block Entity Data
```
<root>
{
	"power": [array of 16 power values]
}
```

| Data Field | Format | Description
| --- | - | -
| `"power"` | Byte Array (16 values) | Array of the power value stored on each channel ([in wool color order](https://minecraft.gamepedia.com/Wool#ID)); each value has valid range [0,31].

## History
| Version | Changelog
| --- | -
| 2.1.1.0 | Added to game