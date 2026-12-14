# Copyright

Copyright (c) 2026 CChusky. All rights reserved.

This file records which parts of the project the copyright holder claims, and which parts are
expressly **not** claimed.

## 1. Original work claimed

| Component | Files |
| --- | --- |
| Native solver port and chain evaluation | `addon/hd2_native_physics/core/hd2_solver.py`, `core/hd2_native_chain.py`, `core/limit_geom.py`, `core/trajectory.py` |
| Structural preflight and asset model | `core/hd2_asset.py`, `core/model.py`, `core/activation.py`, `core/hd2_integrate.py` |
| Export and patch serialization (independent reimplementation of the format) | `addon/hd2_native_physics/core/sdkce_export.py`, `blender/sdkce_export_ops.py`, `blender/export_sm.py` |
| Blender integration, UI, diagnostics, i18n | remaining files under `addon/hd2_native_physics/blender/`, `__init__.py`, `blender/i18n.py`, `blender/i18n_catalog.py` |
| Tests | `addon/hd2_native_physics/tests/` |
| Tooling | `tools/` |
| Documentation, handbooks, narration and videos | `docs/` |

## 2. Adapted work (used with permission)

| Component | Origin | Permission |
| --- | --- | --- |
| Chain helpers and rigging/weighting tools | `hd2_physrig` v1.1.1 by **OSwordA桐谷和人** | Explicit, unconditional permission to reuse the code; the author does not publish this add-on and does not require attribution. Credited voluntarily. |
| Recalibrated presets and chain interpolation | derived from the above | recalibrated to this project's verified engine semantics |
| `core/preflight.py` (mixed) | module implementation original; validation rules adapted from `hd2_physrig` | see `PROVENANCE.md` §1 |

## 3. Not claimed

- **Helldivers 2 and its content.** The game, its assets, bone layouts, and any data extracted
  from it belong to the game's rights holders. This project claims no ownership over them.
- **`addon/hd2_native_physics/data/avatar_bones.json`.** Game-derived reference data; included
  as functional data for validation, not as project property. See
  [docs/GAME_DATA_REVIEW.md](docs/GAME_DATA_REVIEW.md).
- **HD2SDK-CommunityEdition.** Used as a protocol reference only; no source code from it is
  included. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- **Blender.** Independent add-on for Blender; Blender is distributed separately under the GNU
  GPL by the Blender Foundation.

## 4. Scope of the license

The licenses in this repository apply only to the material listed in section 1. Material in
sections 2 and 3 remains subject to its own terms and to the rights of its authors.
