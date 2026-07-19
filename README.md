# Yerts SCCT — Star Citizen Config Tweaks

## The Problem

Star Citizen exposes only a handful of video settings in the launcher, but the engine reads **hundreds of hidden variables** at launch — CVars that aren't reachable through any in-game menu. The launcher silently applies its own preset values for many of these, often selecting Very High or Ultra on powerful hardware even when your Graphics slider is set to High. There's no UI to fix this. The only way is to write a `user.cfg` and override them yourself.

## What This Does

- **Improves performance** by capping every subsystem at CIG's official High (tier 3) preset
- **Reduces stutters** via the streaming/preload pipeline (`e_PreloadMaterials`, `e_StatObjPreload`, `sys_PakStreamCache`, `sys_preload`, `e_StreamCgf`)
- **Cuts unnecessary post-processing** (motion blur, depth of field, film grain, chromatic aberration, sharpening, lens flares, color grading, vignette)
- **Lowers software overhead** — lessening these effects noticeably improves gameplay smoothness in the map and in Mobiglas, where dropped frames are most visible
- Logs, profiling, and telemetry all disabled
- 174 active CVars, individually traced and cross-checked against CIG's official tier data

## Setup

1. Drop `user.cfg` into your Star Citizen LIVE folder:
   ```
   <StarCitizen>\LIVE\user.cfg
   ```
   Example: `E:\Games\Star Citizen\StarCitizen\LIVE\user.cfg`

2. In-game settings:
   - Settings → Graphics → overall Quality → **High**
   - **Disable** all post-processing: Motion Blur, Film Grain, Chromatic Aberration, Sharpening
   - **Disable** in-game VSync
   - Use **Fullscreen** (not borderless or windowed)

That's it.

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