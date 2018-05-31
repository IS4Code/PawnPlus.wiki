```pawn
native Variant:var_new(AnyTag:value, tag_id=tagof(value));
native Variant:var_new_arr(const AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
native Variant:var_new_str(const value[]);
native Variant:var_new_str_s(StringTag:value);
native Variant:var_new_var(VariantTag:value);
```
Creates a new variant from a value. Options are: a single value, an array, a string, or another variant to clone.

```pawn
native GlobalVariant:var_to_global(VariantTag:var);
```
Moves a variant to the global pool, where it will stay unless removed.

```pawn
native Variant:var_to_local(VariantTag:var);
```
Moves a variant back to the local pool.

```pawn
native bool:var_delete(VariantTag:var);
```
Deletes a variant, freeing its memory. Not needed for a local variant.

```pawn
native bool:var_delete_deep(VariantTag:var);
```
Deletes a variant, freeing its memory and all resources it may hold.

```pawn
native bool:var_valid(VariantTag:var);
```
Checks if the variant hasn't been deleted.

```pawn
native Variant:var_clone(VariantTag:var);
```
Clones a variant and all the data it contains (deep copy). To create a shallow copy, use `var_new_var`.

```pawn
native var_get(VariantTag:var, offset=0);
native var_get_arr(VariantTag:var, AnyTag:value[], size=sizeof(value));
native var_get_str(VariantTag:var, value[], size=sizeof(value)) = var_get_arr;
native String:var_get_str_s(VariantTag:var);
native bool:var_get_safe(VariantTag:var, &AnyTag:value, offset=0, tag_id=tagof(value));
native var_get_arr_safe(VariantTag:var, AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
native var_get_str_safe(VariantTag:var, value[], size=sizeof(value));
native String:var_get_str_safe_s(VariantTag:var);
```
Obtains the value stored in the variant, either as a single cell (specifying an offset, if the variant contains an array), or an array. The `_safe` versions check the tag of the output variable, failing if it is not compatible. `var_get_arr`(`_safe`) returns the number of elements.

```pawn
native bool:var_set_cell(VariantTag:var, offset, AnyTag:value);
native bool:var_set_cell_safe(VariantTag:var, offset, AnyTag:value, tag_id=tagof(value));
```
Sets a cell value in an array variant. Doesn't work on cell variants, since they are immutable.

```pawn
native var_tagof(VariantTag:var);
```
Returns the tag id of the value stored in the variant.

```pawn
native var_sizeof(VariantTag:var);
```
Returns the size of the variant in cells (1 for a cell variant).

```pawn
native bool:var_equal(VariantTag:var1, VariantTag:var2);
```
Checks if the two variants are equal. Returns true if they contain the same value. Usable as the `==` operator.

```pawn
native Variant:var_add(VariantTag:var1, VariantTag:var2);
native Variant:var_sub(VariantTag:var1, VariantTag:var2);
native Variant:var_mul(VariantTag:var1, VariantTag:var2);
native Variant:var_div(VariantTag:var1, VariantTag:var2);
native Variant:var_mod(VariantTag:var1, VariantTag:var2);
```
Performs an arithmetic operation on the values in two variants and produces a new one. Overloaded operators are usable as well.
