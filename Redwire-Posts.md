Redwire Posts, Redwire Post Plates, and Redwire Post Relay Plates are blocks that can be connected to each other via a [Redwire Spool](https://github.com/Commoble/morered/wiki/Wire-Spools) to transmit redstone power to each other across long distances.

| ![Redwire Posts](https://commoble.s3.us-east-1.amazonaws.com/images/morered/redwire_posts_lit_unlit.png)
| ---
| _Lit and unlit Redwire Posts, Redwire Post Plates, and Redwire Post Relay Plates, respectively_

| Contents
| ---
| <ol><li>[Obtaining](#obtaining)<ol><li>[Crafting Recipe](#crafting-recipe)<ol><li>[Redwire Post](#redwire-post)</li><li>[Redwire Post Plate](#redwire-post-plate)</li><li>[Redwire Post Relay Plate](#redwire-post-relay-plate)</li></ol></li></ol></li></li><li>[Usage](#usage)</li><li>[Data](#data)<ol><li>[Block Entity Data](#block-entity-data)</li></ol></li><li>[History](#history)</li></ol>

## Obtaining

### Crafting Recipe

#### Redwire Post

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>1x [Red Alloy Ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)</li></ul> | 1x [Redwire Post](https://github.com/Commoble/morered/wiki/Redwire-Post) | ![Shaped Crafting Recipe for Redwire Posts](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/redwire_post_recipe.png)
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>1x [Red Alloy Ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)</li></ul> | 1x [Redwire Post](https://github.com/Commoble/morered/wiki/Redwire-Post) | ![Soldering Recipe for Redwire Posts](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/redwire_post_from_gatecrafting.png)

#### Redwire Post Plate

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>3x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>1x [Red Alloy Ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)</li></ul> | 1x [Redwire Post Plate](https://github.com/Commoble/morered/wiki/Redwire-Post-Plate) | ![Shaped Crafting Recipe for Redwire Post Plates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/redwire_post_plate_recipe.png)
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>1x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>1x [Red Alloy Ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)</li></ul> | 1x [Redwire Post Plate](https://github.com/Commoble/morered/wiki/Redwire-Post-Plate) | ![Soldering Recipe for Redwire Post Plates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/redwire_post_plate_from_gatecrafting.png)

#### Redwire Post Relay Plate

| Recipe Type | Ingredients | Output | Example
| --- | - | - | -
| Shaped Crafting | <ul><li>3x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>2x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>1x [Red Alloy Ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)</li></ul> | 1x [Redwire Post Relay Plate](https://github.com/Commoble/morered/wiki/Redwire-Post-Relay-Plate) | ![Shaped Crafting Recipe for Redwire Post Relay Plates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/redwire_post_relay_plate_recipe.png)
| [Soldering](https://github.com/Commoble/morered/wiki/Soldering-Table) | <ul><li>1x [Stone Plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li><li>1x [Iron Ingot](https://minecraft.gamepedia.com/Iron_Ingot)</li><li>1x [Red Alloy Ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)</li><li>1x [Redstone Dust](https://minecraft.gamepedia.com/Redstone_Dust)</li></ul> | 1x [Redwire Post Relay Plate](https://github.com/Commoble/morered/wiki/Redwire-Post-Relay-Plate) | ![Soldering Recipe for Redwire Post Relay Plates](https://commoble.s3.us-east-1.amazonaws.com/images/morered/recipes/redwire_post_relay_plate_from_gatecrafting.png)

## Usage

Redwire Posts can be placed in 6 different orientations, on walls, floors, and ceilings. When placing the block, the flat side will be placed against the face clicked by the player.

Redwire Posts emit power to and receive power from other posts they are connected to, in addition to any neighboring blocks they are allowed to connect to:

| Block | Connectable Neighbors
| --- | -
| Redwire Post | The neighbor the flat side of the post is attached to
| Redwire Post Plate | None
| Redwire Post Relay Plate | The four neighbors adjacent to the skinny sides of the plate

| ![Different types of redwire posts connected and transmitting power](https://commoble.s3.us-east-1.amazonaws.com/images/morered/redwire_posts.png)
| ---
| _Different types of redwire posts transmitting and receiving power_

## Data

| Block | Block/Item ID | Localization Key
| --- | - | -
| Redwire Post | `morered:redwire_post` | `block.morered.redwire_post
| Redwire Post Plate | `morered:redwire_post_plate` | `block.morered.redwire_post_plate`
| Redwire Post Relay Plate | `morered:redwire_post_relay_plate` | `block.morered.redwire_post_relay_plate`

| Block Properties | Value
| --- | -
| Map Color | Red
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
| Render Type | Solid (Redwire Posts) / Cutout (Redwire Post Plates, Redwire Post Relay Plates)

| Item Properties | Value
| --- | -
| Stack Limit | 64

| Blockstate Properties | Values
| --- | -
| `facing` | `{"down", "up", "north", "south", "west", "east"}`
| `power` | `[0,15]`

| Block Tags
| ---
| `morered:redwire_post`

| Item Tags
| ---
| None

| Tint Index | Tint Value
| --- | -
| 0 | No Tint (reserved for particles)
| 1 | Tints quad depending on power value; see [Tintindexes](https://github.com/Commoble/morered/wiki/Tintindexes#redwire-posts)

### Block Entity Data
```
<root>
{
	"connections": [{position}, {position}, {position} . . .]
}
```

| Data Field | Format | Description
| --- | - | -
| `"connections"` | <ul><li>List of Block Position Compounds </li><li>e.g. `[{X: 20, Y: 57, Z: -62}, {X: 20, Y: 57, Z: -59}]`</ul> | The block positions of the other posts this post is connected to

## History
| Version | Changelog
| --- | -
| 1.16.5-2.1.0.0 | <ul><li>Added "morered:redwire_posts" and "morered:bundled_cable_posts" block tags; added relevant blocks to these tags</li><li>Stopped redstone dust from forming connections to logic plates and redwire posts on sides where the block has no input or output</li><li>Fixed bug where redwire posts and redwire post relay plates weren't conducting power through solid blocks as intended</li></ul>
| 1.16.3-2.0.0.0 | <ul><li>Renamed Redwire Posts to Redwire Post Relay Plates</li><li>Added Redwire Posts (without plates) and Redwire Post Plates (without connections to neighbors)</li><li>More Red recipes now use tag ingredients instead of specific items in more places</li><li>Trying to place a block where a redstone wire post wire is is now denied on the client in addition to the server (this will help prevent "phantom blocks" in high-latency situations)</li></ul>
| 1.15.2-1.0.1.0 | Added Redwire Posts (later renamed to Redwire Post Relay Plates)