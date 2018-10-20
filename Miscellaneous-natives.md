#### `native pawn_call_native(const function[], const format[], AnyTag:...);`
You can use this function to call a native function specified by its name. The native function doesn't have to be used in the script. `format` accepts the same  specifiers as `CallLocalFunction`, but enhanced with a couple of new ones. -1 is returned if the function cannot be found, and -2 is returned in case of an error.

Additional specifiers are `S`, which can be used for dynamic strings (tagged `String` or `GlobalString`), `v` for passing a variant, and `l` for passing a list of variants as the argument list.

The type of the variant determines whether it is to be passed by value or by reference. If the variant is a single cell, its value is passed directly to the function. If it is an array variant, the array will be copied to the AMX machine and its address passed to the function. Using `*`, `a` or `s` as the specifier will pass directly the reference to the variable to the native function, and thus doesn't need any length after it.

If `+` is the last specifier, the remaining arguments are passed directly to the function.

#### `native pawn_call_public(const function[], const format[], AnyTag:...);`
This function call a public function in the current script. It works exactly like `pawn_call_native`.

#### `native CallbackHandler:pawn_register_callback(const callback[], const handler[], handler_flags:flags=handler_default, const additional_format[]="", AnyTag:...);`
Registers a new handler for a callback specified by its name. The handler must be a public function, which will be called every time before `callback` is to be called in the script. Additional parameters may be prepended to the parameters of the callback, which could be used to keep a "state" together with the handler instance.

`flags` specify how the function should be handled. `handler_return` will place an additional by-ref parameter before the callback parameters to specify what should be returned from the callback. Specifying `handler_args` will allow the handler to modify the original arguments to the function on the stack, even if they are not by-ref.

In addition to common `CallLocalFunction` specifiers, `additional_format` also supports `a` (array, its size is implied as the next argument), and `e` (the new event ID, the same that the function returns).

If the handler returns a non-zero value, the base callback will not be executed (and the value will be returned from it if `handler_return` was not used). The base callback must be always present in the script.

#### `native pawn_unregister_callback(CallbackHandler:id);`
Removes the handler specified by its ID so it will not be triggered anymore.

#### `native NativeHook:pawn_add_hook(const function[], const format[], const handler[], const additional_format[]="", AnyTag:...);`
Dynamically hooks a native function with a custom handler. When the native function is called (in any script), `handler` will be called with the arguments passed according to `format`. The handler may call the original function with modified arguments, or return a new value without even calling the original function.

#### `native NativeHook:pawn_add_filter(const function[], const format[], const handler[], filter_type:type=filter_in, const additional_format[]="", AnyTag:...);`
Registers a filter (a special type of hook) for a given native function. The type of the filter can be either `filter_in` (pre-hook) or `filter_out` (post-hook). The filter will be called every time the function is called (either before the call or after the call).

A by-ref argument is placed before the actual function arguments, which are also turned to by-ref to allow modifications. If the handler returns true, inner handlers or hooks (or the native function itself) will not be called, but outer output handlers may be still executed (depending on the order of registration).

#### `native pawn_remove_hook(NativeHook:id);`
Removes a hook or a filter.

#### `native List:pawn_get_args(const format[], bool:byref=false, level=0);`
Returns the arguments provided to the function at the given level (current if `level` is 0) as a heterogenous list of values based on the format. If `byref` is specified, the arguments will be read as references instead of values.

### Guards

#### `native Guard:pawn_guard(AnyTag:value, tag_id=tagof(value));`
Creates a new guard for a specific resource. If the result is stored in a properly-tagged variable, its destructor is called at the end of the scope, freeing the resource it was guarding (string, variant, list, map) and its contents. Otherwise, the resource is freed after the current public function ends.

Since guards are attached to the current context, they are not freed if a task is being awaited, because the context is saved and restored when the task is completed. Guards cannot be used in a threaded block, because it has no context.

#### `native Guard:pawn_guard_arr(AnyTag:value[], size=sizeof(value), tag_id=tagof(value));`
Creates a new guard for an array of resources (passed by value). Semantics akin to `pawn_guard`.

#### `native bool:pawn_guard_valid(Guard:guard);`
Returns true if the guard is valid, or false otherwise.

#### `native bool:pawn_guard_free(Guard:guard);`
Deletes the guard and frees the resource.
