Lists in PawnPlus are heterogenous data structures able to contain an arbitrary number of objects of different types and tags. The standard operations are "add", "remove", "get", and "set".

* [Usage](#usage)

### Usage
A new list is created by calling the function `list_new`. New items may be added with `list_add` and `list_add_arr`:

```pawn
new List:l = list_new();
list_add(l, 12);
list_add(l, true);
list_add(l, 1.68);
list_add_arr(l, "abcde");
list_add(l, @("str"));
```
A list is able to store not only both single cells and arrays, but also their tags, which can be retrieved later.
```pawn
assert(list_tagof(l, 0) == (tagof(_:)));
assert(list_tagof(l, 1) == (tagof(bool:)));
assert(list_tagof(l, 2) == (tagof(Float:)));
assert(list_tagof(l, 3) == (tagof(_:)));
assert(list_tagof(l, 4) == (tagof(String:)));
```
To retrieve the actual values stored in the list, you can use `list_get` (or `list_get_arr`). There is also a typesafe equivalent of these functions that checks the tag and fails if it doesn't match:
```pawn
new Float:val;
if(list_get_checked(l, 2, val))
{
    //val is 1.68
}else{
    //the list doesn't contain a Float at that position
}
```
The tag check follows the standard Pawn conventions of tag compatibility. If the variable is untagged, the function succeeds if the tag of the value is weak, and the function fails if the tags are not identical. User-defined conversions are not used, with the only exception of being able to return `GlobalString` as a `String`.

Once you are done with the list, call `list_delete` to deallocate its memory. Note however that the list instance doesn't take any ownership of `String` and `GlobalString` values stored inside. Their lifetime remains the same.