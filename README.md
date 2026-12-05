# Tantares Lunar Expansion

An unofficial expansion for Kerbal Space Program 1, inspired by historical Soviet lunar spacecraft and the alternate-history TV series *Star City*, while preserving the original Tantares style.

## Download

**[Download v0.3.0 — first public pre-release](https://github.com/Shuriken941/TantaresLunarExpansion/releases/download/v0.3.0/TantaresLE-0.3.0.zip)** · [Release notes](https://github.com/Shuriken941/TantaresLunarExpansion/releases/tag/v0.3.0) · [All releases](https://github.com/Shuriken941/TantaresLunarExpansion/releases)

Released December 3, 2026 · KSP 1.12.5

Download the attached `TantaresLE-0.3.0.zip` asset, not GitHub's automatically generated source archives or the green Code button. This is an early pre-release; bugs and visual issues may still be present. Feedback is welcome!

## Included spacecraft

- **LK-M (Modifitsirovanniy / Модифицированный — Modified)** — a single-crew LK with an upper docking port and direct internal crew transfer using FreeIVA.
- **LK-R (Rasshirenniy / Расширенный — Extended)** — a two-crew LK with an integrated inflatable habitation module and an independently deployable EVA airlock for longer lunar missions.

Both spacecraft are included in v0.3.0. The release also includes FreeIVA configurations, the chamber controller plugin and its C# source code, and optional TAC Life Support compatibility.

## Screenshots

| LK-M — Modified lunar lander | LK-R — Extended lunar lander |
| :---: | :---: |
| ![LK-M exterior](Screenshots/LK-M.webp) | ![LK-R with deployed inflatable compartments](Screenshots/LK-R.webp) |

*Development screenshots.*

## LK-T — Development progress (WIP)

*December 5, 2026*

Work has started on the **LK-T (Lunniy Korabl Tyazholiy / Лунный корабль тяжёлый — Heavy Lunar Spacecraft)**, based on the 1971 L3M lunar lander concept.

The first exterior model features a larger two-crew cabin, twin recessed landing windows, an integrated passive Soyuz-compatible docking port, a side EVA hatch and a four-legged landing platform.

The next steps are to refine the spacecraft's modular layout and develop a dedicated IVA with FreeIVA support. The lunar rover is outside the scope of this initial implementation.

<details open>
<summary>LK-T exterior views and scale comparison</summary>

![LK-T exterior elevations](Screenshots/LK-T-exterior.webp)

![LK-T and LK-M at the same scale](Screenshots/LK-T-scale-comparison.webp)

</details>

*Work-in-progress visual previews. LK-T is not included in the v0.3.0 release.*

## Installation

1. Install [Tantares v28.0](https://github.com/Tantares/Tantares/tree/v28.0), [FreeIVA](https://github.com/FirstPersonKSP/FreeIva), [ModuleManager](https://github.com/sarbian/ModuleManager) and [B9PartSwitch](https://github.com/blowfishpro/B9PartSwitch), along with their dependencies.
2. Close KSP and back up your save. Download the ZIP from the release above.
3. Extract the archive and copy `GameData/TantaresLunarExpansion` into your KSP `GameData` directory.

Optional: TAC Life Support and Community Resource Pack. Dependencies are not bundled. No craft files are included in this package.

## Future plans

- Continue polishing LK-M and LK-R based on feedback.
- Develop LK-T and explore other spacecraft from the L3M program.
- Eventually develop the **LEK (Lunniy Ekspeditsionniy Korabl / Лунный экспедиционный корабль — Lunar Expeditionary Spacecraft)**.

These are plans, not release commitments.

![LEK concept reference](Screenshots/LEK-reference.webp)

*LEK reference image, not an in-game model.*

## Credits and dependencies

- [Tantares](https://github.com/Tantares/Tantares) — original spacecraft models, textures and parts by Beale and the Tantares contributors.
- [FreeIVA](https://github.com/FirstPersonKSP/FreeIva) — internal crew movement and hatch functionality by the FirstPersonKSP contributors.
- [ModuleManager](https://github.com/sarbian/ModuleManager) — configuration patching.
- [B9PartSwitch](https://github.com/blowfishpro/B9PartSwitch) — part switching.

A big thank you to Beale for creating such an amazing mod!

This is an unofficial, independent fan project.

## License and repository notes

Original expansion work: CC BY-NC-SA 4.0. See [LICENSE.md](LICENSE.md) and [third-party notices](Docs/THIRD-PARTY-NOTICES.md). The release archive includes license text and additional asset provenance documentation. Upstream assets remain subject to their respective terms; redistribution rights for modified Tantares assets have not yet been independently confirmed.

The main branch is the project landing page. The installable files and plugin source are supplied in the release ZIP. The previous LK-M-only development files are preserved in the [archive branch](https://github.com/Shuriken941/TantaresLunarExpansion/tree/archive/lk-m-0.2.2).
