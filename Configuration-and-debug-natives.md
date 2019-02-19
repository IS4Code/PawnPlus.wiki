#### `pp_hook_strlen`
```pawn
native pp_hook_strlen(bool:hook);
```
Dynamic strings can hold the null character, but AMX API function `amx_StrLen` ignores the characters that come after it. It is hooked by default to take null characters into account for dynamic strings, but it can be toggled.

#### `pp_hook_check_ref_args`
```pawn
native pp_hook_check_ref_args(bool:hook);
```
Variadic functions (with `...`) pass all arguments by reference, meaning `amx_GetAddr` will be used on the actual variable and not on the string address. It is possible to look into the variable if it contains a string address, but this decreases performance of _every_ call and may misinterpret normal values. This function enables this behaviour.

#### `pp_max_recursion`
```pawn
native pp_max_recursion(level);
```
Changes the maximum allowed number of nested calls to `amx_Exec`, i.e. the maximum size of recursion of entering the script. By default, it is unlimited. Setting this to a sufficient number can prevent crashes cause by unrestricted recursion. This limit is global.

#### `pp_error_level`
```pawn
native error_level:pp_error_level(error_level:level);
```
Sets the minimum error level that causes abortion of the script when an error occurs. This level is script-local.

#### `pp_num_*`
```pawn
native pp_num_tasks();
native pp_num_local_strings();
native pp_num_global_strings();
native pp_num_local_variants();
native pp_num_global_variants();
native pp_num_lists();
native pp_num_maps();
native pp_num_guards();
native pp_num_local_iters();
native pp_num_global_iters();
native pp_num_local_handles();
native pp_num_global_handles();
native pp_num_natives();
```

Obtains the sizes of various pools. These functions can be used for testing memory leaks, but not for iterating the elements, since they are not accessed using an index.

#### `pp_entry_s`
```pawn
native String:pp_entry_s();
```
Returns the name of the current entry point, as a dynamic string. An entry point is the public function that was used to enter the code which called `pp_entry`. Special values are "#main" if the entry point is the main function of the script, or "#cont" if the script was resumed from a paused state but the context was lost. If the context is not present (e.g. in a threaded block), `STRING_NULL` is returned.

#### `pp_collect`
```pawn
native pp_collect();
```
Clears all strings, variants, and iterators in the local/temporary pools. It is not advised to call this function, since it may delete objects which are still in use, and the pools are cleared automatically anyway.