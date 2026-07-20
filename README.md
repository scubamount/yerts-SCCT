<p align="center">
  <a href="https://github.com/scubamount/yerts-SCCT/releases/latest"><img src="https://img.shields.io/github/v/release/scubamount/yerts-SCCT?color=76b900&label=latest%20release" alt="Latest Release"></a>
  <a href="https://github.com/scubamount/yerts-SCCT/releases"><img src="https://img.shields.io/github/downloads/scubamount/yerts-SCCT/total?color=blue&label=downloads" alt="Downloads"></a>
  <a href="https://github.com/scubamount/yerts-SCCT/stargazers"><img src="https://img.shields.io/github/stars/scubamount/yerts-SCCT?style=social" alt="Stars"></a>
  <img src="https://img.shields.io/badge/game-Star%20Citizen-1B1C1D" alt="Star Citizen">
  <img src="https://img.shields.io/badge/preset-High%20(tier%203)-2297E3" alt="High preset">
  <img src="https://img.shields.io/badge/CVars-177%20active-orange" alt="177 CVars">
</p>

<p align="center">
  <a href="#the-problem">The&nbsp;Problem</a> &middot;
  <a href="#what-this-does">What&nbsp;It&nbsp;Does</a> &middot;
  <a href="#setup">Setup</a> &middot;
  <a href="#verifying-it-worked">Verifying&nbsp;It&nbsp;Worked</a> &middot;
  <a href="#how-this-was-built">How&nbsp;This&nbsp;Was&nbsp;Built</a> &middot;
  <a href="#faq">FAQ</a> &middot;
  <a href="#troubleshooting">Troubleshooting</a>
</p>

---

# Yerts SCCT — Star Citizen Config Tweaks

*This config does not override any keybinds or gameplay configurations in your settings.*

## The Problem

Star Citizen exposes only a handful of video settings in the launcher, but the engine reads **hundreds of hidden variables** at launch — CVars that aren't reachable through any in-game menu. The launcher silently applies its own preset values for many of these, often selecting Very High or Ultra on powerful hardware even when your Graphics slider is set to High. There's no UI to fix this. The only way is to write a `user.cfg` and override them yourself.

Beyond the preset-drift problem, there's a deeper issue: many of these hidden variables are **software-overhead liabilities** that reduce performance linearly on every system — high-end and low-end alike. Post-processing passes, redundant GPU conditionals, always-on volumetric clouds, raymarch step counts, telemetry and profiling hooks — none of these are exposed in the launcher, but they all carry a per-frame cost that compounds as your scene gets busier. We dig into these, find the optimizations CIG never gave you a UI for, disable what hurts and enable what helps.

## What It Does

| Area | What this config does |
|---|---|
| **Performance** | Caps every subsystem at CIG's official High (tier 3) preset — prevents the engine from silently selecting Very High/Ultra behind your back |
| **Stutters** | Streaming/preload pipeline enabled (`e_PreloadMaterials`, `e_StatObjPreload`, `sys_PakStreamCache`, `sys_preload`, `e_StreamCgf`) — reduces runtime asset streaming stutter |
| **Post-processing removed** | Motion blur, depth of field, film grain, chromatic aberration, sharpening, lens flares, color grading, vignette — all off |
| **Software overhead lowered** | Lessening these effects noticeably improves gameplay smoothness in the map and in Mobiglas, where dropped frames are most visible |
| **CPU draw-call overhead** | `e_occlusionlazyhideframes`, `r_shadowmaskstencilprepass`, `e_StatObjMerge`, `e_DynamicLightsMaxCount=32` — fewer draw calls per frame |
| **Unnecessary GPU passes** | `r_ConditionalRendering=2`, `r_CloudsUpdateAlways=0` — skip work that doesn't contribute to the final image |
| **Telemetry / profiling** | All logging disabled (`r_Log=0`, `r_ProfileGPU=0`, `r_gpumarkers=0`, `r_DisplayInfo=0`), CIG profiling and RAD telemetry off |
| **Tier hard-caps** | 19 `sys_spec_*` entries force every graphics subsystem to High — prevents auto-detect from drifting on powerful hardware |

**177 active CVars** — individually traced and cross-checked against CIG's official tier data.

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

## Verifying It Worked

