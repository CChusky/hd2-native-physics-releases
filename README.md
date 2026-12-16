# HD2 Native Physics

A free Blender 4.3 add-on for **native** Helldivers 2 bone physics: build and tune `Jiggle`
chains, preview with the decompiled full-chain solver, run diagnostics, and write custom bones
plus a compact physics state machine into an HD2SDK-CommunityEdition ActivePatch.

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

Latest release: <https://github.com/CChusky/hd2-native-physics-releases/releases>

The release page shows the Personal Use License; downloading a build means you accept it.

## Install

1. Blender 4.3: Edit → Preferences → Add-ons → Install… and pick the add-on ZIP.
2. Enable **HD2 Bone Physics**.
3. Open the 3D viewport sidebar (N) and switch to the **HD2 Physics** tab.

Patch read/write requires HD2SDK-CommunityEdition.

## Updates

Install 0.4.3 manually once if you have an older build. With Blender's **Allow Online Access** on, the add-on checks at startup. Use **Check for updates** at the bottom of the sidebar or install a newer version from the banner at the top. In the add-on preferences you can disable startup checks or opt into automatic installation. Restart Blender after an update.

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
