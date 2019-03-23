  * [Introduction](#introduction)
  * [Operations](#operations)
  * [Lifetime and garbage collection](#lifetime-and-garbage-collection)
  * [Generic iterators](#generic-iterators)

### Introduction
Since 0.8, iterators are normal objects like variants, lists, and maps with their own data and lifetime, resulting in much safer behavior. All iterators share the same set of basic operations which don't depend on the source object, i.e. list iterators and map iterators use the same functions for manipulation.

An iterator points to a single item in a collection, and can be used to access its value, optionally also its key (map iterators). Iterators also support erasing the item they point to, and list iterators can also be used to insert an item in a place where the original item was.

```pawn
new List:l = list_new();
list_add(l, 1);
list_add(l, 2);
list_add(l, 3);
new Iter:i = list_iter(l); // points to the first element
assert iter_get(i) == 1;
iter_move_next(i);
assert iter_get(i) == 2;
iter_erase(i);
assert iter_get(i) == 3 && list_size(l) == 2;
iter_insert(i, 4);
assert list_get(l, 1) == 4 && list_size(l) == 3;
```

### Operations
Iterators support both relative and absolute movement (`iter_move_next`, `iter_move_previous`, `iter_to_first`, `iter_to_last`). In contrast with C++, pointing to the "end" of a collection is usually represented by an iterator being "inside" or "outside" it (`iter_inside`). Inserting an item via an "outside" iterator adds it to the end of the collection. `iter_reset` moves the iterator "outside" the collection.

Iterators also support the equality operation and cloning. Two iterators are equal if the point to the same position in the same collection.

Every iterator has access to its collection, and is notified when the collection is deleted. In this case, the iterator object still exists, but cannot be used to access the collection anymore.
```pawn
new List:l = list_new();
new Iter:i = list_iter(l);
assert iter_valid(i) && iter_linked(i);
list_delete(l);
assert iter_valid(i) && !iter_linked(i);
```

Since modifying a collection in any way may break existing iterators, all iterators are automatically invalidated when a collection is altered (like `iter_reset`, so absolute movement is still possible).
```pawn
new List:l = list_new();
list_add(l, 1);
new Iter:i = list_iter(l);
assert iter_inside(i);
list_add(l, 2);
assert !iter_inside(i);
```

### Lifetime and garbage collection
The lifetime of iterators is handled similarly to strings and variants, since usually they are only used temporarily. When created, an iterator is in the "local object pool" which is cleared automatically and aggressively. If you use `iter_to_global` or assign the iterator to `GlobalIter:`, the iterator is moved to the global object pool where it stays forever, unless deleted (`iter_delete`) or moved back (`iter_to_local`).

If the collection where an iterator points to is deleted, the iterator's lifetime will stay unaffected.

### Generic iterators
Generic lists and maps produce generic iterators which employ compile-time safety measures preventing assigning or retrieving incorrectly tagged values:

```pawn
new List<Float>:l = list_new<Float>();
list_add<Float>(l, 1.0);
list_add<Float>(l, 2.0);
list_add<Float>(l, 3.0);
for_list_of<Float>(i : l)
{
    printf("%f", iter_get<Float>(i));
}
```