The engine secretly vetoes CVars that aren't on its whitelist — and you can't tell from the UI which ones got through. There are two real tests:

### Test 1 — Check the Game.log for rejections

After booting the game, open the latest log in your LIVE folder:
```
<StarCitizen>\LIVE\logbackups\Game Build(...).log
```
Search for `IGNORING`. Every line is a CVar you set that the engine silently rejected:

```
[CVARS]: [CHANGED] ... variable [r.PlanetTerrain.VirtualTexture.XXX] is marked [Not Whitelisted] ... IGNORING
```

Any CVar that does **not** appear was accepted at cfg load.

### Test 2 — Check the runtime value in-game

Open the in-game console (default: `` ` `` key) and type just the CVar name with no value:
```
r_MotionBlur
```
The console prints the **current runtime value**. If it shows what you wrote in `user.cfg`, your setting held. If it shows a different value, the engine accepted the cfg value at load but something downstream overwrote it (launcher preset, profile sync, in-game menu, etc.).

A handful of anchor CVars worth sanity-checking:
```
r_MotionBlur
r_VSync
e_PreloadMaterials
sys_PakStreamCache
e_ObjQuality
r_FogTracingTexHeight
r_PlanetVolumetricCloudsNumRaymarchSteps
e_ObjShadowCastSpec
q_ShaderGeneral
sys_spec_PostProcessing
```

If those print the values you wrote, the cfg is fully applied.

> **Note on whitelist vs. console**: A CVar can be marked `[Not Whitelisted]` for `user.cfg` loading *and still be settable from the in-game console*. The whitelist only governs file loading — the console bypasses it (with its own permission model). So `pl_ground.debugDivergence=0` works when typed in the console but gets rejected if put in `user.cfg`. There's no workaround short of CIG adding it to the whitelist.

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

**Why is some CVar I want marked `[Not Whitelisted]` in the Game.log?**  
CIG gates which CVars `user.cfg` is allowed to set. The in-game console bypasses this gate (with its own permission model), so the same CVar may work as a console command but still be rejected from the cfg. Nothing you can do about it short of CIG adding it to the whitelist — best you can do is document it in a commented-out line.

## Troubleshooting

| Symptom | Fix |
|---|---|
| **Game doesn't show improvements after install** | Verify the cfg is in `<StarCitizen>\LIVE\user.cfg` (not `PTU\` or `EPTU\`), not in read-only mode accidentally left off, and that you restarted the game after copying |
| **`Game.log` shows many `IGNORING` entries** | Normal — the engine also rejects CVars from CIG's own preset application. Only worry about entries for CVars you actually put in `user.cfg` |
| **Settings drift back to Very High after a play session** | The in-game Graphics menu was changed; the cfg is overwritten by menu changes when you click Apply. Re-copy the cfg or strip read-only to edit, then re-apply `attrib +R` |
| **Frame time is worse, not better** | Some CVars interact (e.g. `r_TexturesStreamingResidencyEnabled` requires enough VRAM). Drop `r_TexturesStreamingResidencyTime` to 15 or disable residency if you're under 12 GB VRAM |
| **`pl_ground.debugDivergence` appears as IGNORING in log** | Expected — that CVar is not whitelisted for `user.cfg` loading. Only works via in-game console. Leave it as a commented-out `#` line in the cfg |
| **Config disappears after RSI Launcher repair** | The launcher may wipe `user.cfg` on repair. Re-copy from this repo's release and re-apply `attrib +R` |

## Version

0.2 — 2026-07-19

## Disclaimer

Yes — some of the values in this config do match what the in-game settings already apply by default. That is intentional. The goal of this config is **consistency across various systems** so that everyone testing it starts from the same baseline, regardless of GPU, driver, or launcher behavior. Future tweaks and benchmarks can then be measured against this known-good High preset without unwanted drift from auto-detected Very High/Ultra values silently contaminating the results.

---

<p align="center">
  <a href="https://star-history.com/#scubamount/yerts-SCCT&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=scubamount/yerts-SCCT&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=scubamount/yerts-SCCT&type=Date" />
      <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=scubamount/yerts-SCCT&type=Date" width="80%" />
    </picture>
  </a>
</p>

---

Built and maintained by scubamount. Not affiliated with Cloud Imperium Games. Star Citizen is a trademark of Cloud Imperium Rights LLC.