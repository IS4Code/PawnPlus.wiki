### Construction and destruction

#### `native bool:iter_valid(IterTag:iter);`
Returns true if the iterator points to a valid object.

#### `native GlobalIter:iter_to_global(IterTag:iter);`
Moves an iterator to the global pool.

#### `native Iter:iter_to_local(IterTag:iter);`
Moves an iterator to the local pool.

#### `native bool:iter_delete(IterTag:iter);`
Deletes an iterator.

#### `native bool:iter_linked(IterTag:iter);`
Returns true if the iterator points to an existing collection.

#### `native bool:iter_inside(IterTag:iter);`
Returns true if the iterator points to a valid element in a collection.

#### `native Iter:iter_clone(IterTag:iter);`
Clones the iterator. The clone will point to the same element in the same collection, but will be independent on the source.

### Properties

#### `native Iter:iter_erase(IterTag:iter);`
Removes the element the iterator points to from the collection. The iterator will point to the element following the removed one.

#### `native Iter:iter_reset(IterTag:iter);`
Resets the iterator, making it point to no element.

#### `native Iter:iter_move_next(IterTag:iter);`
Moves the iterator to the next element in the collection.

#### `native Iter:iter_move_previous(IterTag:iter);`
Moves the iterator to the previous element in the collection.

#### `native Iter:iter_to_first(IterTag:iter);`
Moves the iterator to the first element in the collection.

#### `native Iter:iter_to_last(IterTag:iter);`
Moves the iterator to the last element in the collection.

#### `native bool:iter_eq(IterTag:iter1, IterTag:iter2);`
Returns true if the two iterators point to the same element in the same collection.

#### `native iter_get_*(IterTag:iter, ...);`
```pawn
native iter_get(IterTag:iter, offset=0);
native iter_get_arr(IterTag:iter, AnyTag:value[], size=sizeof(value));
native Variant:iter_get_var(IterTag:iter);
native bool:iter_get_safe(IterTag:iter, &AnyTag:value, offset=0, TagTag:tag_id=tagof(value));
native iter_get_arr_safe(IterTag:iter, AnyTag:value[], size=sizeof(value), TagTag:tag_id=tagof(value));
```
Returns the value of the element this iterator points to. This function works both for lists and maps (where it accesses the value). `iter_get_value_*` should be used for maps, but it uses the same function.

#### `native bool:iter_set_*(IterTag:iter, ...);`
```pawn
native bool:iter_set(IterTag:iter, AnyTag:value, TagTag:tag_id=tagof(value));
native bool:iter_set_arr(IterTag:iter, const AnyTag:value[], size=sizeof(value), TagTag:tag_id=tagof(value));
native bool:iter_set_str(IterTag:iter, const value[]);
native bool:iter_set_var(IterTag:iter, ConstVariantTag:value);
native bool:iter_set_cell(IterTag:iter, offset, AnyTag:value);
native bool:iter_set_cell_safe(IterTag:iter, offset, AnyTag:value, TagTag:tag_id=tagof(value));
```
Sets the value of the element this iterator points to. This function works both for lists and maps (where it accesses the value). `iter_set_value_*` should be used for maps, but it uses the same function.

#### `native bool:iter_insert_*(IterTag:iter, ...);`
```pawn
native bool:iter_insert(IterTag:iter, AnyTag:value, TagTag:tag_id=tagof(value));
native bool:iter_insert_arr(IterTag:iter, const AnyTag:value[], size=sizeof(value), TagTag:tag_id=tagof(value));
native bool:iter_insert_str(IterTag:iter, const value[]);
native bool:iter_insert_var(IterTag:iter, ConstVariantTag:value);
```
Inserts a new element into the collection in the place of the one the iterator points to. The old element is moved to the next position.

#### `native iter_get_*(IterTag:iter, ...);`
```pawn
native iter_get_key(IterTag:iter, offset=0);
native iter_get_key_arr(IterTag:iter, AnyTag:value[], size=sizeof(value));
native Variant:iter_get_key_var(IterTag:iter);
native bool:iter_get_key_safe(IterTag:iter, &AnyTag:value, offset=0, TagTag:tag_id=tagof(value));
native iter_get_key_arr_safe(IterTag:iter, AnyTag:value[], size=sizeof(value), TagTag:tag_id=tagof(value));
```
If the iterator points to a map-like collection, returns the key of the record it points to.
