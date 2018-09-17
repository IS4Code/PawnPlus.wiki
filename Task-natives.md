```pawn
native wait_ticks(ticks);
```
Performs a non-blocking wait for the specified number of server ticks. If `ticks` is zero, returns immediately. If `ticks` is negative, waits forever.

```pawn
native wait_ms(interval);
```
Performs a non-blocking wait for the specified number of milliseconds. If `interval` is zero, returns immediately. If `interval` is negative, waits forever.

```pawn
native Task:task_new();
```
Creates a new non-finished task and returns its ID.

```pawn
native bool:task_delete(Task:task);
```
Deletes a task. Tasks are automatically deleted when they are completed, unless `task_keep` is used.

```pawn
native bool:task_valid(Task:task);
```
Returns true if a given task is valid.

```pawn
native Task:task_keep(Task:task, bool:keep=true);
```
If `keep` is true, extends the lifetime of a task beyond its completion. Such a task must be deleted manually using `task_delete`. Passing false restored the original behaviour.

```pawn
native task_set_result(Task:task, AnyTag:result);
```
Sets the result of a task. This sequentially resumes all paused code that waits for the task. If `task_keep` has not been use to extend the lifetime of the task, the task will be deleted at the end of the call, if it has not been reset (via `task_reset`).

```pawn
native task_get_result(Task:task);
```
Returns the result of a task as an untagged value.

```pawn
native task_reset(Task:task);
```
Restores a task to its initial state (i.e. not completed).

```pawn
native Task:task_ticks(ticks);
```
Creates a new task that will be completed after the specified number of ticks passes. If `ticks` is 0, the task is created as completed, or it is never completed if `ticks` is negative.

```pawn
native Task:task_ms(interval);
```
Creates a new task that will be completed after the specified number of milliseconds passes. If `interval` is 0, the task is created as completed, or it is never completed if `interval` is negative.

```pawn
native Task:task_any(Task:...);
```
Combines a number of other tasks into a single one which is completed when any of the tasks is completed. The first task that was completed is the result of the created task. Since its lifetime is extended, you must delete the resulting task manually.

```pawn
native Task:task_all(Task:...);
```
Combines a number of other tasks into a single one which is completed when all of the tasks are completed. The last task that was completed is the result of the created task. Since its lifetime is extended, you must delete the resulting task manually.

```pawn
native task_await(Task:task);
```
Performs a non-blocking waiting for the completion of the specified task. Returns the result of the task after it is completed. Aliased as `await` if `PP_NO_ALIASES` is not defined.

```pawn
native task_yield(AnyTag:value);
```
Sets the result of the immediate containing public function after the execution is paused. Aliased as `yield` if `PP_NO_ALIASES` is not defined.