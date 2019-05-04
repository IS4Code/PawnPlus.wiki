### SAMPGDK
#### All public functions are reported as defined
SAMPGDK seems to hook `amx_FindPublic` to always report success (and returns a negative index) even for nonexistent public functions. Some natives in *PawnPlus* rely on the existence of public functions being reported correctly, and may not work as expected when it is not the case. Notably, `pawn_register_callback` checks if the public function it looks for exists before proceeding to register the handler, but fails on the negative index, resulting in "unhandled C++ exception: vector<T> too long".

### YSI
#### Public function index caching and load order
YSI appears to reorganize the public function table on startup, changing the indices and their associated names. If `pawn_register_callback` is used prior to this, it remembers the initial index value, resulting in a wrong callback being used.