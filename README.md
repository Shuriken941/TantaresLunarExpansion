# Tantares Lunar Expansion

An unofficial expansion for Kerbal Space Program 1, inspired by historical Soviet lunar spacecraft and the alternate-history TV series *Star City*, while preserving the original Tantares style.

**[KSP Forum — Tantares Lunar Expansion](https://forum.kerbalspaceprogram.com/topic/232346-tantares-lunar-expansion/)** — development updates, discussion, suggestions and bug reports.

## Download

**[Download v0.4.0 — LK-T Expedition](https://github.com/Shuriken941/TantaresLunarExpansion/releases/download/0.4.0/TantaresLE-0.4.0.7z)** · [Release notes](https://github.com/Shuriken941/TantaresLunarExpansion/releases/tag/0.4.0) · [All releases](https://github.com/Shuriken941/TantaresLunarExpansion/releases)

Released December 13, 2026 · KSP 1.12.5

Download the attached `TantaresLE-0.4.0.7z` archive, not GitHub's automatically generated source archives or the green Code button.

The archive includes an illustrated English LK-T crew operating manual. Reading it before your first expedition is highly recommended.

## Included spacecraft

- **LK-M (Modifitsirovanniy / Модифицированный — Modified)** — a single-crew LK with an upper docking port and direct internal crew transfer using FreeIVA.
- **LK-R (Rasshirenniy / Расширенный — Extended)** — a two-crew LK with an integrated inflatable habitation module and an independently deployable EVA airlock for longer lunar missions.
- **LK-T (Lunniy Korabl Tyazholiy / Лунный корабль тяжёлый — Heavy Lunar Spacecraft)** — a two-crew expeditionary lunar lander inspired by the 1971 L3M proposal, with interchangeable propulsion modules and a dedicated interactive IVA.

All three spacecraft are included in the current release.

## Screenshots

| LK-M — Modified lunar lander | LK-R — Extended lunar lander |
| :---: | :---: |
| ![LK-M exterior](Screenshots/LK-M.webp) | ![LK-R with deployed inflatable compartments](Screenshots/LK-R.webp) |

*Development screenshots.*

## LK-T — Expeditionary lunar lander

**Released in v0.4.0.**

The LK-T features a two-crew cabin with recessed landing windows, a passive Soyuz-compatible SSVP docking port, a side EVA hatch and a detachable four-legged landing platform with animated legs and suspension. The landing platform remains on the lunar surface after liftoff.

### Propulsion modules

- **Block-ET (Tyazholiy / Тяжёлый — Heavy)** — an enclosed propulsion module inspired by the original LK's Block E, with a protective outer shell, higher dry mass and slightly smaller propellant capacity.
- **Block-EO (Oblegchyonniy / Облегчённый — Lightweight)** — an open-frame propulsion module with exposed spherical tanks and pipework, lower dry mass and increased propellant capacity.

Both variants share the same engine, RCS arrangement, mounting interfaces, crew cabin and landing platform. These are alternative design variants developed for the mod rather than confirmed historical configurations.

![LK-T — Expeditionary lunar lander](Screenshots/LK-T.webp)

### Interactive cockpit

- Dedicated analogue-style pilot and flight engineer stations, functional controls, instruments and warning systems.
- **VZOR** — docking and forward-view cameras with spacecraft and docking port selection.
- **MechValya** — MechJeb 2 integration for ascent, orbit raising, landing, rendezvous and docking.
- **FreeIVA** — functional hatches, internal crew transfer and folding seats.
- **TAC Life Support** integration with oxygen and water recovery.
- Interactive Elektronika-302 cassette recorder with Lonapse or Chatterer support.

### Crew operating manual

The release archive includes a **20-page illustrated English flight manual** covering cockpit controls, flight procedures, docking, life support and troubleshooting.

## Installation

1. Install [Tantares v28.0](https://github.com/Tantares/Tantares/tree/v28.0), [ModuleManager](https://github.com/sarbian/ModuleManager) and [B9PartSwitch](https://github.com/blowfishpro/B9PartSwitch), along with their dependencies.
2. For the full LK-T cockpit experience, install FreeIVA, RasterPropMonitor (RPM), ASET Props and MechJeb 2. A compatible MAS/FDAI setup may be used for the FDAI instrument.
3. Close KSP and back up your save. Download and extract the `TantaresLE-0.4.0.7z` archive.
4. Copy the mod's `GameData/TantaresLunarExpansion` folder into your KSP `GameData` directory.

Optional integrations: TAC Life Support and its dependencies, and Lonapse or Chatterer for the cassette recorder's voice exchange feature.

Consult the included crew manual for the LK-T controls and recommended flight procedures.

## Future plans

- Bug fixes, compatibility improvements and continued polishing of the existing spacecraft.
- **LOS (Lunnaya Orbitalnaya Stantsiya / Лунная орбитальная станция — Lunar Orbital Station)** — a lunar orbital complex based on the LOK and a new **NO (Nauchnyy Otsek / Научный отсек — Scientific Module)**, designed for extended orbital research and habitation by a single kerbal.
- **LPL (Lyogkiy Pilotiruemyy Lunokhod / Лёгкий пилотируемый луноход — Lightweight Crewed Lunar Rover)** — a compact lunar rover for the LK-T.
- Additional life support equipment and systems in the original Tantares style.

These are development plans, not release commitments.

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
