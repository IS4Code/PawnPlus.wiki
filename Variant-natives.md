### Construction and destruction

#### `native Variant:var_new_*(...);`
```pawn
native Variant:var_new(AnyTag:value, TagTag:tag_id=tagof(value));
native Variant:var_new_arr(const AnyTag:value[], size=sizeof(value), TagTag:tag_id=tagof(value));
native Variant:var_new_arr_2d(const AnyTag:value[][], size=sizeof(value), size2=sizeof(value[]), TagTag:tag_id=tagof(value));
native Variant:var_new_arr_3d(const AnyTag:value[][][], size=sizeof(value), size2=sizeof(value[]), size3=sizeof(value[][]), TagTag:tag_id=tagof(value));
native Variant:var_new_str(const value[]);
native Variant:var_new_str_s(ConstStringTag:value);
native Variant:var_new_var(ConstVariantTag:value);
```
Creates a new variant from a value. Options are: a single value, an array, a string, or another variant to clone.

#### `native Variant:var_new_buf(size, TagTag:tag_id=0);`
Creates a new array variant.

#### `native GlobalVariant:var_to_global(VariantTag:var);`
Moves a variant to the global pool, where it will stay unless removed.

#### `native Variant:var_to_local(VariantTag:var);`
Moves a variant back to the local pool.

#### `native bool:var_delete(VariantTag:var);`
Deletes a variant, freeing its memory. Not needed for a local variant.

#### `native bool:var_delete_deep(VariantTag:var);`
Deletes a variant, freeing its memory and all resources it may hold.

#### `native bool:var_valid(ConstVariantTag:var);`
Checks if the variant hasn't been deleted.

#### `native Variant:var_clone(ConstVariantTag:var);`
Clones a variant and all the data it contains (deep copy). To create a shallow copy, use `var_new_var`.

### Properties

#### `native var_get_*(ConstVariantTag:var, ...);`
```pawn
native var_get(ConstVariantTag:var, const offsets[]={cellmin}, offsets_size=sizeof(offsets));
native var_get_arr(ConstVariantTag:var, AnyTag:value[], const offsets[]={cellmin}, size=sizeof(value), offsets_size=sizeof(offsets));
native var_get_str(ConstVariantTag:var, value[], const offsets[]={cellmin}, size=sizeof(value), offsets_size=sizeof(offsets)) = var_get_arr;
native String:var_get_str_s(ConstVariantTag:var, const offsets[]={cellmin}, offsets_size=sizeof(offsets));
native bool:var_get_safe(ConstVariantTag:var, &AnyTag:value, const offsets[]={cellmin}, offsets_size=sizeof(offsets), TagTag:tag_id=tagof(value));
native var_get_arr_safe(ConstVariantTag:var, AnyTag:value[], const offsets[]={cellmin}, size=sizeof(value), offsets_size=sizeof(offsets), TagTag:tag_id=tagof(value));
native var_get_str_safe(ConstVariantTag:var, value[], const offsets[]={cellmin}, size=sizeof(value), offsets_size=sizeof(offsets));
native String:var_get_str_safe_s(ConstVariantTag:var, const offsets[]={cellmin}, offsets_size=sizeof(offsets));
```
Obtains the value stored in the variant, either as a single cell (specifying the array offsets, if the variant contains an array), or an array. The `_safe` versions check the tag of the output variable, failing if it is not compatible. `var_get_arr`(`_safe`) returns the number of elements.

#### `native bool:var_set_cell(VariantTag:var, AnyTag:value, const offsets[]={cellmin}, offsets_size=sizeof(offsets));`
Sets a cell value in an array variant. Doesn't work on cell variants, since they are immutable.

#### `native bool:var_set_cell_safe(VariantTag:var, AnyTag:value, const offsets[]={cellmin}, offsets_size=sizeof(offsets), TagTag:tag_id=tagof(value));`
Sets a cell value in an array variant, but checks if the tags are compatible.

#### `native var_tagof(ConstVariantTag:var);`
Returns the tag id of the value stored in the variant.

#### `native tag_uid:var_tag_uid(ConstVariantTag:var);`
Returns the tag uid of the value stored in the variant.

#### `native var_sizeof(ConstVariantTag:var, const offsets[]={cellmin}, offsets_size=sizeof(offsets));`
Returns the size of the variant in cells (1 for a cell variant).

### Operations
```pawn
native Variant:var_add(ConstVariantTag:var1, ConstVariantTag:var2);
native Variant:var_sub(ConstVariantTag:var1, ConstVariantTag:var2);
native Variant:var_mul(ConstVariantTag:var1, ConstVariantTag:var2);
native Variant:var_div(ConstVariantTag:var1, ConstVariantTag:var2);
native Variant:var_mod(ConstVariantTag:var1, ConstVariantTag:var2);
native Variant:var_neg(ConstVariantTag:var);
native Variant:var_inc(ConstVariantTag:var);
native Variant:var_dec(ConstVariantTag:var);
native bool:var_eq(ConstVariantTag:var1, ConstVariantTag:var2);
native bool:var_neq(ConstVariantTag:var1, ConstVariantTag:var2);
native bool:var_lt(ConstVariantTag:var1, ConstVariantTag:var2);
native bool:var_gt(ConstVariantTag:var1, ConstVariantTag:var2);
native bool:var_lte(ConstVariantTag:var1, ConstVariantTag:var2);
native bool:var_gte(ConstVariantTag:var1, ConstVariantTag:var2);
native bool:var_not(ConstVariantTag:var);
```
Performs a binary or unary operation on the variant values based on their tags. Overloaded operators are usable as well.

#### `native Variant:var_call_op(VariantTag:var, tag_op:tag_op, AnyTag:...);`
Calls an operation on a variant according to its tag. Returns a new variant with the same tag.

#### `native Variant:var_call_op_raw(VariantTag:var, tag_op:tag_op, AnyTag:...);`
Like `var_call_op`, but the tag of the variant is removed after the operation.
