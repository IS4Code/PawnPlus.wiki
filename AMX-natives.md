#### `amx_this`
```pawn
native AMX:amx_this();
```
Returns the pointer to the current AMX machine that executes the script. This can be used to compare known AMX instances, but note that there is no guarantee that the pointer will remain valid for the duration of the server. If an AMX instance is destroyed and another one is created, there is a chance it will acquire the pointer of the old one.

#### `amx_yield`
```pawn
stock amx_yield(val=0)
```
This function terminates the execution of the current script, returning a value from its entry point public function. Compared to `task_yield`, it exists immediately, and the following code will never be executed.

This function must be in Pawn, because it uses `#emit halt 0` which cannot be reproduced from a plugin.

#### `amx_error`
```pawn
native amx_error(amx_err:code, result=0);
```
Causes the AMX machine to exit in an error state.

#### `amx_parallel_begin`
```pawn
native amx_parallel_begin(count=1);
```
If the script is compiled with debugging information (the `BREAK` opcode), this function registers a debug handler that, when called, effectively calls `wait_ticks(1)`, scheduling the execution of the script on the next tick. `count` specifies how many `BREAK` instructions should be processed before pausing the script. This function is used by the `amx_parallel` macro.

#### `amx_parallel_end`
```pawn
native amx_parallel_end();
```
Ends the effect of `amx_parallel_begin`.

### AMX variables

#### `amx_var`
```pawn
native Var:amx_var(&AnyTag:var);
```
Returns a reference to a variable in the script. It can be used in other scripts to access local data.

#### `amx_var_arr`
```pawn
native Var:amx_var_arr(AnyTag:arr[], size=sizeof(arr));
```
Returns a reference to an array variable in the script.

#### `amx_public_var`
```pawn
native Var:amx_public_var(AMX:amx, const name[]);
```
Returns a reference to a public variable in the script.

#### `amx_valid`
```pawn
native bool:amx_valid(Var:var);
```
Returns true if a given variable reference object is valid. However, the variable itself may not be (see `amx_linked` and `amx_inside`).

#### `amx_delete`
```pawn
native bool:amx_delete(Var:var);
```
Deletes a variable reference. Must be used to free the object.

#### `amx_linked`
```pawn
native bool:amx_linked(Var:var);
```
Returns true if the variable reference points to a valid AMX instance.

#### `amx_inside`
```pawn
native bool:amx_inside(Var:var);
```
Returns true if the variable reference points to a valid memory range in an AMX instance (i.e. its value may be changed).

#### `amx_alloc`
```pawn
native Var:amx_alloc(size, bool:zero=true);
```
Allocates space on the AMX heap and returns a variable reference to it. The allocated space will be available for the duration of the current function, but must be freed when no longer.

#### `amx_free`
```pawn
native bool:amx_free(Var:var);
```
Frees the heap memory associated with the variable reference. The variable object will not be deleted.

#### `amx_set`
```pawn
native amx_set(Var:var, AnyTag:value, index=0);
```
Sets the value of a variable at a given index.

#### `amx_get`
```pawn
native amx_get(Var:var, index=0);
```
Returns the value of a variable at a given index.

#### `amx_sizeof`
```pawn
native amx_sizeof(Var:var);
```
Returns the size of a given variable.

#### `amx_my`
```pawn
native bool:amx_my(Var:var);
```
Returns true if the variable reference points to this AMX instance.

#### `amx_to_ref`
```pawn
native bool:amx_to_ref(Var:var, ref[1][]);
```
If the variable reference points to this AMX instance, modifies the indirection table of `ref` to point to the variable. `ref[0]` will be indexable and point directly to the variable.

### Forking

#### `amx_fork`
```pawn
native bool:amx_fork(fork_level:level=fork_machine, &result=0, bool:use_data=true, &amx_err:error=amx_err:0);
```
The default behaviour of this function is to clone the current AMX machine and run the new copy starting from the code that follows the function call. In the forked AMX machine, this function returns true. Once the execution of the script exits, the returned value is passed to `result` and the execution continues from the original call in the original AMX machine, the function returning false. Aside from exiting the standard way, `amx_yield` and `amx_commit` may be used to exit from the code. If the forked code exists via an error, you can use the `error` parameter to obtain the error code.

The lifetime of the new AMX machine is temporary, ending as soon as no code runs in it or there are no references to it. It is possible to extend it by using a threaded block, in which case the execution is restored when a thread is detached, but the machine is not destroyed. This way, a true multithreaded environment can be created with each thread having its own isolated memory. Task-based functions can also be used to extend the lifetime of the fork.

It is possible to use this function without creating a new AMX machine, by setting the `level` parameter to `fork_exec` or `fork_data`. In this case, the state (registers, stack+heap in case of `fork_data`) of the original AMX machine is saved before executing the following code, and restored after that. It may help to work with plugin functions which expect to be notified of a new AMX before using their natives, but it decreases isolation and prevents the features the function has when used in combination with threaded code.

If the caller doesn't intend to use the static data of the script, `use_data` can be set to false. For `fork_machine`, the new AMX machine will not be updated with the latest static data of the original machine (and `amx_commit` will not restore it), or for `fork_data` or less, the function will not attempt to protect the static variables from the effects of the forked code.

Creating a forked block can be done by using the `amx_forked` pseudo-statement. After it, a block of code is expected, which will be entered by calling `amx_fork` using the arguments of the statement. At the end of the block, `amx_fork_end` is called to exit the block. In the block, you can call `amx_yield` to exit it, but using `amx_commit` there is not recommended. Returning from the block will automatically end it as well.

#### `amx_commit`
```pawn
native amx_commit(bool:context=true);
```
This function can be only used from a forked AMX machine. It destroys the fork and copies all its state back to the original AMX machine, provided it is still waiting for its termination. If `context` is false, it will destroy the current context instead of the original one.

#### `amx_fork_end`
```pawn
native amx_fork_end();
```
This function is used automatically by the `amx_forked` statement to end it. If used in a non-forked code, it will only print a warning to the log, unlike `amx_yield`, which will terminate the script.