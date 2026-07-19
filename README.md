# Yerts SCCT — Star Citizen Config Tweaks

High Quality (Tier 3) `user.cfg` for Star Citizen. All CVars capped at CIG's official High preset values so the engine won't silently push your settings past High on powerful hardware.

## Setup

1. Drop `user.cfg` into your Star Citizen LIVE folder:
   ```
   <StarCitizen>\LIVE\user.cfg
   ```
   Example: `E:\Games\Star Citizen\StarCitizen\LIVE\user.cfg`

2. In-game: Settings → Graphics → overall Quality → **High**

That's it.

## What's Inside

- 19 `sys_spec_*` hard-caps force every graphics subsystem to High (tier 3)
- All CVars pinned to CIG's official High tier values from CVarGroups
- Streaming/preload pipeline enabled (`e_PreloadMaterials`, `e_StatObjPreload`, `sys_PakStreamCache`, `sys_preload`, `e_StreamCgf`)
- Post-process effects off, motion blur off, VSync off, FPS uncapped
- 174 active CVars, backed by official Lumberyard CVarGroups tier data

## FAQ

**Why cap at High instead of Very High?**  
`sys_spec=-1` auto-detect on powerful GPUs (4070 Ti, 4080, 4090) often selects Very High or Ultra silently, even when your in-game slider says High. 19 hard-caps prevent this.

**Will this get wiped by the launcher?**  
No — the file has read-only attributes. Star Citizen reads but doesn't overwrite read-only `user.cfg`.

**Can I tweak it?**  
Yes. Strip read-only (`attrib -R`), edit, re-apply (`attrib +R`). Comments in the file explain every section.

## Version

0.1 — 2026-07-19