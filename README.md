# Yerts SCCT — Star Citizen Config Tweaks

*This config does not override any keybinds or gameplay configurations in your settings.*

## The Problem

## The Problem

Star Citizen exposes only a handful of video settings in the launcher, but the engine reads **hundreds of hidden variables** at launch — CVars that aren't reachable through any in-game menu. The launcher silently applies its own preset values for many of these, often selecting Very High or Ultra on powerful hardware even when your Graphics slider is set to High. There's no UI to fix this. The only way is to write a `user.cfg` and override them yourself.

Beyond the preset-drift problem, there's a deeper issue: many of these hidden variables are **software-overhead liabilities** that reduce performance linearly on every system — high-end and low-end alike. Post-processing passes, redundant GPU conditionals, always-on volumetric clouds, raymarch step counts, telemetry and profiling hooks — none of these are exposed in the launcher, but they all carry a per-frame cost that compounds as your scene gets busier. We dig into these, find the optimizations CIG never gave you a UI for, disable what hurts and enable what helps.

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

There are various console variables you can view in-game via the console, and there's also a separate set documented in the legacy CryEngine 3 reference material — but neither is fully accurate for Star Citizen. The truth lives in the game files themselves.

Every CVar in this config was sourced by **decompiling the game's `data.p4k` archive** and extracting the hidden `CVarGroups` XML presets — the tier tables the engine uses internally to map Low/Medium/High/Very High/Ultra quality levels to individual CVars. Each extracted line was then researched individually to determine what it actually controls and whether it can be safely enabled, disabled, or optimized on Star Citizen's modern build. Only CVars confirmed whitelisted by the engine and within the official High (tier 3) preset made it into this config.

## FAQ

**Why cap at High instead of Very High?**  
`sys_spec=-1` auto-detect on powerful GPUs (4070 Ti, 4080, 4090) often selects Very High or Ultra silently, even when your in-game slider says High. 19 hard-caps prevent this.

**Will this get wiped by the launcher?**  
No — the file has read-only attributes. Star Citizen reads but doesn't overwrite read-only `user.cfg`.

**Can I tweak it?**  
Yes. Strip read-only (`attrib -R`), edit, re-apply (`attrib +R`). Comments in the file explain every section.

## Version

0.1 — 2026-07-19

## Disclaimer

Yes — some of the values in this config do match what the in-game settings already apply by default. That is intentional. The goal of this config is **consistency across various systems** so that everyone testing it starts from the same baseline, regardless of GPU, driver, or launcher behavior. Future tweaks and benchmarks can then be measured against this known-good High preset without unwanted drift from auto-detected Very High/Ultra values silently contaminating the results.