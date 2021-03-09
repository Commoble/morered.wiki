Tintindexes are used in minecraft's [model json format](https://minecraft.gamepedia.com/Model#Block_models) to assign specific hardcoded tinting functions to specific quads of block and item models. Currently, these functions are assigned to specific block instances, and can only be created or replaced via mods. Some examples of tint indexes from vanilla minecraft include coloring grass and other plants based on biome, or determining how red redstone dust is based on its power level, or coloring spawn eggs items based on the color values assigned to their respective entity type.

More Red uses several custom tinting functions for several of its blocks.

## Logic Plates

Logic plate blocks use a tinting function that tints different overlays of the model based on their blockstate properties. These blocks have three blockstate properties, `input_a`, input_b`, and input_c`, representing whether the given input sides (located 90, 180, and 270 degrees clockwise from the output side, respectively, while observing the top of the block) are receiving power. Logic plates with two inputs generally only use inputs A and C, while logic plates with one inputs generally only use input B.

![Image identifying the sides of a logic plate](https://cubicinterpolation.net/images/morered/sides.png)

If the tintindex of the given quad is less than 1, no tinting will be applied to the quad (-1 is the default when a tintindex is unspecified, and is never tinted; 0 is reserved for block particles, which are not tinted by this function).

If the tintindex of the quad is 1 or greater, then that tintindex indicates which of the following functions is to be used, given boolean inputs A, B, and C:

| Tintindex | Function Name | Function
| --- | - | -
| 1 | FALSE | false
| 2 | TRUE | true
| 3 | A | A
| 4 | B | B
| 5 | C | C
| 6 | NOT A | !A
| 7 | NOT B | !B
| 8 | NOT C | !C
| 9 | AND | A && B && C
| 10 | NAND | !(A && B && C)
| 11 | OR | A || B || C
| 12 | NOR | !(A || B || C)
| 13 | XOR AC | A != C
| 14 | XNOR AC | A == C
| 15 | MULTIPLEX | if B then C, else A
| 16 | A NOR A NOR C | !(a || !(a || c))
| 17 | C NOR A NOR C | !(c || !(a || C))
| 18* | SET LATCH | `powered` state of latch is true
| 19* | UNSET LATCH | `powered` state of latch is false
| 20 | AND 2 | A && C
| 21 | NAND 2 | !(A && C)

`*`SET LATCH and UNSET LATCH use the internal state of latches rather than the input states.

If the function evaluates to TRUE, then the quad's colors are not tinted. If the function evaluates to FALSE, then the quad's colors are multiplied by `#560000` (darkening the red and removing any green or blue).

Items of blocks that use this tinting function are tinted as if all of the inputs are false.

The following blocks and items use this tinting function:

  * [AND Gate](https://github.com/Commoble/morered/wiki/AND-Gate)
  * [Diode](https://github.com/Commoble/morered/wiki/Diode)
  * [Latch](https://github.com/Commoble/morered/wiki/Latch)
  * [Multiplexer](https://github.com/Commoble/morered/wiki/Multiplexer)
  * [NAND-Gate](https://github.com/Commoble/morered/wiki/NAND-Gate)
  * [NOR Gate](https://github.com/Commoble/morered/wiki/NOR-Gate)
  * [NOT Gate](https://github.com/Commoble/morered/wiki/NOT-Gate)
  * [OR Gate](https://github.com/Commoble/morered/wiki/OR-Gate)
  * [Two Input AND Gate](https://github.com/Commoble/morered/wiki/Two-Input-AND-Gate)
  * [Two Input NAND Gate](https://github.com/Commoble/morered/wiki/Two-Input-NAND-Gate)
  * [XNOR Gate](https://github.com/Commoble/morered/wiki/XNOR-Gate)
  * [XOR Gate](https://github.com/Commoble/morered/wiki/XOR-Gate)
