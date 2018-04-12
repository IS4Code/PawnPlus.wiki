Pawn has limited support for compound types and pratically zero support for dynamically-sized container types. PawnPlus adds a couple of containers which are dynamically sized and able to store values of any type. Internally, these containers store variants.

## Variants
### Introduction

A variant is an object able to store values of multiple "types". When such an object is constructed from a value, not only is the numerical value stored in the object, but also the tag of the value as specified using Pawn:
```pawn
new Variant:v = var_new(3.14);
assert var_tagof(v) == (tagof(Float:));
```
Using variants, functions can accept a value of any kind and decide how to process it based on the information stored within the object. Functions like `var_sizeof` and `var_tagof` are equivalent to the similarly-named operators in Pawn. As implied by the presence of `var_sizeof`, variants are also able to store single-dimensional arrays:
```pawn
new Variant:v = var_new_arr(Float:{1.1, 2.2, 3.3});
assert var_tagof(v) == (tagof(Float:));
assert var_sizeof(v) == 3;
assert Float:var_get(v, 0) == 1.1;
assert Float:var_get(v, 1) == 2.2;
assert Float:var_get(v, 2) == 3.3;
```
`var_new_arr` automatically determines the size and tag of the array and copies its data into the variant.

The value inside the variant can be obtained using two methods. The first one, shown above, is type-unsafe. Calling `var_get` and retagging the value works if the tag of the variant is known beforehand, but assuming the tag may cause potential bugs in the code. Instead, the type-safe equivalent of this function is recommended:
```pawn
new Variant:v1 = var_new(true);
new Variant:v2 = var_new(-1.0);
new c, bool:b, Float:f;
assert var_get_safe(v1, c) && c == 1;
assert var_get_safe(v1, b) && b == true;
assert var_get_safe(v2, f) && f == -1.0;
assert !var_get_safe(v2, c);
```
`var_get_safe` compares the tag of the variant with the tag of the variable, and obtains the value if it deems it compatible. The are two compatibility rules: weakly tagged value (with a tag not starting by an uppercase letter) can be stored in an untagged variable, and `GlobalString` and `GlobalVariant` can be stored in `String` and `Variant`, respectively.

In Pawn, variants are passed by reference. This means that a function accepting a variant may potentially cause side effects by modifying the value inside the variant. To prevent unintentional modifying of the value, non-array variants are immutable. However, it is possible to change the content of array variants, but not the tag or size:
```pawn
new Variant:v = var_new_arr({1, 2, 3});
var_set_cell(v, 1, 55); //or type-safe var_set_cell_safe
```

### Operations
For easier usage, variants support standard operators and treat them as if applied on their values. This includes arithmetical operators and `==`:
```pawn
new Variant:v = var_new(12);
v *= var_new(16);
assert v == var_new(192);
```
In the current version, variants must have compatible types in order to successfully use any operators on them. It is not possible to multiply a float variant by an integer variant and so on. If the variants store a reference to another object (dynamic string, another variant etc.), their value will not be inspected and only the references will be compared.

Operators also work on array variants, if they have compatible tags and sizes. The method is the same regardless of the operator: elements in both arrays are paired and the operation is performed on all pairs, producing a new array of the same size.
```pawn
new String:arr[3];
arr[0] = @("a"), arr[1] = @("b"), arr[2] = @("c");
new Variant:v = var_new_arr(arr);
v += var_new(@("x"));
assert str_val(v) == @("({ax, bx, cx})");
```
In this example, `x` is appended to all strings in the array.

### Lifetime and garbage collection
Variants are pooled in the same way as dynamic strings. They can reside in one of two pools: the local pool or the global pool. Initially, every variant in Pawn is created in the local pool, and can be moved to the global pool by either calling `var_to_global` or by assigning to `GlobalVariant:`.

Variants in the local pool are garbage collected as soon as the top-level callback ends. If a variant's lifetime must extend the execution of a single callback (even if asynchronous functions like `wait_ms` are used), it must be first moved into the global pool, or it would be deleted. Variants in the global pool are never automatically deleted, only by calling `var_delete` or moving them back to the local pool by calling `var_to_local`.

