Colored Network Cable blocks can transmit redstone power along floors, walls, and ceilings, and around corners. They can connect to [Red Alloy Wires](https://github.com/Commoble/morered/wiki/Red-Alloy-Wire) and [Bundled Network Cables](https://github.com/Commoble/morered/wiki/Bundled-Network_Cables), but not to Colored Network Cables of different colors.

![Colored Network Cables](https://commoble.s3.us-east-1.amazonaws.com/images/morered/colored_network_cables.png)

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipes](#crafting-recipes)</li></ol></li><li>[Usage](#usage)<ol><li>[Crafting Ingredient](#crafting-ingredient)<ol><li>[Bundled Network Cable](#bundled-network-cable)</li></ol></li></ol></li><li>[Data](#data)<ol><li>[Block Entity Data](#block-entity-data)</li></ol></li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipes

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>8x [Red Alloy Wire](https://github.com/Commoble/morered/wiki/Red-Alloy-Wire)</li><li>1x [Wool](https://minecraft.gamepedia.com/Wool)</li></ul> | 8x [Colored Network Cable](https://github.com/Commoble/morered/wiki/Colored-Network-Cables) | ![Colored Network Cable Recipe](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/colored_network_cable_recipe.gif)

## Usage

Colored Network Cables can be attached to solid faces of blocks; attaching a wire to a face consumes a wire item, and breaking that wire or the block that the wire is attached to causes a wire item to be dropped.

Colored Network Cables transmit redstone power between each other and adjacent blocks that they are connected to; each face-attached wire stores power separately, and emits power at a level of one less than the highest source of power that face is receiving. Colored Network Cables do not emit or receive strong power conducted indirectly through solid blocks.

Colored Network Cables use power values in a range of [0,31], effectively letting them transmit power across almost twice as many connections as redstone dust; standard redstone power is converted to expanded-range power and back by doubling or halving where appropriate. [Bundled Cable Posts](https://github.com/Commoble/morered/wiki/Bundled-Cable-Posts) connected by [Bundled Cable Spools](https://github.com/Commoble/morered/wiki/Wire-Spools) are recommended for long-distance signal transmission.

### Crafting Ingredient

#### Bundled Network Cable
| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>3x [Network Cable (any color)](https://github.com/Commoble/morered/wiki/Colored-Network-Cables)</li></ul> | 3x [Bundled Network Cable](https://github.com/Commoble/morered/wiki/Bundled-Network-Cables) | ![Bundled Network Cable Recipe](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/bundled_network_cable_recipe.png)

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| White Network Cable | `morered:white_network_cable` | `block.morered.white_network_cable`
| Orange Network Cable | `morered:orange_network_cable` | `block.morered.orange_network_cable`
| Magenta Network Cable | `morered:magenta_network_cable` | `block.morered.magenta_network_cable`
| Light Blue Network Cable | `morered:light_blue_network_cable` | `block.morered.light_blue_network_cable`
| Yellow Network Cable | `morered:yellow_network_cable` | `block.morered.yellow_network_cable`
| Lime Network Cable | `morered:lime_network_cable` | `block.morered.lime_network_cable`
| Pink Network Cable | `morered:pink_network_cable` | `block.morered.pink_network_cable`
| Gray Network Cable | `morered:gray_network_cable` | `block.morered.gray_network_cable`
| Light Gray Network Cable | `morered:light_gray_network_cable` | `block.morered.light_gray_network_cable`
| Cyan Network Cable | `morered:cyan_network_cable` | `block.morered.cyan_network_cable`
| Purple Network Cable | `morered:purple_network_cable` | `block.morered.purple_network_cable`
| Blue Network Cable | `morered:blue_network_cable` | `block.morered.blue_network_cable`
| Brown Network Cable | `morered:brown_network_cable` | `block.morered.brown_network_cable`
| Green Network Cable | `morered:green_network_cable` | `block.morered.green_network_cable`
| Red Network Cable | `morered:red_network_cable` | `block.morered.red_network_cable`
| Black Network Cable | `morered:black_network_cable` | `block.morered.black_network_cable`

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
| <ul><li>`morered:colored_network_cables`</li><li>`morered:network_cables`</li></ul>

### Block Entity Data
```
<root>
{
	"power": [array of 6 power values]
}
```

| Data Field | Format | Description
| --- | - | -
| `"power"` | Byte Array (6 values) | Array of the power value stored in each face (in DUNSWE order); each value has valid range [0,31]

## History
| Version | Changelog
| --- | -
| 1.16.5-2.1.0.0 | Added to game