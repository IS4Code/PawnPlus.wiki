```pawn
native thread_detach(sync_flags:flags);
```
Detaches the execution of the code from the main thread, executing it in a new thread on the next tick. `flags` may specify how outer synchronisation happens in the new thread.

```pawn
native thread_attach();
```
Attachs the execution back to the main thread.

The two functions above are wrapped in the `threaded` pseudo-statement which calls them automatically when appropriate.

```pawn
native thread_sync();
```
If the thread was created with `sync_explicit`, callbacks to the code are delayed after the thread ends. Calling this function executes them immediately.

```pawn
native thread_sleep(ms);
```
Pauses the thread for the specified number of milliseconds. Works in the main thread too (will pause the server).

```pawn
native thread_id(id[], size=sizeof id);
```
Returns the identifier of the current thread, usually numeric.

```pawn
native String:thread_id_s();
```
The same as above, but using a dynamic string.