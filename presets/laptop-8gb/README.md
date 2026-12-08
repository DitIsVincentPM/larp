# Preset: 16 GB RAM / 8 GB VRAM NVIDIA laptop

Settings that made larp playable (about 20 fps real, steady, no device-removed crashes) on an
i7-14650HX + RTX 5070 Laptop (8 GB) + 16 GB DDR5, as an Xbox Series S. No game files are in this
repository: you need your own copy of the game.

## Files

| File | Goes to | What it does |
|---|---|---|
| `launch.ps1` | `Larp\bin\launch.ps1` | Starts borderless fullscreen, device-removed data (DRED) on, audio decoder thread at highest priority, fewer preload threads. `LARP_PIPELINE_WAIT_MS` is **off** (see below). |
| `options.ini` | `Larp\options.ini` | `stream_budget = 2500` (streamed textures fit in 8 GB). |
| `settings.ini` | `Larp\data\7952987A\settings.ini` | DLSS balanced + frame generation 2x, Reflex on, textures 1 level down, ray tracing low (sun/local low, distant and moving off), volumetrics and water medium, motion blur off. All of it can be changed live in F10. |
| `larp-shader-heap.nip` | imported once | Raises the NVIDIA shader heap to 1024 MiB for `larp.exe`. |

## Steps

1. Install larp (FULL zip), run `configure.cmd`, copy the three files above into place.
2. **NVIDIA shader heap (stops `exit -2005270523` / `0x887A0005` after 10–30 min).** First try
   `bin\larp.exe nv-profile --mb 1024` from an Administrator PowerShell. If that fails with
   `NvAPI_DRS_SetSetting failed (-137)`, use [NVIDIA Profile Inspector](https://github.com/Orbmu2k/nvidiaProfileInspector):
   run it as administrator with this file as its argument (`nvidiaProfileInspector.exe larp-shader-heap.nip`)
   and accept the import. Check with `bin\larp.exe nv-profile`: it should say `1024 MiB`.
3. **Windows / laptop, worth checking (these held this laptop at half speed):**
   - Processor turbo: `powercfg /qh SCHEME_CURRENT SUB_PROCESSOR PERFBOOSTMODE` should not say `0x0` for AC.
     Turn it on with `powercfg /setacvalueindex SCHEME_CURRENT SUB_PROCESSOR PERFBOOSTMODE 2` then
     `powercfg /setactive SCHEME_CURRENT`.
   - Laptop vendor tool (MSI Center etc.): performance mode, charger plugged in, GPU switch on
     Discrete if the laptop has one (reboot).
4. Start with `series-s.cmd`. Don't Alt-Tab while playing: on 8 GB the desktop takes video memory
   and the game slows down; Alt+Enter twice brings it back.

## Known issues

- **Black/bronze skin and dark lighting** with `LARP_PIPELINE_WAIT_MS` set on builds before v1.1.6
  (upstream issue #335). Left off in this `launch.ps1`; on v1.1.6+ it is safe to turn back on.
- The real frame rate is limited by the CPU (the title's own work), not the GPU: graphics settings
  barely change it; frame generation makes it look smoother.

## Source change on this branch

`crates/larp-gpu/src/rt.rs`: `LARP_RT=0` runs the ray-tracing passes against an empty scene (every
ray misses, no BLAS/TLAS or positions pool on the card) instead of dropping them. Unset, behaviour
is unchanged. Outside it looks right and frees VRAM; indoors global illumination sees the sky, so
rooms come out white and hazy. Kept as an option, not used by this preset.
