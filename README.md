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

*December 7, 2026*

The **LK-T (Lunniy Korabl Tyazholiy / Лунный корабль тяжёлый — Heavy Lunar Spacecraft)** is a two-crew expeditionary lunar lander inspired by the 1971 L3M proposal. Its modular design consists of a crew cabin with recessed landing windows and a passive Soyuz-compatible docking port, an interchangeable propulsion module, and a detachable four-legged landing platform that remains on the lunar surface after liftoff.

Two interchangeable variants of the propulsion module are planned for the expansion:

- **Block-ET (Tyazholiy / Тяжёлый — Heavy)** — an enclosed propulsion module inspired by the original LK's Block E. Its protective outer shell results in a higher dry mass and a slightly smaller propellant capacity.
- **Block-EO (Oblegchyonniy / Облегчённый — Lightweight)** — an open-frame propulsion module with exposed spherical tanks and plumbing. Sensitive electronics are housed in protective containers, while the reduced structural mass and available space allow for a larger propellant capacity.

Both variants share the same engine, RCS arrangement, mounting interfaces, crew cabin and landing platform. These are alternative design variants developed for the mod, rather than confirmed historical configurations.

![LK-T with Block-ET and Block-EO — propulsion module comparison](Screenshots/LK-T%2007.12.2026.webp)

*AI-assisted development illustration, not an in-game screenshot.*

![Block-ET and Block-EO — standalone propulsion module comparison](Screenshots/Block-E.webp)

*Block-ET and Block-EO shown separately for comparison.*

*LK-T is still in development and is not included in the v0.3.0 release.*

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
