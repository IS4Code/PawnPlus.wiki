### Construction and destruction

#### `native String:str_new(const str[], str_create_mode:mode=str_preserve);`
Creates a new (local) dynamic string from a string buffer (packed or unpacked). The `mode` parameter specifies the combination of operations that should be performed on the string after creation. If `str_truncate` is set, the function will trim the cells to single bytes. If `str_no_nulls` is set, it will replace all occurences of the null character with `0x00FFFF00` (the highest byte is 0 so that it is not recognized as a packed string, but it is not a null character as understood by `amx_StrLen`.

#### `native String:str_new_arr(const arr[], size=sizeof(arr), str_create_mode:mode=str_preserve);`
Creates a new (local) dynamic string from an array of cells. `mode` works the same way as for `str_new`.

#### `native String:str_new_static(const str[], str_create_mode:mode=str_preserve, size=sizeof(str));`
This function is intended to be used for "static" strings, i.e. string literals (`"abc"`) or auto-sized const strings (`new const str[] = "abc";`). It uses the size of the array to determine the length of the string. Thanks to this, null characters in the string are correctly included in the new string. This works for packed strings too, but null characters at the end may not be recognized.

By default, this native has an alias `@` (if `PP_NO_ALIASES` is not defined).

#### `native String:str_new_buf(size);`
Creates a new string constructed from the null character repeated `size` times. Intended for use as an output buffer.

#### `native AmxString:str_addr(StringTag:str);`
This function is called by every assignment to an `AmxString` variable. It obtains the address of the string object relative to the data section of the AMX machine, so that it will be rejected by `amx_GetAddr` and handled by its hook.

#### `native AmxStringBuffer:str_buf_addr(StringTag:str);`
Like `str_addr`, but returns the address of the character data of the string instead of the string instance itself. Useful for SA-MP native functions that do not call `amx_GetAddr` to obtain the address. Automatically called when a conversion to `AmxStringBuffer` occurs.

#### `native GlobalString:str_to_global(StringTag:str);`
Moves a string to the global string pool, so that it will not be collected at the end of the top-level callback. It returns the argument (now a global string). Every assignment to `GlobalString` automatically calls it.

#### `native String:str_to_local(StringTag:str);`
Moves the string back to the local string pool in the same manner as `str_to_global`. It is _not_ called when an assignment from `GlobalString` to `String` occurs.

#### `native bool:str_delete(StringTag:str);`
Frees the memory containing the string object. Works on local strings too, but it is not recommended. Returns true on success.

#### `native bool:str_valid(ConstStringTag:str);`
Returns true if the string pointer points to a valid (local or global) string.

#### `native String:str_clone(ConstStringTag:str);`
Creates a new string with the copy of characters from `str`.

#### `native String:str_val(AnyTag:value, TagTag:tag_id=tagof(value));`
Converts a value to a string. The tag of the value determines its format. This function has an alias `@@`, enabled if `PP_SYNTAX_@@` is defined.

#### `native String:str_val_arr(AnyTag:value[], size=sizeof(value), TagTag:tag_id=tagof(value));`
Converts an array to a string. The tag of the array determines its format.

### Properties

#### `native str_len(ConstStringTag:str);`
Returns the length of the string (in cells).

#### `native str_get(ConstStringTag:str, buffer[], size=sizeof(buffer), start=0, end=cellmax);`
Copies the cells from a dynamic string to a buffer. Start and end index in the string may be specified to copy only a part of the string. Returns the number of characters copied. `start` and `end` may be negative, meaning the offset from the _end_ of the string.

#### `native str_getc(ConstStringTag:str, pos);`
Returns the cell/character at the specified position in the string, or `INVALID_CHAR` if `pos` is invalid.

#### `native str_setc(StringTag:str, pos, value);`
Sets the cell/character at the specified position. Returns the original character, or `INVALID_CHAR` on failure.

#### `native str_cmp(ConstStringTag:str1, ConstStringTag:str2);`
Compares two strings for (case-sensitive) equality. Returns a negative value if the first string precedes the second, a positive number if the first string follows the second, or 0 if they are equal. Used by the `==` operator.

#### `native bool:str_empty(ConstStringTag:str);`
Returns true if the string is empty (i.e. its length is zero).

#### `native bool:str_eq(ConstStringTag:str1, ConstStringTag:str2);`
Return true if the two strings are equal (if they contain the same characters). Used by `operator==(StringTag:,StringTag:)`.

#### `native str_findc(ConstStringTag:str, value, offset=0);`
Attempts to find a character in the string. Returns the first position of the character (starting from `offset`), or -1 on failure.

#### `native str_find(ConstStringTag:str, ConstStringTag:value, offset=0);`
Attempts to find a substring in the string. Returns the first position of the substring (starting from `offset`), or -1 on failure.

### Immutable operations

#### `native String:str_cat(ConstStringTag:str1, ConstStringTag:str2);`
Concatenates two strings together, always producing a new string. Used by the `+` operator.

#### `native String:str_sub(ConstStringTag:str, start=0, end=cellmax);`
Returns a substring from the specified string.

#### `native List:str_split(ConstStringTag:str, const delims[]);`
Separates the input string using delimiter characters. The result is a list of strings (non-dynamic). `_s` version is also available.

#### `native String:str_join(List:list, const delim[]);`
Joins a list of values with a delimiter. The values may be any type, in which case `str_val` is used on them. `_s` version is also available.

#### `native String:str_to_lower(ConstStringTag:str);`
Creates a copy of the string with all characters converted to lowercase.

#### `native String:str_to_upper(ConstStringTag:str);`
Creates a copy of the string with all characters converted to upperase.

### Mutable operations

#### `native String:str_set(StringTag:target, StringTag:other);`
Modifies the characters of the first string to match the second string.

#### `native String:str_append(StringTag:target, StringTag:other);`
Appends the characters of the second string to the first one.

#### `native String:str_ins(StringTag:target, StringTag:other, pos);`
Inserts a string into another string on the specified position.

#### `native String:str_del(StringTag:target, start=0, end=cellmax);`
Deletes a part of the string as `[start, end)`. If `end` is smaller than `start`, it *leaves* the specified range and deletes the surrounding parts.

#### `native String:str_clear(StringTag:str);`
Removes all characters from the string. Equivalent to `str_del` with the default values.

#### `native String:str_resize(StringTag:str, size, padding=0);`
Sets the length of the string. If the string will be longer, `padding` will fill the new cells.

#### `native String:str_set_to_lower(StringTag:str);`
Converts all characters in the string to lowercase.

#### `native String:str_set_to_upper(StringTag:str);`
Converts all characters in the string to uppercase.

### Other

#### `native String:str_format(const format[], {StringTags,Float,_}:...);`
Analogous to standard `format`, except that it returns a dynamic string. All standard formatting specifiers are usable, and several new ones can be used. `%S` and `%Q` behave the same way as `%s` and `%q`, but they accept dynamic strings (`String:` and `GlobalString:`, _not_ `AmxString:`). In addition, `%o` is included to format a number using base 8. `_s` version is also available.

#### `native String:str_set_format(StringTag:target, const format[], {StringTags,Float,_}:...);`
Instead of creating a new string instance, this uses an existing instance to store the output. `_s` version is also available.
