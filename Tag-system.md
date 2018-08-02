In standard Pawn, tags are used as a mostly compile-time only way of attaching a meaning to a value or a variable. Some functions can accept values with multiple tags and differentiate between them via the tag id passes as a separate parameter (using the `tagof` operator). Each AMX program has its own set of exported tags and their unique identifiers.

### Universal tags

PawnPlus extends the tag system by assigning universal identifiers to different tags based on their name, which is required by [dynamic containers](dynamic-containers) in order to transport a tag identifier from one script to another. This is represented by the `tag_uid` weak tag in Pawn.

To convert a local tag id to a universal tag id and vice-versa, the `tag_uid` and `tag_id` functions can be used, respectively.
```pawn
new tag_uid:uid = tag_uid(tagof(Float:));
assert uid == tag_uid_float;
assert tag_id(uid) == (tagof(Float:));
```
There is a set of predefined tag uids for common Pawn and PawnPlus types for easier access to their functions, and each newly found tag is added to the list when requested.

`tag_uid` values are portable across different scripts, but when the specific tag is not defined in a script where `tag_id` is used, 0 will be returned.

All PawnPlus functions which accept a tag id also accept a tag uid. Since a standard public tag id has always its highest bit set, values less than 0x80000000 will be interpreted as tag uids.
```pawn
new Variant:v = var_new(0x3F800000, .tag_id=tag_uid_float); //equivalent to tagof(Float:)
assert str_val(v) == @("(1.000000)");
```

### Derived tags

PawnPlus offers mechanisms for specifying if a tag is "more specific" than another tag, which is required for obtaining dynamically tagged values from containers in a safe way. A common example is a conversion from `GlobalString` to `String`:
```pawn
new GlobalString:str = @("new str");
new Variant:v = var_new(str);
assert var_tagof(v) == (tagof(GlobalString:));
new String:str2;
assert var_get_safe(v, str2);
```
Even though the variant contains a `GlobalString` value, it can be converted to `String`, because `GlobalString` is a "subtag" of `String` (logically, every `GlobalString` is also a `String`). The underlying mechanism is simple – `GlobalString` is actually defined as `String@Global`. The `@` character is a valid part of a symbol's name and can be used in a tag. PawnPlus treats any tag with `@` inside as a subtag of another tag with a name before the `@`. For example, `A@B@C@D` is a subtag of `A@B@C` which is a subtag of `A@B`, a subtag of `A`. This can be checked with `tag_base`.

### Tag operations

In Pawn, tags can be defined with certain operations on them, for example adding `Float` numbers results in a call to `floatadd`. However, this information must be also available at runtime for the variant system which offers executing operations on variants storing values of any tag. The plugin must know what this line means and what result it should give:
```pawn
var_new(1.0) + var_new(2.0)
```
To ensure a correct operation is called, each tag has an associated set of operations (corresponding to the overloadable Pawn operators and some basic operations recognized by PawnPlus) which can be dynamically invoked via a corresponding variant operation or other functions, like `str_val` or `tag_call_op`. The set of predefined tags cannot have their operation changed, but you can change the operations of any other tag (even derived ones).

You can set up a public function that will receive the operands:
```pawn
forward MyTag_Add(arg1, arg2);
public MyTag_Add(arg1, arg2)
{
    return arg1 * arg2;
}

forward String:MyTag_ToString(arg);
public String:MyTag_ToString(arg)
{
    return str_format("[%d]", arg);
}

main()
{
    new MyTag:a = MyTag:2, MyTag:b = MyTag:3;
    new tag_uid:tag = tag_uid((tagof(a)));
    tag_set_op(tag, tag_op_add, "MyTag_Add");
    tag_set_op(tag, tag_op_string, "MyTag_ToString");
    tag_lock(tag);
    new MyTag:c = MyTag:tag_call_op(tag, tag_op_add, _:a, _:b);
    print_s(str_val(c)); // [6]
}
```
The public functions will be called for every operation defined on `MyTag`, regardless of the calling script. Arithmetic binary and unary operations return values as expected, logical operations return bool, `tag_op_string` must return a dynamic string, `tag_op_hash` returns a cell hash of the value, and other operations (`tag_op_delete`, `tag_op_copy`) return either bool specifying success or a new value.