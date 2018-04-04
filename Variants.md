For transporting values of any type, the variant can be used, akin to weakly typed languages. This object is able to store a value of any type, including arrays and strings, together with its tag. Variants are garbage-collected in the same manner as [dynamic strings](Strings), meaning any (non-global) variant will be collected after the top-level callback ends. The contents of a variant cannot be changed, with the exception of an array which allows changing its elements (but not the size).

* [Usage](#usage)
* [Variant lifetime and garbage collection](#variant-lifetime-and-garbage-collection)

### Usage

There are several functions to create variants using various types of values. To create a variant from a single value, use `var_new`, use `var_new_arr` for arrays, `var_new_str` for strings, and `var_new_var` to clone an existing variant.

There are two general ways to obtain the value stored in the variant. The first one is via `var_get`/`var_get_arr` which simply disregards the tag and copies the cell values. The second one is `var_get_checked`/`var_get_arr_checked` which compares the tag of the output variable with the one stored inside the variant. For explicit comparison, `var_tagof` can be used. Note however that if the AMX doesn't assign any ID to the tag, it cannot be obtained.

```pawn
new Variant:v = var_new(3.14);
new a, Float:b;
if(var_get_checked(v, a)) printf("%d", a); //fails, the value is not untagged
if(var_get_checked(v, b)) printf("%f", b); //succeeds, the tags are same
```

For all equality checks, the tag of the variant is also taken into account. The rules for tag conversions and comparisons are akin to Pawn's without any user-defined conversions: where a warning should be issued, the attempt fails, with the exception of converting a weakly tagged value to an untagged one. However, if there is a sort of an "inheritance" (i.e. `GlobalString` deriving from `String`) relation between the tags, it doesn't cause the check to fail.

For example, if the variant was created from a value tagged as `GlobalString`, its value can be safely stored in a variable tagged as `String`. However, the opposite isn't true, since the conversion from `String` to `GlobalString` could potentially move the string to the global pool and change the behaviour of the code.

### Variant lifetime and garbage collection

Like strings, variants can be located in two pools: the local pool and the global pool. Initially, every variant is created in the local pool, which is cleared when the top-level callback ends. The global pool hosts variant objects whose lifespan exceeds a single callback.

To move variants between these pools, use `var_to_global` and `var_to_local`. The first conversion happens automatically when a variant is assigned to a variable with tag `GlobalVariant`:
```pawn
new GlobalVariant:v = var_new(true);
```