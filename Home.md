<center> <img width="271" height="116" alt="pure_logo" src="https://private-user-images.githubusercontent.com/76234389/739994453-abab26bf-0c8c-4e59-b6cf-ae59262cebb4.webp?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTcxMjY0MTQsIm5iZiI6MTc5NzEyNjExNCwicGF0aCI6Ii83NjIzNDM4OS83Mzk5OTQ0NTMtYWJhYjI2YmYtMGM4Yy00ZTU5LWI2Y2YtYWU1OTI2MmNlYmI0LndlYnA_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjEzJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIxM1QwMTQxNTRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02ZjE5NDJlZTc5NGNiYjNmNTgyZTk5Y2FiMTA1ZTQwZjVkMGZmOTJiYmEzYTE2MjJkOTE0ODI4YjhkNzBkOTVjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZ3ZWJwIn0.VSfUv5Z6IRlE1FRqstomJNZa-CN7GWWmUlR2nNOu4JU" /> </center>

Welcome to the Ikemen GO Dojo Mode Wiki!

The Ikemen GO Dojo is a fully self-contained module that adds a complete training experience to Ikemen GO: **Trials**, a **Game Tutorial** and **Character Guides**, all running on one shared core.
It is the evolution of the Ikemen GO Universal Trials Mode - Trials is still here and works the way you're used to, alongside new modes for teaching your game and your characters.

The Dojo ships as a drop-in module that lives entirely in `external/mods/dojo/`. Ikemen GO automatically loads any module in that folder, so once the archive is extracted there is nothing to wire into `save/config.ini` - `dojo.lua` registers itself, loads its own `dojo.def` and `config.ini`, and adds `dojo.zss` to the common states on its own.

## The Modes

- **Trials** - per-character combo trials. Each character's trials are defined in a `trials.def`; the player works through them, and clears and best times are saved.
- **Game Tutorial** - lessons about your game's systems, such as movement, offence and defence. Write your game's tutorial in a single file, and force specific characters on a per-lesson basis. Make it interactive, or a walkthrough the player watches.
- **Character Guides** - lesson plans that teach one character: their specials, their combos, and the way they are meant to be played. Defined in a `tutorial.def`.
- **Combined Tutorial** - the Game Tutorial and a character's guide in a single list.

## Features

- **Per-character authoring.** Creators add a `trials = trials.def` and/or `tutorial = tutorial.def` line to a character's def file, and define any number of trials or lessons in those files. Game-wide lessons live in files of their own.
- **Flexible steps.** Hits, throws, projectiles, helpers, counter-hits, movement, blocking, moves the dummy blocks (including true blockstrings) and the dummy's own state can all be checked. Multi-move steps can be condensed into one, and steps can accept several valid values with the `|` "or" operand.
- **Teaching aids.** Instruction pages with portraits and sounds, hints after a number of failures, textboxes, repetitions, and demos the CPU performs on request.
- **Recordable demos and dummy routines.** Write input scripts for demos and complex dummy behaviour, or record them in-game and paste the result.
- **Dummy control.** Stance, jumping, guard modes (auto, after-hit, random), button jams, jump attacks, scripted routines, life totals, and named start positions the player can snap back to at any time.
- **Groove and mode filtering.** Show an entry only for the player's selected groove, ISM or mode with variable-value pairs.
- **Chapters and gating.** Group entries into chapters the player filters through, and open them one at a time.
- **Multilingual.** All text supports language-suffixed keys.
- **Fully customizable UI.** Every element - fonts, backgrounds, animations, palfx highlights, banners, the list menu - is configured in `dojo.def`, with per-mode overrides. Steps can be displayed as a vertical readout (step text plus input glyphs) or a horizontal readout in the style of KOF XIV.
- **Engine-native pause menus** with a list, restart, instructions, demos, player preferences, Speedrun and progress management.
- **Persistent progress.** Clears, best times and Speedrun runs are saved per character, keyed so they survive changes to your definition files.

Here is an example of the Dojo in action, using the templates provided in the readme with the [Ikemen GO base assets](https://github.com/ikemen-engine/Ikemen_GO-Elecbyte-Screenpack).

https://github.com/user-attachments/assets/c0d08e4e-ea2b-4c0e-bd4c-ca88552f112c

Here is yet another example of Trials in action when leveraging the advanced customization options the Dojo provides.

https://github.com/user-attachments/assets/45422137-2b38-46f4-8799-862c273dec77

## AI Use Disclosure

> [!NOTE]
> This project was completely handwritten prior to version 0.99.5.
> From the next version on, AI tools were used extensively to refactor code, maintain and improve documentation, and implement new features.
> AI was also used in the generation of the Ikemen GO Dojo Mode logo.

## Wiki Pages

- **[Installation](Installation.md)** - how to add the module to your Ikemen GO install, what each file does, and where the modes appear in the main menu.
- **[Migrating From Trials Mode](Migrating-From-Trials-Mode.md)** - upgrading from Trials Mode 1.x: what carries over, what to copy across, and what changed for trial authors.
- **[The Dojo Modes](The-Dojo-Modes.md)** - Trials, the Game Tutorial, Character Guides and the Combined Tutorial: where their content comes from, the list screen, and gating.
- **[Configuration](Configuration.md)** - every key in `config.ini`: switching modes on and off, default characters and stages, game-wide lesson files, gating, demonstrations-only, and player preferences.
- **[Writing Trials and Lessons](Writing-Trials-And-Lessons.md)** - the authoring reference for `trials.def`, `tutorial.def` and game-wide lesson files: entry options, teaching aids, dummy behaviour, step options, condensed steps, the `|` operand, blocking, projectiles, helpers, and variable-value pairs.
- **[Demos and Dummy Scripts](Demos-And-Dummy-Scripts.md)** - input scripts, Watch Demo, recording demos and dummy routines, and demonstrations-only tutorials.
- **[dojo.def Options](dojo.def-Options.md)** - every UI parameter in the module's `dojo.def`, including per-mode keys, the instruction pages and the list menu.
- **[Pause Menu Options](Pause-Menu-Options.md)** - the in-match pause menus, player preferences, Speedrun, and progress.

Sample definition files for some of my favourite characters are available [here](https://github.com/two4teezee/Ikemen-GO-Sample-Trials-Definition-Files).
