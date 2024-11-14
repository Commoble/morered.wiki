Red Alloy Wire blocks can transmit redstone power along floors, walls, and ceilings, and around corners.

![Red Alloy Wire](https://commoble.s3.us-east-1.amazonaws.com/images/morered/red_alloy_wire.png)

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipes](#crafting-recipes)</li></ol></li><li>[Usage](#usage)<ol><li>[Crafting Ingredient](#crafting-ingredient)<ol><li>[Colored Network Cable](#colored-network-cable)</li><li>[Redwire Spool](#redwire-spool)</li></ol></li></ol></li><li>[Data](#data)<ol><li>[Block Entity Data](#block-entity-data)</li></ol></li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipes

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>3x [Red Alloy Ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)</li></ul> | 12x Red Alloy Wire | ![Red Alloy Wire Crafting Recipe](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/red_alloy_wire_recipe.png)

## Usage

Red Alloy Wires can be attached to solid faces of blocks; attaching a wire to a face consumes a wire item, and breaking that wire or the block that the wire is attached to causes a wire item to be dropped.

Red Alloy Wires transmit redstone power between each other and adjacent blocks; each face-attached wire stores power separately, and emits power at a level of one less than the highest source of power that face is receiving.

Red Alloy Wires use power values in a range of [0,31], effectively letting them transmit power across almost twice as many connections as redstone dust; standard redstone power is converted to expanded-range power and back by doubling or halving where appropriate. [Redwire Posts](https://github.com/Commoble/morered/wiki/Redwire-Posts) connected by [Redwire Spools](https://github.com/Commoble/morered/wiki/Wire-Spools) are recommended for long-distance signal transmission.

### Crafting Ingredient

#### Colored Network Cable
| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>8x [Red Alloy Wire](https://github.com/Commoble/morered/wiki/Red-Alloy-Wire)</li><li>1x [Wool](https://minecraft.gamepedia.com/Wool)</li></ul> | 8x [Colored Network Cable](https://github.com/Commoble/morered/wiki/Colored-Network-Cables) | ![Colored Network Cable Recipe](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/colored_network_cable_recipe.gif)

#### Redwire Spool
| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>4x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>3x [Red Alloy Wire](https://github.com/Commoble/morered/wiki/Red-Alloy-Wire)</li><li>4x [Stick](https://minecraft.gamepedia.com/Stick)</li></ul> | 1x Redwire Spool | ![Redwire Spool Recipe](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/redwire_spool_recipe.png)

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| Red Alloy Wire | `morered:red_alloy_wire` | `block.morered.red_alloy_wire`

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
| <ul><li>`morered:red_alloy_wires`</li></ul>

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