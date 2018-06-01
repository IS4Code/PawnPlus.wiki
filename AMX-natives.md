```pawn
native AMX:amx_this();
```
Returns the pointer to the current AMX machine that executes the script. Useful in hook handlers to determine the original calling script.

```pawn
native Var:amx_var(&AnyTag:var);
```
Returns a reference to a variable in the script. It can be used in other scripts to access local data.

```pawn
native Var:amx_var_arr(AnyTag:arr[], size=sizeof(arr));
```
Returns a reference to an array variable in the script.

```pawn
native bool:amx_valid(Var:var);
```
Returns true if a given variable reference is valid, i.e. the target AMX machine exists and the variable reference is not deleted.

```pawn
native bool:amx_delete(Var:var);
```
Deletes a variable reference. Must be used to free the object.

```pawn
native amx_set(Var:var, AnyTag:value, index=0);
```
Sets the value of a variable at a given index.

```pawn
native amx_get(Var:var, index=0);
```
Returns the value of a variable at a given index.

```pawn
native amx_sizeof(Var:var);
```
Returns the size of a given variable.

```pawn
native bool:amx_fork(&result=0);
```
Clones the current AMX machine and runs the new copy starting from the code that follows the function call. In the forked AMX machine, this function returns true. Once the execution of the script exits, the returned value is passed to `result` and the execution continues from the original call in the original AMX machine, the function returning false. Aside from exiting the standard way, `amx_yield` and `amx_commit` may be used to exit from the code.

The lifetime of the new AMX machine is temporary, ending as soon as no code runs in it. It is possible to extend it by using a threaded block, in which case the execution is restored when a thread is detached, but the machine is not destroyed. This way, a true multithreaded environment can be created with each thread having its own isolated memory.

Any other function that pauses the execution of the code other than `thread_detach` doesn't prolong the lifetime of the AMX machine. Awaiting a task is not possible in the fork, but `task_yield` is usable.

```pawn
native amx_commit();
```
This function can be only used from a forked AMX machine. It destroys the fork and copies all its data back to the original AMX machine, provided it is still waiting for its termination.

```pawn
native amx_yield(val=0);
```
This function terminates the execution of the current script, returning a value from its entry point public function. Compared to `task_yield`, it exists immediately, and the following code will never be executed.

This function is actually implemented in Pawn, because it uses `#emit halt 0` which cannot be reproduced from a plugin.