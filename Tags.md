More Red defines several block and item tags, and adds numerous items from both More Red and vanilla minecraft to tags to improve recipe flexibility.

| Contents
| ---
| <ol><li>[Block Tags](#block-tags)</li><li>[Item Tags](#item-tags)</li><li>[History](#history)</li></ol>

## Block Tags

| Tag ID | Values | Purpose
| --- | - | -
| morered:bundled_cable_posts | <ul><li>[morered:bundled_cable_post](https://github.com/Commoble/morered/wiki/Bundled-Cable-Post)</li><li>[morered:bundled_cable_relay_plate](https://github.com/Commoble/morered/wiki/Bundled-Cable-Relay-Plate)</li></ul> | Defines which blocks can be connected by a [Bundled Cable Spool](https://github.com/Commoble/morered/wiki/Bundled-Cable-Spool)
| morered:redwire_posts | <ul><li>[morered:redwire_post](https://github.com/Commoble/morered/wiki/Redwire-Post)</li><li>[morered:redwire_post_plate](https://github.com/Commoble/morered/wiki/Redwire-Post-Plate)</li><li>[morered:redwire_post_relay_plate](https://github.com/Commoble/morered/wiki/Redwire-Post-Relay-Plate)</li></ul> | Defines which blocks can be connected by a [Redwire Spool](https://github.com/Commoble/morered/wiki/Redwire-Spool)

## Item Tags

| Tag ID | Values | Purpose
| --- | - | -
| forge:smooth_stone | <ul><li>[minecraft:smooth_stone](https://minecraft.gamepedia.com/Smooth_Stone)</li></ul> | Used for recipes
| forge:ingots/copper | None | Delegated to by the `morered:red_alloyable_ingots` tag for use in [Red Alloy Ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot) recipes
| forge:ingots/red_alloy | <ul><li>[morered:red_alloy_ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)</li></ul> | Legacy tag; no longer used
| forge:ingots/redstone_alloy | <ul><li>[morered:red_alloy_ingot](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)</li></ul> | Used for recipes
| forge:quarter_slabs/smooth_stone | <ul><li>[morered:stone_plate](https://github.com/Commoble/morered/wiki/Stone-Plate)</li></ul> | Used for recipes
| forge:slabs/smooth_stone | <ul><li>[morered:stone_plate](https://minecraft.gamepedia.com/Slab)</li></ul> | Used for recipes
| forge:wools/black | <ul><li>[minecraft:black_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/blue | <ul><li>[minecraft:blue_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/brown | <ul><li>[minecraft:brown_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/cyan | <ul><li>[minecraft:cyan_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/gray | <ul><li>[minecraft:gray_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/green | <ul><li>[minecraft:green_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/light_blue | <ul><li>[minecraft:light_blue_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/light_gray | <ul><li>[minecraft:light_gray_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/lime | <ul><li>[minecraft:lime_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/magenta | <ul><li>[minecraft:magenta_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/orange | <ul><li>[minecraft:orange_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/pink | <ul><li>[minecraft:pink_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/purple | <ul><li>[minecraft:purple_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/red | <ul><li>[minecraft:red_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/white | <ul><li>[minecraft:white_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| forge:wools/yellow | <ul><li>[minecraft:yellow_wool](https://minecraft.gamepedia.com/Wool)</li></ul> | Used for recipes
| morered:bundled_network_cables | <ul><li>[morered:bundled_network_cable](https://github.com/Commoble/morered/wiki/Bundled-Network-Cable)</li></ul> | Used for recipes
| morered:colored_network_cables | All 16 variants of the [Colored Network Cables](https://github.com/Commoble/morered/wiki/Colored-Network-Cables) | Used for recipes
| morered:network_cables | <ul><li>#morered:bundled_network_cables</li><li>#morered:colored_network_cables</li></ul> | Used for recipes
| morered:red_alloy_wires | <ul><li>[morered:red_alloy_wire](https://github.com/Commoble/morered/wiki/Red-Alloy-Wire)</li></ul> | Used for recipes
| morered:red_alloyable_ingots | <ul><li>#forge:ingots/copper</li><li>#forge:ingots/iron</li></ul> | Defines which types of ingots are useable when crafting [Red Alloy Ingots](https://github.com/Commoble/morered/wiki/Red-Alloy-Ingot)

## History

| Version | Changelog
| --- | -
| 1.16.5-2.1.0.0 | Added block tags for redwire posts and bundled cable posts; added item tags for red alloy wires, network cables, colored network cables, bundled network cables, and all the wools
| 1.16.3-2.0.1.0 | Added `forge:ingots/redstone_alloy` item tag; deprecated use of `forge:ingots/red_alloy`, recipes now use the other tag
| 1.16.3-2.0.0.0 | Added these item tags: `forge:dusts/redstone`, `forge:quarter_slabs/smooth_stone`, `forge:slabs/smooth_stone`, `forge:smooth_stone`
| 1.15.2-1.0.1.0 | Added these item tags: `forge:ingots/red_alloy`, `forge:ingots/copper`, `forge:red_alloyable_ingots`