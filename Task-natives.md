#### `native wait_ticks(ticks);`
Performs a non-blocking wait for the specified number of server ticks. If `ticks` is zero, returns immediately. If `ticks` is negative, waits forever.

#### `native wait_ms(interval);`
Performs a non-blocking wait for the specified number of milliseconds. If `interval` is zero, returns immediately. If `interval` is negative, waits forever.

#### `native Task:task_new();`
Creates a new non-finished task and returns its ID.

#### `native bool:task_delete(Task:task);`
Deletes a task. Tasks are automatically deleted when they are completed, unless `task_keep` is used.

#### `native bool:task_valid(Task:task);`
Returns true if a given task is valid.

#### `native Task:task_keep(Task:task, bool:keep=true);`
If `keep` is true, extends the lifetime of a task beyond its completion. Such a task must be deleted manually using `task_delete`. Passing false restored the original behaviour.

#### `native task_set_result(Task:task, AnyTag:result);`
Sets the result of a task. This sequentially resumes all paused code that waits for the task. If `task_keep` has not been use to extend the lifetime of the task, the task will be deleted at the end of the call, if it has not been reset (via `task_reset`).

#### `native task_get_result(Task:task);`
Returns the result of a task as an untagged value. If the task ended with an error, it is raised instead.

#### `native task_set_error(Task:task, amx_err:error);`
Sets the state of the task as faulted with the AMX error code. This resumes all code waiting for this task in a manner similar to `task_set_result`.

#### `native amx_err:task_get_error(Task:task);`
If the task is in the faulted state, returns the error.

#### `native bool:task_completed(Task:task);`
Returns true if the task has completed in a non-error state.

#### `native bool:task_faulted(Task:task);`
Returns true if the task has completed in an error state.

#### `native task_state:task_state(Task:task);`
Returns the state of completion of the task (`task_state_default`, `task_state_completed`, `task_state_faulted`).

#### `native task_reset(Task:task);`
Restores a task to its initial state (i.e. not completed).

#### `native Task:task_ticks(ticks);`
Creates a new task that will be completed after the specified number of ticks passes. If `ticks` is 0, the task is created as completed, or it is never completed if `ticks` is negative.

#### `native Task:task_ms(interval);`
Creates a new task that will be completed after the specified number of milliseconds passes. If `interval` is 0, the task is created as completed, or it is never completed if `interval` is negative.

#### `native Task:task_any(Task:...);`
Combines a number of other tasks into a single one which is completed when any of the tasks is completed. The first task that was completed is the result of the created task. Since its lifetime is extended, you must delete the resulting task manually.

#### `native Task:task_all(Task:...);`
Combines a number of other tasks into a single one which is completed when all of the tasks are completed. The last task that was completed is the result of the created task. Since its lifetime is extended, you must delete the resulting task manually.

#### `native task_state:task_wait(Task:task);`
Performs a non-blocking waiting for the completion of the specified task. When the task is completed (or faulted), the function returns the state and the execution of the code is resumed.

#### `stock task_await(Task:task)`
Calls `task_wait(task)`, and returns the result of the task after it is completed, or raises an AMX error if the task has faulted. Aliased as `await` if `PP_NO_ALIASES` is not defined.

#### `native task_yield(AnyTag:value);`
Sets the result of the immediate containing public function after the execution is paused. Aliased as `yield` if `PP_NO_ALIASES` is not defined.

If the current context is bound to a task (via `task_bind`), the task is set to completed.

#### `native bool:task_bind(Task:task, const function[], const format[], AnyTag:...);`
Calls the specified public function (with the passed arguments) and binds it to the provided task. When the public function logically ends, the task is set to completed (like when calling `task_set_result`). If the function ends with an AMX error, the task faults. The function may call `task_yield` to set the result of the bound task before its end.

Note that by default, tasks are collected right after they are set to completed (see `task_set_result`). This means that if the inner function ends without pausing the execution (`task_bind` returns after that in this case), the task will be immediately set to completed but likely without any continuations, so the result will be discarded when the task gets deleted.

The best way to get around this is to call `task_keep` and `task_delete` to manually control the lifetime of the task.

#### `native task_config(task_restore:heap=task_restore_full, task_restore:stack=task_restore_full);`
Configures how the state of the AMX machine is stored when the code is paused to await a task. Possible values are `task_restore_none` (do not store the memory section), `task_restore_frame` (store only the memory associated with the stack frame), `task_restore_context` (store only the memory in the current context), or `task_restore_full` (store everything).