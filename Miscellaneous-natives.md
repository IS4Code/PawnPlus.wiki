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

Since guards are attached to the current context, they are not freed if a task is being awaited, because the context is saved and restored when the task is completed. Guards cannot be used in a threaded block, because it has no context.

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

### Tags
```pawn
native tag_uid(tag_id);
```
Returns the universal identifier of a tag. The returned value can be used in all scripts to refer to the same tag.

```pawn
native tag_id(tag_uid);
```
Returns the local identifier of a tag (i.e. the result of `tagof`). A valid tag has always the highest bit set, so mask it with `0x7FFFFFFF` for comparisons. Returns 0 for invalid tags only.

```pawn
native tag_name(tag_uid, name[], size=sizeof(name));
```
Returns the name of a tag, identified by its universal identifier. Returns the length of the name.

```pawn
native String:tag_name_s(tag_uid);
```
Returns the name of a tag, as a dynamic string.

```pawn
native tag_base(tag_uid);
```
Returns the base the tag is derived from. The name of the tag specifies its base by appending `@` and a subname to it.

```pawn
native bool:tag_derived_from(tag_uid, base_uid);
```
Returns true if a specific tag is derived from another, either directly or indirectly.