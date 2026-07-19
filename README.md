# Yerts SCCT — Star Citizen Config Tweaks

High Quality (Tier 3) `user.cfg` for Star Citizen. Improves performance, reduces stutters, cuts unnecessary post-processing, and lowers software overhead. All CVars capped at CIG's official High preset values so the engine won't silently push your settings past High on powerful hardware.

## Setup

1. Drop `user.cfg` into your Star Citizen LIVE folder:
   ```
   <StarCitizen>\LIVE\user.cfg
   ```
   Example: `E:\Games\Star Citizen\StarCitizen\LIVE\user.cfg`

2. In-game settings:
   - Settings  Graphics  overall Quality  **High**
   - **Disable** all post-processing: Motion Blur, Film Grain, Chromatic Aberration, Sharpening
   - **Disable** in-game VSync
   - Use **Fullscreen** (not borderless or windowed)

That's it.

## What's Inside

**Performance & smoothness:**
- 19 `sys_spec_*` hard-caps force every graphics subsystem to High (tier 3) — prevents the engine from silently selecting Very High/Ultra behind your back
- Streaming/preload pipeline enabled (`e_PreloadMaterials`, `e_StatObjPreload`, `sys_PakStreamCache`, `sys_preload`, `e_StreamCgf`) — reduces runtime asset streaming stutter
- `e_occlusionlazyhideframes`, `r_shadowmaskstencilprepass`, `e_StatObjMerge`, `e_DynamicLightsMaxCount=32` — lower CPU draw-call overhead
- `r_ConditionalRendering=2`, `r_CloudsUpdateAlways=0` — skip unnecessary GPU passes

**Unnecessary post-processing removed:**
- Motion blur, depth of field, film grain, chromatic aberration, lens flares, color grading, vignette — all off
- `r_Sharpening=0` — no sharpening filter overhead
- `r_HDRBloomRatio=0.15` — minimal bloom (prevents over-brightness while keeping glow)

**System overhead minimized:**
- All logging disabled (`r_Log=0`, `r_ProfileGPU=0`, `r_gpumarkers=0`, `r_DisplayInfo=0`)
- `sys_cigprofile_json_enable_logging=0` + `sys_rad3_enable_logging=0` — CIG profiling and RAD telemetry off
- 174 active CVars, individually traced and cross-checked against CIG's official tier data

## How This Was Built

Every CVar was sourced by decompiling the game's `data.p4k` archive and extracting CIG's official `CVarGroups` presets — the hidden tier tables the engine uses to map Low/Medium/High/Very High/Ultra quality levels to individual CVars. Each line was cross-checked against its tier group to confirm it stays within the High (tier 3) boundary and is whitelisted by the engine.

## FAQ

**Why cap at High instead of Very High?**  
`sys_spec=-1` auto-detect on powerful GPUs (4070 Ti, 4080, 4090) often selects Very High or Ultra silently, even when your in-game slider says High. 19 hard-caps prevent this.

**Will this get wiped by the launcher?**  
No — the file has read-only attributes. Star Citizen reads but doesn't overwrite read-only `user.cfg`.

**Can I tweak it?**  
Yes. Strip read-only (`attrib -R`), edit, re-apply (`attrib +R`). Comments in the file explain every section.

## Version

0.1 — 2026-07-19