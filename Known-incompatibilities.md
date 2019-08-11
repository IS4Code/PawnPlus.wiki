### SAMPGDK
#### All public functions are reported as defined
SAMPGDK hooks `amx_FindPublic` to always report success (and returns a negative index) even for nonexistent public functions. Some natives in *PawnPlus* rely on the existence of public functions being reported correctly, and may not work as expected when it is not the case.

*PawnPlus* will produce a warning when such a thing occurs. Use [`pp_public_min_index`](Configuration-natives#pp_public_min_index) or [`pp_use_funcidx`](Configuration-natives#pp_use_funcidx) to deal with the issue.

### YSI
#### Public function index caching and load order
YSI appears to reorganize the public function table on startup, changing the indices and their associated names. If `pawn_register_callback` is used prior to this, it remembers the initial index value, resulting in a wrong callback being used.