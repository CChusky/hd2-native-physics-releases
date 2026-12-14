# Third-party notices

Each component below is listed with its source, the scope in which this project uses it, the
basis for that use, and whether it is redistributed here.

## hd2_physrig v1.1.1 — OSwordA桐谷和人

- **Source**: private add-on by the author, version 1.1.1.
- **Scope of use**: chain helpers and rigging/weighting workflows adapted into
  `core/chain_helpers.py` and `blender/rig_tools.py` — bone filter syntax, parent-first
  ordering, descendant chain selection, weight-distance painting, influence hygiene,
  verticalization, MMD/external porting, N-segment generation, `bonehash.txt` registration.
- **Basis**: explicit, unconditional permission from the author to use and reuse the code. The
  author does not publish this add-on and does not require attribution; credited voluntarily.
- **Redistributed here**: yes, as part of the source, under the project license.

## HD2SDK-CommunityEdition

- **Source**: <https://github.com/Estecsky/HD2SDK-CommunityEdition> (community edition by
  Estecsky / Boxofbiscuits97), based on the original `io_scene_helldivers2` by the Toasted
  modding team.
- **Scope of use**: the export contract only — patch container layout (`StreamToc`, `.patch_N`,
  `.gpu_resources`, `.stream`), `.bones`, `.state_machine` and `.unit` binary layouts. The
  implementation in this project is an independent reimplementation that stays compatible with
  any SDK speaking the same export protocol.
- **Basis**: format interoperability. No SDKCE source code was copied.
- **Redistributed here**: no. The upstream repository declares no license, and nothing from it
  is included.

## Blender

- **Source**: Blender 4.3.x, Blender Foundation, GNU GPL.
- **Scope of use**: this add-on runs inside Blender through the `bpy` Python API. It is an
  independent add-on, not a Blender distribution and not a modified Blender build.
- **Basis**: normal use of Blender's public Python API.
- **Redistributed here**: no. Installing the add-on does not redistribute Blender. If you bundle
  the add-on together with Blender itself, the GPL terms of that bundle apply to the bundle.

## `data/avatar_bones.json`

- **Source**: canonical `cha_avatar` bone names and 32-bit bone-name hashes extracted from
  Helldivers 2 skeleton data (90-bone and 91-bone revisions).
- **Scope of use**: functional reference data used by `core/preflight.py` to validate that an
  exported skeleton has the expected bones.
- **Basis**: game-derived reference data. It is **not** licensed by this project and is not
  claimed as project property. The distribution right remains unresolved.
- **Not included in public builds**: this file is absent from the 0.4.0 package and from this
  repository. The package ships `tools/gen_avatar_bones.py`; users generate the table locally
  from their own game data and point the add-on at it with `HD2_AVATAR_BONES`.

## External tools referenced by `tools/`

- **ffmpeg** is invoked as an external binary for video work. It is not redistributed here.
- **GitHub** hosts the repository; GitHub's terms govern hosting, not the project's code.

## Helldivers 2

- The game and all of its content remain the property of their rights holders. No game assets,
  archives, models, or textures are included in this repository.
