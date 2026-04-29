## Types
There's a lot of different type definitions in the project which may seem redundant as they define names for similar types.
The reason for this is semantics and to help both readability and reverse engineering. The usage for the most important type definitions are outlined below.

Type definitions | Usage
--- | :--- |
`char`, `short`, `int` | For game code where the value is not unsigned. |
`u_char`, `u_short`, `u_int` | For game code where the value is unsigned. |
`s_char`, `s_short`, `s_int` | For game code where the value explicitly must be signed to match. |
`u8`, `u16`, `u32` | For PSY-Q SDK or in game code when making the size of the type is important for semantic understanding. |
`s8`, `s16`, `s32` | Explicitly signed. For PSY-Q SDK or in game code when making the size of the type is important for semantic understanding. |
`mem_addr` | For cases where a `u_int` is used to hold a memory address. |
`undefined8`, `undefined16`, `undefined32` | For cases where the type is tentative or uncertain. |

## Struct Defintions
When defining struct, there are several guidelines. Consider the example below:

```c
typedef struct {
    /* 0x0 */ u_short x;
    /* 0x2 */ undefined2 unk2;
    /* 0x4 */ u_short z;
    /* 0x6 */ u16 pad6;
} Vector; // Size: 0x8
```
* Each field should have a comment indicating the offset of the field, such as `/* 0x2 */`.
* At the end of struct definition, there should be a comment indicating the size of the struct, such as `// Size: 0x8`.
* When there are fields which are padding added by the compiler or where it's certain that the field is unsued, they should be named `pad[field_offset]` and the type should use the explicitly sized variants to make it clear how big the padded field is.
* In cases where it's unknown what the field is used for or where names haven't been recovered yet, they should be named `unk[field_offset]`. If the type is also unknown use the `undefined` variants.

The reason for these conventions is many. Making all field offsets and padding explicit helps during reverse engineering. Making tentative and uncertain names and types clear helps to know when it's okay to change it and not.

## Variable names
* If a variable is a pointer, prefix the name with `p`. For example, `pAddress` helps make it clear that the variable holds a pointer to an address semantically.
* Global variables should be prefixed with `g_`. For example `g_pCamera` helps make it clear that the variable is a global pointer to a camera.

## Function names
* Function names are prefixed with the overlay they belong to. For example, `ShopMenuParseNumberToString` makes it clear that the function belongs to the shop menu overlay.