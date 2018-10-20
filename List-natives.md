### Construction and destruction

#### `native List:list_new_*(...);`
```pawn
native List:list_new();
native List:list_new_arr(AnyTag:values[], size=sizeof(values), TagTag:tag_id=tagof(values));
native List:list_new_args(AnyTag:...);
native List:list_new_args_str(...);
native List:list_new_args_var(ConstVariantTag:...);
```
Creates a new list, optionally from an array of values (must be properly tagged), or an argument list. Only the tag of the first element can be correctly obtained.

#### `native bool:list_delete(List:list);`
Deletes a list and frees its memory. Required after you're done with the object.

#### `native bool:list_delete_deep(List:list);`
Deletes a list and frees its memory together with all resources it may contain.

#### `native bool:list_valid(List:list);`
Returns true if the list pointer is valid.

#### `native bool:list_clear(List:list);`
Removes all elements in the list.

#### `native List:list_clone(List:list);`
Clones a list and all the data it contains (deep copy). You can use `list_add_list` to copy only the values.

### Properties

#### `native list_size(List:list);`
Returns the number of elements in the list.

#### `native list_add_*(List:list, ...);`
```pawn
native list_add(List:list, AnyTag:value, index=-1, tag_id=tagof(value));
native list_add_arr(List:list, const AnyTag:value[], index=-1, size=sizeof(value), tag_id=tagof(value));
native list_add_str(List:list, const value[], index=-1);
native list_add_var(List:list, VariantTag:value, index=-1);
```
Adds a new element from a list, constructed either from a single value, an array, a string, or a variant. Optionally, `index` can be used to specify the position of the new element in the list. Returns the index of the element.

#### `native list_add_args_*(List:list, ...);`
```pawn
native list_add_args(List:list, AnyTag:...);
native list_add_args_str(List:list, ...);
native list_add_args_var(List:list, ConstVariantTag:...);
```
Adds the passed arguments to the list as its elements.

#### `native list_add_list(List:list, List:range, index=-1);`
Copies values from one list into another one. Returns the index where the values from `range` start in `list`.

#### `native bool:list_remove(List:list, index);`
Removes an element from the list at a specific index. The following values are moved to fill the gap.

#### `native list_get_*(List:list, index, ...);`
```pawn
native list_get(List:list, index, offset=0);
native list_get_arr(List:list, index, AnyTag:value[], size=sizeof(value));
native Variant:list_get_var(List:list, index);
native bool:list_get_safe(List:list, index, &AnyTag:value, offset=0, tag_id=tagof(value));
native list_get_arr_safe(List:list, index, AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
```
Returns the value of an element in a list, at a specific index. The `_safe` versions check the tag of the output. Other semantics same as for variants.

#### `native bool:list_set_*(List:list, index, ...);`
```pawn
native bool:list_set(List:list, index, AnyTag:value, tag_id=tagof(value));
native bool:list_set_arr(List:list, index, const AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
native bool:list_set_str(List:list, index, const value[]);
native bool:list_set_var(List:list, index, VariantTag:value);
```
Replaces a value at a specific position in a list with a new one.

#### `native bool:list_set_cell(List:list, index, offset, AnyTag:value);`
Sets the value of a single cell in an array stored in the list.

#### `native bool:list_set_cell_safe(List:list, index, offset, AnyTag:value, tag_id=tagof(value));`
Sets the value of a single cell in an array stored in the list. Checks if the tags are compatible.

#### `native list_tagof(List:list, index);`
Returns the tag of an element in the list.

#### `native list_sizeof(List:list, index);`
Returns the size of an element in the list.

#### `native Iter:list_iter(List:list);`
Creates a new iterator pointing to the beginning of the list.
