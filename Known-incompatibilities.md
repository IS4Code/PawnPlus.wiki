Since version [1.4.3](/IS4Code/PawnPlus/releases/tag/v1.4.3), the majority of the source of incompatibilities can be disabled by setting environment variables `PAWNPLUS_NO_AMX_HOOKS` (disables asynchronous functions and other AMX-related enhancements) and `PAWNPLUS_NO_FILE_HOOKS` (disables the debug module) to any value other than `0`.

### SAMPGDK
#### All public functions are reported as defined
SAMPGDK hooks `amx_FindPublic` to always report success (and returns a negative index) even for non-existent public functions. Some natives in *PawnPlus* rely on the existence of public functions being reported correctly, and may not work as expected when it is not the case.

*PawnPlus* will produce a warning when such a thing occurs. Use [`pp_public_min_index`](Configuration-natives#pp_public_min_index) or [`pp_use_funcidx`](Configuration-natives#pp_use_funcidx) to deal with the issue.

### YSI
#### Public function index caching and load order
YSI appears to reorganize the public function table on startup, changing the indices and their associated names. If `pawn_register_callback` is used prior to this, it remembers the initial index value, resulting in a wrong callback being used.

### Crashdetect
Versions 4.20 and 4.21 in Crashdetect changed code related to hooking the `fopen` C function, causing crashes in some situations. This can be prevented by disabling the `fopen` hooks by setting `PAWNPLUS_NO_FILE_HOOKS=1`. This issue is reported [here](https://github.com/Zeex/samp-plugin-crashdetect/issues/127).

### Rust SDK
Plugins using [samp-rs](https://github.com/Pycckue-Bnepeg/samp-rs) before 2024 do not interop correctly with dynamic strings or variants in PawnPlus, as the SDK does not respect the AMX API when reading native arguments and thus cannot read any memory outside the AMX range. This issue is reported [here](https://github.com/Pycckue-Bnepeg/samp-rs/issues/22).

### open.mp/pawn-natives
#### subhook-related crash when using native hooks
Native functions in open.mp (and possibly elsewhere) are compiled using stubs that wrap the real native inside. The code from these stubs is sometimes optimized in a certain way (only on Linux) that prevents subhook from interpreting it correctly, which results in an invalid trampoline being generated and subsequent segmentation fault crash from pawn-natives.

As a workaround for this issue, a different hooking mechanism can be used, via [`pp_native_hook_recursive(false)`](Configuration-natives#pp_native_hook_recursive).

### ALS and other Pawn-based callback hooking methods
PawnPlus callback handlers by default run before the script's own functions, so any hooks of public functions based purely on Pawn/AMX code will run after them. For scripts relying on strict order of callback handlers (such as weapon-config or nex-ac), the `handler_after_base` flag can be used when registering a callback handler, which puts the handler's execution after the base callback is called, letting any of the script's own hooks take place first. By default, the base handler's return value is used to determine if subsequent handlers shall be run (0 = unhandled, any other value = handled), which can be changed via the `handler_base_unhandled` flag.