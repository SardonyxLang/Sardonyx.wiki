There are several data types in Sardonyx:

- Ints, numbers with no decimal point. Examples include `-5`, `5`, and `73`.
- Nums, floating point numbers. Created using `.`, for example: `5.5`, `-6.7`. Unfortunately, nums currently suffer from Ruby's floating point issues, but a patch for this should be rolled out by version 0.5.0.
- Strs, created using `"`, for example: `"abc"`, `"a"`, and `""`.
- Booleans, created by writing either `true` or `false`.
- Arrays, which can hold any amount of any other data type, for example: `[5, 6]`, `[]`, `["a", 1]`. Arrays can be indexed using `()`: `[1, 2, 3](0)` is `1`.
= Nil. Nil cannot be created, and is only returned by some native Ruby functions.

Currently no typechecking happens in the standard library, so things like `5 + "a"` will throw a Ruby error. However, this should be fixed by version 0.4.0.
Note that these types do not have concrete definitions; at present, there is no way to know the type of a value. All values are first class and can be passed around.

When used in `if` and `while`, values are tested for truthiness. The rules for truthiness are as follows:
- Arrays and strings are truthy if not empty.
- The boolean `false` is not truthy.
- Nil is not not truthy.
- All other values are truthy.