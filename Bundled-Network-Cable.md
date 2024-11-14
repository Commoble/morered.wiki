Bundled Network Cable blocks can transmit redstone power from [Colored Network Cables](https://github.com/Commoble/morered/wiki/Colored-Network-Cables) on sixteen channels along floors, walls, and ceilings, and around corners. They can connect to [Colored Network Cables](https://github.com/Commoble/morered/wiki/Red-Alloy-Wires) and [Bundled Network Cables](https://github.com/Commoble/morered/wiki/Bundled-Network_Cables), but not to Colored Network Cables of different colors.

![Bundled Network Cables](https://commoble.s3.us-east-1.amazonaws.com/images/morered/bundled_cables.png)

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipes](#crafting-recipes)</li></ol></li><li>[Usage](#usage)<ol><li>[Crafting Ingredient](#crafting-ingredient)<ol><li>[Bitwise AND Gate](#bitwise-and-gate)</li><li>[Bitwise Diode](#bitwise-diode)</li><li>[Bitwise NOT Gate](#bitwise-not-gate)</li><li>[Bitwise OR Gate](#bitwise-or-gate)</li><li>[Bitwise XNOR Gate](#bitwise-xnor-gate)</li><li>[Bitwise XOR Gate](#bitwise-xor-gate)</li><li>[Bundled Cable Spool](#bundled-cable-spool)</li><li>[Bundled Cable Post Post](#bundled-cable-post)</li><li>[Bundled Cable Relay Plate](#bundled-cable-relay-plate)</li></ol></li></ol></li></ol></li><li>[Data](#data)<ol><li>[Block Entity Data](#block-entity-data)</li></ol></li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipes

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>3x [Network Cable (any color)](https://github.com/Commoble/morered/wiki/Colored-Network-Cables)</li></ul> | 3x [Bundled Network Cable](https://github.com/Commoble/morered/wiki/Bundled-Network-Cables) | ![Bundled Network Cable Recipe](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bundled_network_cable_recipe.png)

## Usage

Bundled Network Cables can be attached to solid faces of blocks; attaching a wire to a face consumes a wire item, and breaking that wire or the block that the wire is attached to causes a wire item to be dropped.

Bundled Network Cables transmit sixteen-channel power between themselves and other adjacent blocks capable of transmitting sixteen-channel power (mostly [Colored Network Cables](https://github.com/Commoble/morered/wiki/Colored-Network-Cables) and [Bundled Cable Relay Plates](https://github.com/Commoble/morered/wiki/Bundled-Cable-Posts). Power from multiple colors of cable will be kept separate while being conducted through the bundled cable.

Bundled Network Cables use power values in a range of [0,31], effectively letting them transmit power across almost twice as many connections as redstone dust; standard redstone power is converted to expanded-range power and back by doubling or halving where appropriate. [Bundled Cable Posts](https://github.com/Commoble/morered/wiki/Bundled-Cable-Posts) connected by [Bundled Cable Spools](https://github.com/Commoble/morered/wiki/Wire-Spools) are recommended for long-distance signal transmission.

### Crafting Ingredient

#### Bitwise AND Gate
| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>2x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Nether Quartz](https://minecraft.gamepedia.com/Nether_Quartz)</li></ul> | 1x [Bitwise AND Gate](https://github.com/Commoble/morered/wiki/Bitwise-AND-Gate) | ![Soldering Recipe for Bitwise AND Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bitwise_and_gate_from_gatecrafting.png)

#### Bitwise Diode
| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>2x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Nether Quartz](https://minecraft.gamepedia.com/Nether_Quartz)</li></ul> | 1x [Bitwise Diode](https://github.com/Commoble/morered/wiki/Bitwise-Diode) | ![Soldering Recipe for Bitwise Diodes](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bitwise_diode_from_gatecrafting.png)

#### Bitwise NOT Gate
| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>2x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Nether Quartz](https://minecraft.gamepedia.com/Nether_Quartz)</li></ul> | 1x [Bitwise NOT Gate](https://github.com/Commoble/morered/wiki/Bitwise-NOT-Gate) | ![Soldering Recipe for Bitwise NOT Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bitwise_not_gate_from_gatecrafting.png)

#### Bitwise OR Gate
| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>2x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Nether Quartz](https://minecraft.gamepedia.com/Nether_Quartz)</li></ul> | 1x [Bitwise OR Gate](https://github.com/Commoble/morered/wiki/Bitwise-OR-Gate) | ![Soldering Recipe for Bitwise OR Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bitwise_or_gate_from_gatecrafting.png)

#### Bitwise XNOR Gate
| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>2x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Nether Quartz](https://minecraft.gamepedia.com/Nether_Quartz)</li></ul> | 1x [Bitwise XNOR Gate](https://github.com/Commoble/morered/wiki/Bitwise-XNOR-Gate) | ![Soldering Recipe for Bitwise XNOR Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bitwise_xnor_gate_from_gatecrafting.png)

#### Bitwise XOR Gate
| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>2x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Nether Quartz](https://minecraft.gamepedia.com/Nether_Quartz)</li></ul> | 1x [Bitwise XOR Gate](https://github.com/Commoble/morered/wiki/Bitwise-XOR-Gate) | ![Soldering Recipe for Bitwise XOR Gates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bitwise_xor_gate_from_gatecrafting.png)

#### Bundled Cable Spool

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>4x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>3x [Bundled Network Cable](https://github.com/Commoble/morered/wiki/Bundled-Network-Cable)</li><li>4x [Stick](https://minecraft.gamepedia.com/Stick)</li></ul> | 1x Bundled Cable Spool | ![Bundled Cable Spool Recipe](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bundled_cable_spool_recipe.png)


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

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| Bundled Network Cable | `morered:bundled_network_cable` | `block.morered.bundled_network_cable`

| Block Properties | Value
| --- | -
| Blocks Movement | No
| Flammable | No
| Liquid | No
| Opaque | No
| Replaceable | No
| Solid | No
| Blast Resistance |0
| Hardness | 0
| Light Output | 0
| Tool Required | No
| Flammable | No
| Piston Reaction | Break
| Render Type | Solid

| Item Properties | Value
| --- | -
| Stack Limit | 64

| Blockstate Properties | Values
| --- | -
| `down` | {`false`, `true`}
| `up` | {`false`, `true`}
| `north` | {`false`, `true`}
| `south` | {`false`, `true`}
| `west` | {`false`, `true`}
| `east` | {`false`, `true`}
<ul><li>The six direction values indicate which interior faces have wires attached.</li></ul>

| Block Tags
| ---
| None

| Item Tags
| ---
| <ul><li>`morered:bundled_network_cables`</li><li>`morered:network_cables`</li></ul>

### Block Entity Data
```
<root>
{
	"power":
	{
		"down":
		{
			"channel_flags": short,
			"power_bytes": [bytes]
		}
		"up":
		{
			"channel_flags": short,
			"power_bytes": [bytes]
		}
		"north":
		{
			"channel_flags": short,
			"power_bytes": [bytes]
		}
		"south":
		{
			"channel_flags": short,
			"power_bytes": [bytes]
		}
		"west":
		{
			"channel_flags": short,
			"power_bytes": [bytes]
		}
		"east":
		{
			"channel_flags": short,
			"power_bytes": [bytes]
		}
	}
}
```

| Data Field | Format | Description
| --- | - | -
| `"power"` | Compound | Holds the six direction fields containing the power channels for each face
| <ul><li>`"down"`</li><li>`"up"`</li><li>`"north"`</li><li>`"south"`</li><li>`"west"`</li><li>`"east"`</li></ul> | Compound | Holds the power value for a specific face
| `"channel_flags"` | Short | A 16-bit number whose bits represent which channels are being used for the given side, in [wool color order](https://minecraft.gamepedia.com/Wool#ID) (with the LSB representing "white" and the MSB representing "black")
| `"power_bytes"` | Byte Array | An array of 0 to 16 bytes representing the power value of the channels present (with index 0 being the least-significant "1" bit's color in `channel_flags`, index 1 being the second-least 1, index 2 being the third, etc)

## History
| Version | Changelog
| --- | -
| 1.16.5-2.1.1.0 | Fixed a bug where bundled cable blockentities would be loaded in an incorrect power state
| 1.16.5-2.1.0.0 | Added to game