### Types of variants
A variant can be constructed from four different kinds of values: a single cell (with an arbitrary tag), a single-dimensional array (with an arbitrary tag), a string (untagged array), or another variant.

There is a difference between a variant constructed from an array and a variant constructed from a string. Internally, a string variant has a special `char` tag which identifies it and makes it incompatible with regular arrays. Since `char` is a keyword in Pawn (used for char arrays), it is impossible to tag any value with it. However, it is possible to take advantage of the tag compatibility rules and tag an array with any subtag of `char`, making it being treated as a string. If tagged this way, even single values are treated as characters:
```pawn
assert var_new_str("test") != var_new_arr("test");
assert var_new_str("test") == var_new_arr(char@:"test");
assert str_val(var_new(char@:'A')) == @("(A)");
```
There is also a special type of a variant, the null variant, represented by `VAR_NULL`. It has zero size and cannot be deleted.

## Lists
### Introduction
Lists in PawnPlus use C++'s `std::vector` type to represent a linear mutable container with variable size. Lists are heterogenous, meaning they can store values of any kind (internally stored using by-value variants). Their size can be increased by inserting new elements, or decreased by removing existing elements. Lists are not stored in any pool and _must_ be deleted explicitly with `list_delete` when no longer needed.

### Operations
New values can be inserted into a list using the `list_add` family of functions, one for each type of a variant:
```pawn
new List:l = list_new();
list_add(l, true);
list_add_arr(l, Float:{1.0, 2.0});
list_add_str(l, "test");
list_add_var(l, VAR_NULL);
```
Since the internal element type of a list is variant, a value of any kind may be inserted. The value is copied into the list.

Obtaining the values is akin to variants:
```pawn
new bool:b, Float:f[2], s[5], c;
assert list_get_safe(l, 0, b);
assert list_get_arr_safe(l, 1, f);
assert list_get_arr_safe(l, 2, s);
assert !list_get_safe(l, 3, c); //null has no value
```
Unlike variants, you can modify any element in a list and overwrite it with a new value, using the `list_set` family of functions. It is not possible to add a new element this way; attempts to set elements past the end of the list will fail.

### Lifetime
Lists are not garbage collected, and will reside forever in memory if not deleted. Values stored inside lists are, even though variants, bound to the existence of the list and will not be deleted in the manner standard variants are. However, a list, variant, or string _reference_ inside a list is not bound to the list instance and has its own lifetime.
```pawn
new List:l = list_new();
new GlobalString:s = @("str");
list_add(l, s); //string is passed by reference
list_delete(l);
assert str_is_valid(s); //s still exists and must be deleted
```

### Generic list
In general, any value may be stored inside a list. However, it is possible to limit the usage of lists at compilation time and restrict it to a certain tag. First, a constructed List type must be defined, specifying its inner tag:
```pawn
#if !defined List@Float
@define_List<Float>;
#endif
```
This defines all necessary natives and operators for this tag, it also defines a special symbol `List@Float` which can be used to check if the type is not already defined. After this, `List<Float>` can be used to refer to a list of `Float` values:
```pawn
new List<Float>:l = list_new<Float>();
list_add<Float>(l, 1.0);
list_add<Float>(l, 1.1);
list_add<Float>(l, true); //tag mismatch
assert list_tagof(List:l, 2) == (tagof(Float:));
new Float:f = list_get<Float>(l, 2);
```
Even though an attempt to insert a `bool` value is made, the value will still be inserted tagged as `Float`. All sensible functions will be usable, and any attempt to call a generic function on a concrete list will fail. However, since the restriction is not present at run-time, retagging a list to its base tag will allow inserting any values to it:
```pawn
new List<Float>:l = list_new<Float>();
list_add(List:l, false);
assert list_tagof(List:l, 0) != (tagof(Float:));
```
Notice the need to retag the list even when calling `list_tagof`. Since the tag of the value is implied by the explicitly specified tag, the function is not generic.

Generic lists allow storing both single values and arrays with the matching tag.