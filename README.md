# HD2 Native Physics

[Download the latest release](https://github.com/CChusky/hd2-native-physics-releases/releases/latest) · [中文说明](README.zh-CN.md)

HD2 Bone Physics supports **Blender 4.x and 5.x in one ZIP**. Build and tune native
Helldivers 2 `Jiggle` chains, preview motion, diagnose jumps, and write custom bones
and a compact physics state machine to an HD2SDK-CommunityEdition ActivePatch.

- **Free for personal use.** Publishing your own HD2 mods made with the add-on is explicitly
  allowed and needs no permission.
- **No sponsorship required.** Download links and licence are below.
- Source code lives in a private repository; this repository is the official product page and
  release centre.

![The add-on panel](screenshots/panel.png)

## What it does

- **Native pipeline** — author and preview the decompiled HD2 full-chain solver: `Weight`
  (radius), `Param 3` (damping), `Param 4` (restoration), `Param 5` (limit angle), `Param 6`
  (external field), `Mode 0..3`, `RagdollKey`.
- **Diagnostics** — frame-by-frame trajectory recording, jump detection, limit-hit statistics,
  clipping trial with deflection suggestions that keep the original swing amplitude.
- **Export** — custom bones and a compact physics state machine into an SDKCE ActivePatch, with
  mesh/UV/material handling and lean activation lists per part.
- **Bilingual UI** — English and 简体中文 from one build, following Blender's interface language.
- **Tutorials** — a 16-page handbook and a 4 min 42 s walkthrough in each language.

## Screenshots

| | |
| --- | --- |
| ![Two straps on one rail](screenshots/scene-01.png) | ![Chain tuning](screenshots/scene-02.png) |
| ![Diagnostics](screenshots/scene-03.png) | ![Panel](screenshots/panel.png) |

## In-game results

Characters whose physics was authored with this add-on, captured in-game by the author.

| | |
| --- | --- |
| ![Character screen](screenshots/game-01.jpg) | ![Wolf character](screenshots/game-02.jpg) |
| ![Dragon on the street](screenshots/game-03.jpg) | ![Dragon by the car](screenshots/game-04.jpg) |

[`gameplay.mp4`](gameplay.mp4) — 37 seconds of in-game footage.

## Demo

[`trailer.mp4`](trailer.mp4) — 60 seconds, English UI and captions. Full walkthroughs ship with
the private project.

## Tutorials

- Handbooks: [English](https://github.com/CChusky/hd2-native-physics-releases/releases/download/v0.4.0/HD2_Handbook_EN.pdf) · [中文](https://github.com/CChusky/hd2-native-physics-releases/releases/download/v0.4.0/HD2_Handbook_ZH.pdf)
- Full bundles: [English v0.4.0](https://github.com/CChusky/hd2-native-physics-releases/releases/download/v0.4.0/HD2_Tutorial_EN_v0.4.0.zip) · [中文 v0.4.0](https://github.com/CChusky/hd2-native-physics-releases/releases/download/v0.4.0/HD2_Tutorial_ZH_v0.4.0.zip)

Each bundle has the 16-page handbook (PDF + offline HTML), the 4 min 42 s voiced walkthrough, and two practice scenes. The scenes are the same model at two stages: the starter has 4 physics bones, the finished one has 8 and is used on page 14 of the handbook. The add-on itself is not inside the tutorial bundles — download it above. Tutorials were recorded against the 0.3.0 interface; the 0.4.0 add-on has no behavioural change.

## Download

Select the **hd2_native_physics** ZIP under Assets on the [latest release](https://github.com/CChusky/hd2-native-physics-releases/releases/latest). Leave the ZIP compressed.

The release page shows the Personal Use License; downloading a build means you accept it.

## Saving physics after editing an animation

[0.4.14](https://github.com/CChusky/hd2-native-physics-releases/releases/tag/v0.4.14) · After saving an animation in SDKCE, select the meshes again, run **Check Parts and Read State**, then save physics. Keep the original archive loaded. When the exported skeleton keeps the original bones in order and adds more at the end, the add-on preserves the original BlendMask weights and gives new bones zero weight.

If SDKCE saves a clip against the rig's shorter bone table, the add-on verifies the archive references, bone names, hashes and order before adding missing initial transforms. It keeps the saved keyframes and leaves clips that already match the target unchanged. If the mapping cannot be verified, the write stops. The related errors and review text now follow Blender's interface language.

## Checking parts after saving Units in SDKCE

In [0.4.13](https://github.com/CChusky/hd2-native-physics-releases/releases/tag/v0.4.13), reselect your meshes after **Save Units**, then click **Check Parts and Read State**. With an independent skeleton, rows marked **[SDK]** use saved bindings and current Blender weights. Lean activation follows mesh attachment parents while checking skinning references directly. Unresolved dependencies keep the full list.

Units missing from the patch, existing skeleton or state machine references, ID swaps, Auto Fill LOD and template editing still use a full check. Shift-click to force a full review. Writing rebuilds the meshes and checks the final activation list before updating the patch.

## Install

1. Open **Edit → Preferences → Add-ons**. Select **Install…** in Blender 4.0–4.1 or **Install from Disk…** from the drop-down menu in 4.2 and newer. Pick the add-on ZIP.
2. Enable **HD2 Bone Physics**.
3. Open the 3D viewport sidebar (N) and switch to the **HD2 Physics** tab.

With 0.4.5, re-export affected skinned meshes from the original scene to correct stretching around moving bones. Existing patches stay unchanged until re-exported. The export and installer checks for this update ran in Blender 4.3.0 with SDKCE 3.12.1.

Version 0.4.4 was tested on Windows x64 with Blender 4.0.2, 4.1.1, 4.2.0, 4.3.0, 4.4.3, 4.5.0, 5.0.0, 5.1.0, 5.2.0 and 5.3.0.

Preview works independently. Patch read/write requires HD2SDK-CommunityEdition. For SDKCE 3.12.1 we recommend **Blender 4.5 LTS or 5.2**. That SDK hides its own controls on 5.3 and warns about slower performance on 5.1.

## Changes in 0.4.6–0.4.10

**0.4.10 includes all changes since 0.4.5.** Install the latest ZIP once and restart Blender. Existing rigs keep their settings until you apply an edit.

- **0.4.10 · Edit Mode crash.** Fixed a Blender crash when you moved a bone during physics playback and pressed Tab to leave Edit Mode. Preview now reads the current rig and rebuilds its cached rest transforms after an edit. The native solver and gravity settings are unchanged.
- **0.4.9 · Live limit guides.** Show Limit Range stays on during playback. Use Selected Bones Only to isolate the chain you are tuning. The old Hide During Playback option no longer overrides the display switch.
- **0.4.8 · Natural Sag.** Choose Light, Medium or Strong to orient selected physics bones using mesh weights and their position in the chain. Start with Medium to preview settling and swing. Applying Point Local +X Down afterwards replaces that orientation.
- **0.4.7 · Pivot protection.** Direction edits preserve parent links and child pivots. If a connected child would move, the tool clears Connected while retaining its parent. It also clears leftover preview rotations before applying the edit.
- **0.4.6 · Bone direction tools.** Aim the local +X axes of selected physics bones toward world −Z in one action. The panel separates batch edits, single-bone adjustments and chain reshaping.

## Updates

With 0.4.3 or newer, use **Check for updates** in the sidebar, install from the banner and restart Blender. Older builds need one manual installation. Blender 4.0–4.1 support manual checks only. On 4.2 and newer, enable **Allow Online Access** for checks. Add-on preferences let you disable startup checks or opt into automatic installation.

Chinese Blender locales try gh-proxy.com first. Other locales try GitHub first. If the first route fails, the other is tried. These services receive public release requests, including your IP address. No project data is uploaded. The installer requires a SHA-256 digest from GitHub itself. If verification is unavailable, use the official release page. Backups are kept under `scripts/hd2_physics_backups` in the Blender user folder.

## Crediting the tool (optional)

Credit is welcome but never required — the licence does not ask for it. If you want to credit the
tool, this format works:

**Tools Used**
- HD2 Native Physics — by CChusky
- Official project: https://github.com/CChusky/hd2-native-physics-releases

## Support the project

Both are optional. The add-on stays free either way.

- ⭐ **Star this repository** — it is how other modders find the project.
- ☕ **Support development** — [Ko-fi](https://ko-fi.com/cchusky7680) for English,
  [爱发电](https://ifdian.net/a/CCHusky_6023) for Chinese users.

## FAQ

**Is it really free?** Yes, free for personal use. No sponsorship is required.

**Can I publish mods made with it?** Yes. Your Output — models, armatures, physics parameters,
patches — is yours and needs no permission.

**Can I redistribute the add-on?** No. Redistribution, repackaging and modified builds require
written permission.

**Does it include game data?** No. The build excludes the game-derived bone table; a generator is
included so you can build it locally from your own game data.

## Licence

- Add-on: [Personal Use License v1.2](PERSONAL_USE_LICENSE.md)
- Repository content (text, screenshots, trailer): [CC BY-NC 4.0](SHOWCASE_CONTENT_LICENSE.md)
- [Copyright](COPYRIGHT.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [License summary](LICENSE.md)

Version 0.3.0 keeps its historical CC BY-NC 4.0 terms and is not re-licensed.
