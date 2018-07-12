* [Miscellaneous](#miscellaneous)
* [Strings](#strings)
* [Variants](#variants)
* [Tasks](#tasks)
* [Threads](#threads)
* [AMX](#amx)

### Miscellaneous
```pawn
#define Ref<%0> PP_TAG_PREFIX@%0<Ref>
```
Can be used to disable by-value comparisons for variants or maps storing a value tagged String or Variant. Use like so: `Ref<String>`.

```pawn
#define PP_ALL_TAGS _,bool,Float,VariantTags,StringTags,List,Map
#if defined PP_ADDITIONAL_TAGS
#define AnyTags PP_ALL_TAGS,PP_ADDITIONAL_TAGS
#else
#define AnyTags PP_ALL_TAGS
#endif
#define AnyTag {AnyTags}
```
Many natives accept a value of an arbitrary tag. Define `PP_ADDITIONAL_TAGS` to add more tags, but remember that there is a limit on the maximum number of tags a single parameter can have.

### Strings
```pawn
#define StringTags String,GlobalString
#define StringTag {StringTags}
```
Always use `StringTag` in a parameter list (if you don't expect a specific type of string) so that it is compatible with future changes. Note that using `String` does not ensure that the string is local. Use `StringTags` in a list of multiple tags.

```pawn
#define STRING_NULL (GlobalString:0)
#define INVALID_CHAR (0xFFFFFF00)
```
`STRING_NULL` is a special kind of an immutable string. It is a valid string for all functions, but its value can be changed. Its value is usually `""`, but it can also be `"\1;"` in calls to variadic functions, since most of these crash if an empty string is passed (because amx_StrParam produces a null pointer).

`str_getc` may return `INVALID_CHAR` if an invalid index is specified. This value cannot be in any string, since the top 0xFF denoted a packed string, but in that case it would be 3 0xFF characters. Dynamic strings always store cells, not bytes.

```pawn
#define @ str_new_static
```
`@` itself is an invalid symbol, but a valid definition. Sadly, the parentheses are still required, but this nicely complements the `!` prefix for packed strings.

This extension is disabled by default. Define `PP_SYNTAX` or `PP_SYNTAX_@` to enable it in your script.

```pawn
#define @@ str_val
```
If a lot of conversions happens, you might want to use this extension in that case. However, since this introduces conflicts with other libraries, using `%` for concatenation with values, or `str_format` for performance is advised.

This extension is disabled by default. Define `PP_SYNTAX` or `PP_SYNTAX_@@` to enable it in your script.

### Variants
```pawn
#define VAR_NULL (GlobalVariant:0)
```
The null variant. Returned for invalid operations, but can be used everywhere a variant could be used.

```pawn
#define VariantTags Variant,GlobalVariant
#define VariantTag {VariantTags}
```
Similar to `StringTags`.

### Tasks
```pawn
#define await%9\32;%0; task_await(%0);
#define yield%9\32;%0; task_yield(%0);
```
These are aliases for comfort and similarity to other programming languages. Do _not_ use this in a compound expression, only as a direct statement (`await x;`) or in assignment (`new y = await x;`) since the compiler could misinterpret the parentheses.

These extensions are disabled by default. Define `PP_SYNTAX` or `PP_SYNTAX_AWAIT` and `PP_SYNTAX_YIELD` respectively to enable them in your script.

### Threads
```pawn
#define threaded(%0) for(new PP@ts:_@pp_thread_running=PP@ts:(thread_detach(%0)|1);_@pp_thread_running;_@pp_thread_running=PP@ts:(thread_attach()&0))
```
Initialises a threaded block, by calling `thread_detach` at the beginning and `thread_attach` at the end.

This extension is disabled by default. Define `PP_SYNTAX` or `PP_SYNTAX_THREADED` to enable it in your script.

###AMX
```pawn
#define amx_forked(%0) for(new PP@af:_@pp_amx_forked=PP@af:amx_fork(%0);_@pp_amx_forked;_@pp_amx_forked=PP@af:amx_end_fork())
```
Initiates a forked block, by calling `amx_fork` at the beginning and `amx_end_fork` at the end.

This extension is disabled by default. Define `PP_SYNTAX` or `PP_SYNTAX_AMX_FORKED` to enable it in your script.
