* [Config](#config)
* [Miscellaneous](#miscellaneous)
* [Guards](#guards)
* [Strings](#strings)
* [Variants](#variants)
* [Lists](#lists)
* [Maps](#maps)
* [Tasks](#tasks)
* [Threads](#threads)
* [Tags](#tags)

## Config
```pawn
native pp_hook_strlen(bool:hook);
```
Dynamic strings can hold the null character, but AMX API function `amx_StrLen` ignores the characters that come after it. It is hooked by default to take null characters into account for dynamic strings, but it can be toggled.

```pawn
native pp_hook_check_ref_args(bool:hook);
```
Variadic functions (with `...`) pass all arguments by reference, meaning `amx_GetAddr` will be used on the actual variable and not on the string address. It is possible to look into the variable if it contains a string address, but this decreases performance of _every_ call and may misinterpret normal values. This function enables this behaviour.

```pawn
native pp_num_tasks();
native pp_num_local_strings();
native pp_num_global_strings();
native pp_num_local_variants();
native pp_num_global_variants();
native pp_num_lists();
native pp_num_maps();
native pp_num_guards();
```

Obtains the sizes of various pools.

## Miscellaneous
```pawn
native pawn_call_native(const function[], const format[], AnyTag:...);
```
You can use this function to call a native function specified by its name. The native function doesn't have to be used in the script. `format` accepts the same  specifiers as `CallLocalFunction`, but enhanced with a couple of new ones. -1 is returned if the function cannot be found, and -2 is returned in case of an error.

Additional specifiers are `S`, which can be used for dynamic strings (tagged `String` or `GlobalString`), `v` for passing a variant, and `l` for passing a list of variants as the argument list.

The type of the variant determines whether it is to be passed by value or by reference. If the variant is a single cell, its value is passed directly to the function. If it is an array variant, the array will be copied to the AMX machine and its address passed to the function. Using `*`, `a` or `s` as the specifier will pass directly the reference to the variable to the native function, and thus doesn't need any length after it.

If `+` is the last specifier, the remaining arguments are passed directly to the function.

```pawn
native pawn_call_public(const function[], const format[], AnyTag:...);
```
This function call a public function in the current script. It works exactly like `pawn_call_native`.

```pawn
native callback:pawn_register_callback(const callback[], const handler[], const additional_format[], {_,Float}:...);
```
Registers a new handler for a callback specified by its name. The handler must be a public function, which will be called every time before `callback` is to be called in the script. Additional parameters may be prepended to the parameters of the callback, which could be used to keep a "state" together with the handler instance.

In addition to common `CallLocalFunction` specifiers, `additional_format` also supports `a` (array, its size is implied as the next argument), and `e` (the new event ID, the same that the function returns).

```pawn
native pawn_unregister_callback(callback:id);
```
Removes the handler specified by its ID so it will not be triggered anymore.

```pawn
native hook:pawn_prehook_native(const function[], const format[], const handler[], const additional_format[]="", AnyTag:...);
```
Registers a pre-hook for a specific native function, identified by its name. When the function is called with parameters specified by _format_, _handler_ is called in the current script, optionally with extra arguments specified in *additional_format*, similarly to `pawn_register_callback`. `e` can be used to denote the registered hook id, for use in `pawn_remove_hook`.

The signature of the handler function must be as follows:
```pawn
public Handler(AMX:amx, /*additional arguments*/, &result, /*by-ref arguments*/)
```
A pre-hook is invoked before a native function is called. The handler may modify the arguments, the result, or return false to suppress calling other handlers or the native function. _amx_ can be checked against `amx_this()`.

```pawn
native hook:pawn_posthook_native(const function[], const format[], const handler[], const additional_format[]="", AnyTag:...);
```
Usage similar to `pawn_prehook_native`. A post-hook is invoked after the native function is called.

```pawn
native pawn_remove_hook(hook:id);
```
Removes a hook (pre-hook or post-hook).

### Guards

```pawn
native Guard:pawn_guard(AnyTag:value, tag_id=tagof(value));
```
Creates a new guard for a specific resource. If the result is stored in a properly-tagged variable, its destructor is called at the end of the scope, freeing the resource it was guarding (string, variant, list, map) and its contents. Otherwise, the resource is freed after the current public function ends.

Guarded resources are not freed if a task is being awaited.

```pawn
native Guard:pawn_guard_arr(AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
```
Creates a new guard for an array of resources (passed by value). Semantics akin to `pawn_guard`.

```pawn
native bool:pawn_guard_valid(Guard:guard);
```
Returns true if the guard is valid, or false otherwise.

```pawn
native bool:pawn_guard_free(Guard:guard);
```
Deletes the guard and frees the resource.

### Strings
```pawn
native String:str_new(const str[], str_create_mode:mode=str_preserve);
```
Creates a new (local) dynamic string from a string buffer (packed or unpacked). The `mode` parameter specifies the combination of operations that should be performed on the string after creation. If `str_truncate` is set, the function will trim the cells to single bytes. If `str_no_nulls` is set, it will replace all occurences of the null character with `0x00FFFF00` (the highest byte is 0 so that it is not recognized as a packed string, but it is not a null character as understood by `amx_StrLen`.

```pawn
native String:str_new_arr(const arr[], size=sizeof(arr), str_create_mode:mode=str_preserve);
```
Creates a new (local) dynamic string from an array of cells. `mode` works the same way as for `str_new`.

```pawn
native String:str_new_static(const str[], str_create_mode:mode=str_preserve, size=sizeof(str));
```
This function is intended to be used for "static" strings, i.e. string literals (`"abc"`) or auto-sized const strings (`new const str[] = "abc";`). It uses the size of the array to determine the length of the string. Thanks to this, null characters in the string are correctly included in the new string. This works for packed strings too, but null characters at the end may not be recognized.

By default, this native has an alias `@` (if `PP_NO_ALIASES` is not defined).

```pawn
native String:str_new_buf(size);
```
Creates a new string constructed from the null character repeated `size` times. Intended for use as an output buffer.

```pawn
native AmxString:str_addr(StringTag:str);
```
This function is called by every assignment to an `AmxString` variable. It obtains the address of the string object relative to the data section of the AMX machine, so that it will be rejected by `amx_GetAddr` and handled by its hook.

```pawn
native AmxStringBuffer:str_buf_addr(StringTag:str);
```
Like `str_addr`, but returns the address of the character data of the string instead of the string instance itself. Useful for SA-MP native functions that do not call `amx_GetAddr` to obtain the address. Automatically called when a conversion to `AmxStringBuffer` occurs.

```pawn
native GlobalString:str_to_global(StringTag:str);
```
Moves a string to the global string pool, so that it will not be collected at the end of the top-level callback. It returns the argument (now a global string). Every assignment to `GlobalString` automatically calls it.

```pawn
native String:str_to_local(StringTag:str);
```
Moves the string back to the local string pool in the same manner as `str_to_global`. It is _not_ called when an assignment from `GlobalString` to `String` occurs.

```pawn
native bool:str_delete(StringTag:str);
```
Frees the memory containing the string object. Works on local strings too, but it is not recommended. Returns true on success.

```pawn
native bool:str_valid(StringTag:str);
```
Returns true if the string pointer points to a valid (local or global) string. Should be only used as a last resort.

```pawn
native str_len(StringTag:str);
```
Returns the length of the string (in cells).

```pawn
native str_get(StringTag:str, buffer[], size=sizeof(buffer), start=0, end=cellmax);
```
Copies the cells from a dynamic string to a buffer. Start and end index in the string may be specified to copy only a part of the string. Returns the number of characters copied. `start` and `end` may be negative, meaning the offset from the _end_ of the string.

```pawn
native str_getc(StringTag:str, pos);
```
Returns the cell/character at the specified position in the string, or `INVALID_CHAR` if `pos` is invalid.

```pawn
native str_setc(StringTag:str, pos, value);
```
Sets the cell/character at the specified position. Returns the original character, or `INVALID_CHAR` on failure.

```pawn
native str_cmp(StringTag:str1, StringTag:str2);
```
Compares two strings for (case-sensitive) equality. Returns a negative value if the first string precedes the second, a positive number if the first string follows the second, or 0 if they are equal. Used by the `==` operator.

```pawn
native bool:str_empty(StringTag:str);
```
Returns true if the string is empty (i.e. its length is zero).

```pawn
native bool:str_equal(StringTag:str1, StringTag:str2);
```
Return true if the two strings are equal (if they contain the same characters). Used by `operator==(StringTag:,StringTag:)`.

```pawn
native str_findc(StringTag:str, value, offset=0);
```
Attempts to find a character in the string. Returns the first position of the character (starting from `offset`), or -1 on failure.

native str_find(StringTag:str, StringTag:value, offset=0);
Attempts to find a substring in the string. Returns the first position of the substring (starting from `offset`), or -1 on failure.

```pawn
native String:str_int(val);
```
Converts the specified integer value to a string (in base 10).

```pawn
native String:str_float(Float:val);
```
Converts the specified floating-point value to a string.

```pawn
stock String:str_val({_,StringTags,Float}:val, tag=tagof(val));
```
Returns a new string from the argument (can be integer, float or another string), or `STRING_NULL` if another tag is used. This function as an alias `@@` but it is enabled only if `PP_MORE_ALIASES` is defined.

```pawn
native String:str_cat(StringTag:str1, StringTag:str2);
```
Concatenates two strings together, always producing a new string. Used by the `+` operator.

```pawn
native String:str_sub(StringTag:str, start=0, end=cellmax);
```
Returns a substring from the specified string.

```pawn
native String:str_clone(StringTag:str);
```
Clones the specified string, producing a new instance. Equivalent to `str_sub` with the default values.

```pawn
native String:str_set(StringTag:target, StringTag:other);
```
Modifies the characters of the first string to match the second string.

```pawn
native String:str_append(StringTag:target, StringTag:other);
```
Appends the characters of the second string to the first one.

```pawn
native String:str_del(StringTag:target, start=0, end=cellmax);
```
Deletes a part of the string as `[start, end)`. If `end` is smaller than `start`, it *leaves* the specified range and deletes the surrounding parts.

```pawn
native String:str_clear(StringTag:str);
```
Removes all characters from the string. Equivalent to `str_del` with the default values.

```pawn
native String:str_resize(StringTag:str, size, padding=0);
```
Sets the length of the string. If the string will be longer, `padding` will fill the new cells.

```pawn
native String:str_format(const format[], {StringTags,Float,_}:...);
native String:str_format_s(StringTag:format, {StringTags,Float,_}:...);
```
Analogous to standard `format`, except that it returns a dynamic string. All standard formatting specifiers are usable, and several new ones can be used. `%S` and `%Q` behave the same way as `%s` and `%q`, but they accept dynamic strings (`String:` and `GlobalString:`, _not_ `AmxString:`). In addition, `%o` is included to format a number using base 8.

```pawn
native String:str_set_format(StringTag:target, const format[], {StringTags,Float,_}:...);
```
Instead of creating a new string instance, this uses an existing instance to store the output.
native String:str_set_format_s(StringTag:target, StringTag:format, {StringTags,Float,_}:...);

```pawn
native List:str_split(StringTag:str, const delims[]);
native List:str_split_s(StringTag:str, StringTag:delims);
```
Separates the input string using delimiter characters. The result is a list of strings (non-dynamic).

```pawn
native String:str_join(List:list, const delim[]);
native String:str_join_s(List:list, StringTag:delim);
```
Joins a list of values with a delimiter. The values may be any type, in which case `str_val` is used on them.

## Variants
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

## Lists
```pawn
native List:list_new();
native List:list_new_arr(AnyTag:values[], size=sizeof(values), tag_id=tagof(values));
native List:list_new_args(AnyTag:...);
native List:list_new_args_str(...);
native List:list_new_args_var(VariantTag:...);
```
Creates a new list, optionally from an array of values (must be properly tagged), or an argument list. Only the tag of the first element can be correctly obtained.

```pawn
native bool:list_delete(List:list);
```
Deletes a list and frees its memory. Required after you're done with the object.

```pawn
native bool:list_delete_deep(List:list);
```
Deletes a list and frees its memory together with all resources it may contain.

```pawn
native bool:list_valid(List:list);
```
Returns true if the list pointer is valid.

```pawn
native list_size(List:list);
```
Returns the number of elements in the list.

```pawn
native bool:list_clear(List:list);
```
Removes all elements in the list.

```pawn
native list_add(List:list, AnyTag:value, index=-1, tag_id=tagof(value));
native list_add_arr(List:list, const AnyTag:value[], index=-1, size=sizeof(value), tag_id=tagof(value));
native list_add_str(List:list, const value[], index=-1);
native list_add_var(List:list, VariantTag:value, index=-1);
```
Adds a new element from a list, constructed either from a single value, an array, a string, or a variant. Optionally, `index` can be used to specify the position of the new element in the list. Returns the index of the element.

```pawn
native list_add_args(List:list, AnyTag:...);
native list_add_args_str(List:list, ...);
native list_add_args_var(List:list, VariantTag:...);
```
Adds the passed arguments to the list as its elements.

```pawn
native list_add_list(List:list, List:range, index=-1);
```
Copies values from one list into another one. Returns the index where the values from `range` start in `list`.

```pawn
native bool:list_remove(List:list, index);
```
Removes an element from the list at a specific index. The following values are moved to fill the gap.

```pawn
native list_get(List:list, index, offset=0);
native list_get_arr(List:list, index, AnyTag:value[], size=sizeof(value));
native Variant:list_get_var(List:list, index);
native bool:list_get_safe(List:list, index, &AnyTag:value, offset=0, tag_id=tagof(value));
native list_get_arr_safe(List:list, index, AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
```
Returns the value of an element in a list, at a specific index. The `_safe` versions check the tag of the output. Other semantics same as for variants.

```pawn
native bool:list_set(List:list, index, AnyTag:value, tag_id=tagof(value));
native bool:list_set_arr(List:list, index, const AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
native bool:list_set_str(List:list, index, const value[]);
native bool:list_set_var(List:list, index, VariantTag:value);
```
Replaces a value at a specific position in a list with a new one.

```pawn
native bool:list_set_cell(List:list, index, offset, AnyTag:value);
native bool:list_set_cell_safe(List:list, index, offset, AnyTag:value, tag_id=tagof(value));
```
Sets the value of a single cell in an array stored in the list.

```pawn
native list_tagof(List:list, index);
```
Returns the tag of an element in the list.

```pawn
native list_sizeof(List:list, index);
```
Returns the size of an element in the list.

```pawn
native ListIterator:list_iter(List:list);
```
Creates a new iterator pointing to the beginning of the list.

```pawn
native ListIterator:list_next(ListIterator:iter);
```
Advances a list iterator by 1 (usable as the `++` operator).

```pawn
native bool:list_iter_valid(List:list, ListIterator:iter);
```
Checks if an iterator points to an existing element in the list. Returns false for the end of the list.

```pawn
native iter_get(ListIterator:iter, offset=0);
native iter_get_arr(ListIterator:iter, AnyTag:value[], size=sizeof(value));
native Variant:iter_get_var(ListIterator:iter);
native bool:iter_get_safe(ListIterator:iter, &AnyTag:value, offset=0, tag_id=tagof(value));
native iter_get_arr_safe(ListIterator:iter, AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
```
Same as `list_get`, but without the index (provided by the iterator).

```pawn
native bool:iter_set(ListIterator:iter, AnyTag:value, tag_id=tagof(value));
native bool:iter_set_arr(ListIterator:iter, const AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
native bool:iter_set_str(ListIterator:iter, const value[]);
native bool:iter_set_var(ListIterator:iter, VariantTag:value);
native bool:iter_set_cell(ListIterator:iter, offset, AnyTag:value);
native bool:iter_set_cell_safe(ListIterator:iter, offset, AnyTag:value, tag_id=tagof(value));
```
Same as `list_set`, but without the index.

## Maps
```pawn
native Map:map_new();
native Map:map_new_args(AnyTag:...);
native Map:map_new_args_str(AnyTag:...);
native Map:map_new_args_var(AnyTag:...);
native Map:map_new_str_args(AnyTag:...);
native Map:map_new_str_args_str(...);
native Map:map_new_str_args_var({_,VariantTags}:...);
native Map:map_new_var_args(AnyTag:...);
native Map:map_new_var_args_str({_,VariantTags}:...);
native Map:map_new_var_args_var(VariantTag:...);
```
Creates a new map, optionally from the argument list, each key followed by its value. Only the tag of the first element can be correctly obtained.

```pawn
native bool:map_delete(Map:map);
```
Deletes a map and frees its memory. Must be called when you are done with the object.

```pawn
native bool:map_delete_deep(Map:map);
```
Deletes a map and frees its memory, together with the resources it may contain.

```pawn
native bool:map_valid(Map:map);
```
Returns true if the map pointer is valid.

```pawn
native map_size(Map:map);
```
Returns the number of pairings in a map.

```pawn
native bool:map_add(Map:map, AnyTag:key, AnyTag:value, key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_add_arr(Map:map, AnyTag:key, const AnyTag:value[], value_size=sizeof(value), key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_add_str(Map:map, AnyTag:key, const value[], key_tag_id=tagof(key));
native bool:map_add_var(Map:map, AnyTag:key, VariantTag:value, key_tag_id=tagof(key));
native bool:map_arr_add(Map:map, const AnyTag:key[], AnyTag:value, key_size=sizeof(key), key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_arr_add_arr(Map:map, const AnyTag:key[], const AnyTag:value[], key_size=sizeof(key), value_size=sizeof(value), key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_arr_add_str(Map:map, const AnyTag:key[], const value[], key_size=sizeof(key), key_tag_id=tagof(key));
native bool:map_arr_add_var(Map:map, const AnyTag:key[], VariantTag:value, key_size=sizeof(key), key_tag_id=tagof(key));
native bool:map_str_add(Map:map, const key[], AnyTag:value, value_tag_id=tagof(value));
native bool:map_str_add_arr(Map:map, const key[], const AnyTag:value[], value_size=sizeof(value), value_tag_id=tagof(value));
native bool:map_str_add_str(Map:map, const key[], const value[]);
native bool:map_str_add_var(Map:map, const key[], VariantTag:value);
native bool:map_var_add(Map:map, VariantTag:key, AnyTag:value, value_tag_id=tagof(value));
native bool:map_var_add_arr(Map:map, VariantTag:key, const AnyTag:value[], value_size=sizeof(value), value_tag_id=tagof(value));
native bool:map_var_add_str(Map:map, VariantTag:key, const value[]);
native bool:map_var_add_var(Map:map, VariantTag:key, VariantTag:value);
```
Creates a new pairing the map, specifying the key and the value. Returns true if the insertion was successful (i.e. no pairing with the same key was present). The key and the value can be constructed from a single cell, an array, a string, or a variant.

```pawn
native map_add_map(Map:map, Map:other, bool:overwrite);
```
Copies the pairings from `other` to `map`. If `overwrite` is true, it will overwrite the values if they are paired with a key from `other`. Returns the number of newly added pairs.

```pawn
native bool:map_remove(Map:map, AnyTag:key, key_tag_id=tagof(key));
native bool:map_arr_remove(Map:map, const AnyTag:key[], key_size=sizeof(key), key_tag_id=tagof(key));
native bool:map_str_remove(Map:map, const key[]);
native bool:map_var_remove(Map:map, VariantTag:key);
```
Removes a pairing from a map, specified by its key.

```pawn
native map_get(Map:map, AnyTag:key, offset=0, key_tag_id=tagof(key));
native map_get_arr(Map:map, AnyTag:key, AnyTag:value[], value_size=sizeof(value), key_tag_id=tagof(key));
native Variant:map_get_var(Map:map, AnyTag:key, key_tag_id=tagof(key));
native bool:map_get_safe(Map:map, AnyTag:key, &AnyTag:value, offset=0, key_tag_id=tagof(key), value_tag_id=tagof(value));
native map_get_arr_safe(Map:map, AnyTag:key, AnyTag:value[], value_size=sizeof(value), key_tag_id=tagof(key), value_tag_id=tagof(value));
native map_arr_get(Map:map, const AnyTag:key[], offset=0, key_size=sizeof(key), key_tag_id=tagof(key));
native map_arr_get_arr(Map:map, const AnyTag:key[], AnyTag:value[], value_size=sizeof(value), key_size=sizeof(key), key_tag_id=tagof(key));
native Variant:map_arr_get_var(Map:map, const AnyTag:key[], key_size=sizeof(key), key_tag_id=tagof(key));
native bool:map_arr_get_safe(Map:map, const AnyTag:key[], &AnyTag:value, offset=0, key_size=sizeof(key), key_tag_id=tagof(key), value_tag_id=tagof(value));
native map_arr_get_arr_safe(Map:map, const AnyTag:key[], AnyTag:value[], value_size=sizeof(value), key_size=sizeof(key), key_tag_id=tagof(key), value_tag_id=tagof(value));
native map_str_get(Map:map, const key[], offset=0);
native map_str_get_arr(Map:map, const key[], AnyTag:value[], value_size=sizeof(value));
native Variant:map_str_get_var(Map:map, const key[]);
native bool:map_str_get_safe(Map:map, const key[], &AnyTag:value, offset=0, value_tag_id=tagof(value));
native map_str_get_arr_safe(Map:map, const key[], AnyTag:value[], value_size=sizeof(value), value_tag_id=tagof(value));
native map_var_get(Map:map, VariantTag:key, offset=0);
native map_var_get_arr(Map:map, VariantTag:key, AnyTag:value[], value_size=sizeof(value));
native Variant:map_var_get_var(Map:map, VariantTag:key);
native bool:map_var_get_safe(Map:map, VariantTag:key, &AnyTag:value, offset=0, value_tag_id=tagof(value));
native map_var_get_arr_safe(Map:map, VariantTag:key, AnyTag:value[], value_size=sizeof(value), value_tag_id=tagof(value));
```
Obtains the value specified by its key from a map.

```pawn
native bool:map_set(Map:map, AnyTag:key, AnyTag:value, key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_set_arr(Map:map, AnyTag:key, const AnyTag:value[], value_size=sizeof(value), key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_set_str(Map:map, AnyTag:key, const value[], key_tag_id=tagof(key));
native bool:map_set_var(Map:map, AnyTag:key, VariantTag:value, key_tag_id=tagof(key));
native bool:map_arr_set(Map:map, const AnyTag:key[], AnyTag:value, key_size=sizeof(key), key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_arr_set_arr(Map:map, const AnyTag:key[], const AnyTag:value[], value_size=sizeof(value), key_size=sizeof(key), key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_arr_set_str(Map:map, const AnyTag:key[], const value[], key_size=sizeof(key), key_tag_id=tagof(key));
native bool:map_arr_set_var(Map:map, const AnyTag:key[], VariantTag:value, key_size=sizeof(key), key_tag_id=tagof(key));
native bool:map_str_set(Map:map, const key[], AnyTag:value, value_tag_id=tagof(value));
native bool:map_str_set_arr(Map:map, const key[], const AnyTag:value[], value_size=sizeof(value), value_tag_id=tagof(value));
native bool:map_str_set_str(Map:map, const key[], const value[]);
native bool:map_str_set_var(Map:map, const key[], VariantTag:value);
native bool:map_var_set(Map:map, VariantTag:key, AnyTag:value, value_tag_id=tagof(value));
native bool:map_var_set_arr(Map:map, VariantTag:key, const AnyTag:value[], value_size=sizeof(value), value_tag_id=tagof(value));
native bool:map_var_set_str(Map:map, VariantTag:key, const value[]);
native bool:map_var_set_var(Map:map, VariantTag:key, VariantTag:value);
```
Sets the value for a specific key in a map, or adds a new one if it doesn't exist.

```pawn
native bool:map_set_cell(Map:map, AnyTag:key, offset, AnyTag:value, key_tag_id=tagof(key));
native bool:map_set_cell_safe(Map:map, AnyTag:key, offset, AnyTag:value, key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_arr_set_cell(Map:map, const AnyTag:key[], offset, AnyTag:value, key_size=sizeof(key), key_tag_id=tagof(key));
native bool:map_arr_set_cell_safe(Map:map, const AnyTag:key[], offset, AnyTag:value, key_size=sizeof(key), key_tag_id=tagof(key), value_tag_id=tagof(value));
native bool:map_str_set_cell(Map:map, const key[], offset, AnyTag:value);
native bool:map_str_set_cell_safe(Map:map, const key[], offset, AnyTag:value, value_tag_id=tagof(value));
native bool:map_var_set_cell(Map:map, VariantTag:key, offset, AnyTag:value);
native bool:map_var_set_cell_safe(Map:map, VariantTag:key, offset, AnyTag:value, value_tag_id=tagof(value));
```
Sets the value of a single cell in an array specified by its key in a map.

```pawn
native map_key_at(Map:map, index, offset=0);
native map_arr_key_at(Map:map, index, AnyTag:key[], key_size=sizeof(key));
native Variant:map_var_key_at(Map:map, index);
native bool:map_key_at_safe(Map:map, index, &AnyTag:key, offset=0, key_tag_id=tagof(key));
native map_arr_key_at_safe(Map:map, index, AnyTag:key[], key_size=sizeof(key), key_tag_id=tagof(key));
```
Returns the key located at a specific numerical index in a map. Not very good for enumerating.

```pawn
native map_value_at(Map:map, index, offset=0);
native map_arr_value_at(Map:map, index, AnyTag:value[], value_size=sizeof(value));
native Variant:map_var_value_at(Map:map, index);
native bool:map_value_at_safe(Map:map, index, &AnyTag:value, offset=0, value_tag_id=tagof(value));
native map_arr_value_at_safe(Map:map, index, AnyTag:value[], value_size=sizeof(value), key_tag_id=tagof(value));
```
Returns the value located at a specific numerical index in a map.

```pawn
native map_tagof(Map:map, AnyTag:key, key_tag_id=tagof(key));
native map_arr_tagof(Map:map, const AnyTag:key[], key_size=sizeof(key), key_tag_id=tagof(key));
native map_str_tagof(Map:map, const key[]);
native map_var_tagof(Map:map, VariantTag:key);
```
Returns the tag of a value specified by its key in a map.

```pawn
native map_sizeof(Map:map, AnyTag:key, key_tag_id=tagof(key));
native map_arr_sizeof(Map:map, const AnyTag:key[], key_size=sizeof(key), key_tag_id=tagof(key));
native map_str_sizeof(Map:map, const key[]);
native map_var_sizeof(Map:map, VariantTag:key);
```
Returns the size of a value specified by its key in a map.

```pawn
native MapIterator:map_iter(Map:map);
```
Creates a new iterator pointing at the first key-value pair in the map (unordered).

```pawn
native MapIterator:map_next(MapIterator:iter);
```
Advances the map iterator by 1 (usable as the `++` operator).

```pawn
native bool:map_iter_valid(Map:map, MapIterator:iter);
```
Checks if the iterator points to a valid pair in the map.

```pawn
native iter_get_key(MapIterator:iter, offset=0);
native iter_get_key_arr(MapIterator:iter, AnyTag:value[], size=sizeof(value));
native Variant:iter_get_key_var(MapIterator:iter);
native bool:iter_get_key_safe(MapIterator:iter, &AnyTag:value, offset=0, tag_id=tagof(value));
native iter_get_key_arr_safe(MapIterator:iter, AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
```
Returns the key specified by an iterator in the map. Similar to `map_key_at`.

```pawn
native iter_get_value(MapIterator:iter, offset=0);
native iter_get_value_arr(MapIterator:iter, AnyTag:value[], size=sizeof(value));
native Variant:iter_get_value_var(MapIterator:iter);
native bool:iter_get_value_safe(MapIterator:iter, &AnyTag:value, offset=0, tag_id=tagof(value));
native iter_get_value_arr_safe(MapIterator:iter, AnyTag:value[], size=sizeof(value), tag_id=tagof(value));
```
Returns the value specified by an iterator in the map. Similar to `map_value_at`.

```pawn
native bool:iter_set_value(MapIterator:iter, AnyTag:value, value_tag_id=tagof(value));
native bool:iter_set_value_arr(MapIterator:iter, const AnyTag:value[], size=sizeof(value), value_tag_id=tagof(value));
native bool:iter_set_value_str(MapIterator:iter, const value[]);
native bool:iter_set_value_var(MapIterator:iter, VariantTag:value);
```
Sets the value in a pair pointed to by the iterator.

```pawn
native bool:iter_set_value_cell(MapIterator:iter, offset, AnyTag:value);
native bool:iter_set_value_cell_safe(MapIterator:iter, offset, AnyTag:value, value_tag_id=tagof(value));
```
Sets a single cell in an array value for a pair pointed to by the iterator.

## Tasks
```pawn
native wait_ticks(ticks);
```
Performs a non-blocking wait for the specified number of server ticks. If `ticks` is zero, returns immediately. If `ticks` is negative, waits forever.

```pawn
native wait_ms(interval);
```
Performs a non-blocking wait for the specified number of milliseconds. If `interval` is zero, returns immediately. If `interval` is negative, waits forever.

```pawn
native task:task_new();
```
Creates a new non-finished task and returns its ID.

```pawn
native task_set_result(task:task, {_,Float,StringTags}:result);
```
Sets the result of a task.

```pawn
native task_get_result(task:task);
```
Returns the result of a task as an untagged value. Use `Float:` for floating-point values.

```pawn
native task:task_ticks(ticks);
```
Creates a new task that will be completed after the specified number of ticks passes. If `ticks` is 0, the task is created as completed, or it is never completed if `ticks` is negative.

```pawn
native task:task_ms(interval);
```
Creates a new task that will be completed after the specified number of milliseconds passes. If `interval` is 0, the task is created as completed, or it is never completed if `interval` is negative.

```pawn
native task_await(task:task);
```
Performs a non-blocking waiting for the completion of the specified task. Returns the result of the task after it is completed. Aliased as `await` if `PP_NO_ALIASES` is not defined.

```pawn
native task_yield({_,Float,StringTags}:value);
```
Sets the result of the immediate containing public function after the execution is paused. Aliased as `yield` if `PP_NO_ALIASES` is not defined.

## Threads
```pawn
native thread_detach(sync_flags:flags);
```
Detaches the execution of the code from the main thread, executing it in a new thread on the next tick. `flags` may specify how outer synchronisation happens in the new thread.

```pawn
native thread_attach();
```
Attachs the execution back to the main thread.

The two functions above are wrapped in the `threaded` pseudo-statement which calls them automatically when appropriate.

```pawn
native thread_sync();
```
If the thread was created with `sync_explicit`, callbacks to the code are delayed after the thread ends. Calling this function executes them immediately.

```pawn
native thread_sleep(ms);
```
Pauses the thread for the specified number of milliseconds. Works in the main thread too (will pause the server).

```pawn
native thread_id(id[], size=sizeof id);
```
Returns the identifier of the current thread, usually numeric.

```pawn
native String:thread_id_s();
```
The same as above, but using a dynamic string.

## Tags
```pawn
native tag_uid(tag_id);
```
Returns the universal id of a tag. The result is valid in all scripts.

```pawn
native tag_id(tag_uid);
```
Returns the local id of a tag, or 0 if the tag is not defined in the script.

```pawn
native tag_name(tag_uid, name[], size=sizeof(name));
native String:tag_name_s(tag_uid);
```
Returns the name of a tag.

```pawn
native bool:tag_derived_from(tag_uid, baseuid);
```
Checks if a tag is derived from another one. `Base@Derived` is derived from `Base`.