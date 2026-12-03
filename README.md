# Adrestia Cozy for Mod Organizer 2

![Frappé, Macchiato, and Mocha compared in the same Mod Organizer 2 window](img/00-adrestia-cozy.png)

A cozy, modern theme family for [Mod Organizer 2](https://github.com/ModOrganizer2/modorganizer), built around Catppuccin palettes, spacious UI styling, and pastel vector icons.

Adrestia Cozy is designed to remain comfortable during long modding sessions while preserving the information density and status colours that make MO2 useful. This includes all three dark palettes from the Catppuccin theme. Light theme Latte is planned for a future release.

## Features

- Catppuccin-based dark palettes with clear visual hierarchy.
- Airier controls, restrained borders, and soft hover and pressed states.
- Alternating list rows without hiding MO2 separator colours.
- Flat tabs, slim scrollbars, and a more prominent **Run** button.
- Pastel vector replacements for the main MO2 actions.
- Explicit styling for disabled, checked, indeterminate, selected, filtered, and invalid states.
- Dark editor, image-browser, application-lock, and FOMOD Plus surfaces independent of the Windows light or dark setting.
- `Fusion` as the MO2 base style for consistent Qt rendering.

## Available flavours

| Flavour | Status |
| --- | --- |
| [Catppuccin Frappé](img/01-frappe.jpg) | Available |
| [Catppuccin Macchiato](img/02-macchiato.jpg) | Available |
| [Catppuccin Mocha](img/03-mocha.jpg) | Available |
| Catppuccin Latte | Planned |

## Planned

- Catppuccin Latte flavour. This requires more testing for contrast and long term use.
- An optional MO2 plugin that styles the native Windows title bar to match the active Adrestia Cozy flavour.

## Compatibility

The current version targets **Mod Organizer 2 2.5.3 beta 12**, **Qt 6**, and **Windows 11**. Other recent MO2 2.5.x versions may work, but have not necessarily received the same visual testing.

The theme only changes Qt widgets and known MO2 action icons. Unknown actions and actions supplied by third-party plugins retain their original icons.

## Installation

1. Download the **MO2 themes** ZIP from the [latest release](https://github.com/Evadrestia/adrestia-cozy-mo2-theme/releases/latest).
2. Close Mod Organizer 2.
3. If you installed an earlier version of Adrestia Cozy Macchiato, delete the obsolete `Adrestia Cozy Macchiato/` folder from your MO2 `stylesheets/` directory.
4. Extract the ZIP into your MO2 `stylesheets/` directory and replace the old `Adrestia Cozy Macchiato.qss` if prompted. The three QSS files belong next to the shared asset folder.

   ```text
   stylesheets/
   |-- Adrestia Cozy Frappé.qss
   |-- Adrestia Cozy Macchiato.qss
   |-- Adrestia Cozy Mocha.qss
   `-- Adrestia Cozy/
       |-- Shared/
       |-- Macchiato/
       |-- Frappe/
       `-- Moccha/
   ```

5. Start MO2 and choose an Adrestia Cozy theme under **Settings → Theme → Style**.
6. Restart MO2 once if every toolbar icon does not refresh immediately.

## Manual installation from the repository

Follow the installation steps above, copying the three `Adrestia Cozy *.qss` files and the entire `Adrestia Cozy/` folder from `src/` into your MO2 `stylesheets/` directory in place of extracting the ZIP. Keep the folder names exactly as shown because the QSS files use relative paths.

## Optional download: Separators for Skyrim

Download the separate **Skyrim separators** ZIP from the [latest release](https://github.com/Evadrestia/adrestia-cozy-mo2-theme/releases/latest). [Preview the separators in MO2](img/macchiato-skyrim-separators.jpg).

1. Close Mod Organizer 2.
2. Extract the separator folders into your MO2 `mods/` directory.
3. Restart Mod Organizer 2.
4. Drag your mods under the matching separators.

Preserve the relative order of your existing mods when moving them between separators.

<details>
<summary>View the full Skyrim separator list</summary>

```text
00. 🎮 GAME + CREATION CLUB
  00.01 Vanilla Files
  00.02 Cleaned Masters
01. ⚙️ CORE
  01.01 Scripts & Extenders
  01.02 Modder Resources & Utilities
  01.03 Tools
  01.04 Early Loaders & Base Fixes
02. 🖥️ USER INTERFACE
  02.01 Console
  02.02 HUD
  02.03 UI
  02.04 Camera
  02.05 Maps
  02.06 Controls
  02.99 UI Patches
03. 🔊 AUDIO
  03.01 Audio Overhauls
  03.02 Ambience & Environment
  03.03 Voice & Dialogue
  03.99 Audio Patches
04. 🧱 MESHES & TEXTURES
  04.01 Mesh Fixes & Base Improvements
  04.02 Base Texture Packs
  04.03 Architecture - General
  04.04 Settlements
  04.05 Locations
  04.06 Furniture & Containers
  04.07 Food & Consumables
  04.08 Clutter & Misc Items
  04.09 Other Targeted Textures
  04.99 Meshes & Textures Patches
05. ✨ SHADERS, LIGHTING & WEATHER
  05.01 Community Shaders & Core Plugins
  05.02 Lighting
  05.03 Weather
  05.04 Sky & Atmosphere
  05.05 Shader Effects & Rendering
  05.99 Shaders, Lighting & Weather Patches
06. 🌲 ENVIRONMENT
  06.01 Landscape & Ground
  06.02 Mountains, Rocks & Caves
  06.03 Trees, Grass & Flora
  06.04 Water, Snow & Ice
  06.05 Fire, Particles & Effects
  06.99 Environment Patches
07. 🏘️ SETTLEMENTS
  07.01 Settlement Overhauls
  07.02 Settlement Expansions & Additions
  07.03 Settlement Interiors
  07.99 Settlement Patches
08. 🗺️ WORLD & LOCATIONS
  08.01 Vanilla Location Overhauls
  08.02 New Locations & Dungeons
  08.03 New Lands & Worldspaces
  08.04 Landmarks & Points of Interest
  08.05 Player Homes
  08.99 World & Location Patches
09. 🎮 GAMEPLAY
  09.01 Perks, Skills & Progression
  09.02 Magic & Shouts
  09.03 Crafting, Alchemy & Cooking
  09.04 Economy, Loot & Rewards
  09.05 Gameplay Changes & QoL
  09.06 New Systems & Mechanics
  09.99 Gameplay Patches
10. 📜 VANILLA CONTENT & QUESTS
  10.01 Vanilla Quest Expansions & Fixes
  10.02 Alternate Starts & Main Quest Changes
  10.03 Creation Club Content Tweaks
  10.04 Vanilla NPC & Faction Quest Content
  10.99 Vanilla Content Patches
11. 🧭 NEW CONTENT
  11.01 New Quests
  11.02 Followers & Companions
  11.03 Large Quest Mods & DLC-Sized Content
  11.04 New Lands & Worldspaces
  11.99 New Content Patches
12. 🧍 PLAYER & NPCS
  12.01 Skeleton & Physics
  12.02 Body & Face
  12.03 Makeup & Tattoos
  12.04 Hair, Beards & Brows
  12.05 NPC Visual Overhauls
  12.99 Player & NPC Patches
13. 🐍 CREATURES & ANIMALS
  13.01 Creature Frameworks & Base Improvements
  13.02 Animals & Wildlife
  13.03 Monsters & Hostile Creatures
  13.04 Dragons
  13.05 New Creatures & Variants
  13.06 Creature Animations & Behavior
  13.99 Creature Patches
14. 🛡️ WEAPONS, ARMOR & CLOTHING
  14.01 Base Improvements & Early Loaders
  14.02 Weapon Replacers
  14.03 New Weapons
  14.04 Armor Replacers
  14.05 New Armor
  14.06 Clothing, Jewelry & Accessories
  14.07 Equipment Textures & Meshes
  14.99 Equipment Patches
15. 🎬 COMBAT & ANIMATIONS
  15.01 Animation Fixes & Frameworks
  15.02 Combat
  15.03 Movement Animations
  15.04 Idles & Other Animations
  15.99 Combat & Animation Patches
16. 🧩 PATCHES & LATE OVERRIDES
  16.01 Distribution & Injection
  16.02 Compatibility Patches
  16.03 Custom Patches
  16.04 Late Overrides
  16.99 Final Conflict Resolution
96. ⚙️ CONFIGS & PRESETS
  96.01 BodySlide Presets
  96.02 Mod Presets & Configs
  96.03 RaceMenu Presets
  96.04 MCM Settings
  96.05 Display & Performance Presets
97. 👤 USER CONFIGS
  97.01 Key Mapping
  97.02 User-Saved MCM Configs
  97.03 User-Created RaceMenu Presets
  97.04 Other In-Game Generated User Configs
98. 💾 CACHE & OUTPUTS
  98.01 Caches
  98.02 Outputs
99. 📥 INBOX
```

</details>

## Credits and third-party licenses

- [Catppuccin Palette](https://github.com/catppuccin/palette) provides the colour palette and is licensed under the MIT License, Copyright (c) 2021 Catppuccin.
- [Catppuccin for Mod Organizer 2](https://github.com/catppuccin/mod-organizer-2) was used as a platform-specific reference and is licensed under GPL-3.0.
- [Tabler Icons](https://github.com/tabler/tabler-icons) provides the toolbar icon geometry. The included icons are based on Tabler Icons 3.46.0 and recoloured for Adrestia Cozy. Tabler Icons is licensed under the MIT License, Copyright (c) 2020-2026 Paweł Kuna. Its complete license notice is included in [`src/Adrestia Cozy/Shared/tabler/LICENSE-TABLER.txt`](src/Adrestia%20Cozy/Shared/tabler/LICENSE-TABLER.txt).
- [Mod Organizer 2](https://github.com/ModOrganizer2/modorganizer) and its bundled [Dracula stylesheet](https://github.com/ModOrganizer2/modorganizer/blob/master/src/stylesheets/dracula.qss) were used as compatibility and widget-coverage references. Mod Organizer 2 is licensed under GPL-3.0.

The small control icons in each theme's `icons/` folder under `src/Adrestia Cozy/` were created specifically for this project from simple geometric shapes. No Catppuccin SVG assets or MO2 logos are redistributed.

Adrestia Cozy is an independent community project. It is not an official Catppuccin or Mod Organizer 2 project and is not endorsed by either project.

## License

Adrestia Cozy is distributed under the [GNU General Public License v3.0](LICENSE).

Third-party components remain subject to their respective licenses and copyright notices as listed above.

## AI Disclosure

I've been developping in CSS for more than a decade, and although QSS used by Mod Organizer is familiar, it's not that easy or effective to live edit or find which values ara affecting each part of the UI. That's why I delegated the implementation to an AI agent. It translated my decisions and targeted values into styles for MO2, and was able to target specically elements I wanted to style. AI also implemented the GitHub worflow for automating releases.

The vision for the theme and its appareance comes from me, the implementation has been done with AI.