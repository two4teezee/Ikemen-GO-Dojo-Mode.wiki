The Dojo is a drop-in module. Everything it needs lives in `external/mods/dojo/`, and Ikemen GO automatically loads any module placed under `external/mods/`.

> [!NOTE]
> Check the releases tab for the Ikemen GO nightly each release of the Dojo was tested against.
> For older Ikemen GO builds, use an older, compatible release.

> [!IMPORTANT]
> **Upgrading from Trials Mode 1.x?** Delete `external/mods/trials/` first - the two modules can't be installed side by side. Your `trials.def` files and saved progress carry over. See [Migrating From Trials Mode](Migrating-From-Trials-Mode.md).

## Installation Steps

1. **Extract the archive into your Ikemen GO directory.** You should see new content under `./external/mods/dojo/`. Because the engine auto-loads modules from `external/mods/`, `dojo.lua` registers itself on launch, adds `dojo.zss` to the common states, and loads its own `dojo.def` and `config.ini`. There is nothing to add to `save/config.ini`.
2. **Find the Dojo in the main menu.** The module's `+system.def` adds a **Dojo** submenu at the end of the main menu, holding Trials, Game Tutorial and Character Guides. To place the modes elsewhere, see [Main Menu Entries](#main-menu-entries).
3. **Play the Game Tutorial.** The module ships a set of game-wide lessons in `gametutorial.def`, so the Game Tutorial has something to play straight away.
4. **(Optional) Choose your modes and defaults.** Switch modes on or off, fix the dummy, player or stage, and turn gating on or off in [`config.ini`](Configuration.md).
5. **(Optional) Customize the look and feel.** Edit [`dojo.def`](dojo.def-Options.md) to reposition or restyle any UI element. Drop sprites into the bundled `dojo.sff` (or into your screenpack's `system.sff`), and sounds into an optional `dojo.snd` beside `dojo.lua` (or into your screenpack's `system.snd`).
6. **Write trials and lessons for your characters, and your game.** Add `trials = trials.def` and/or `tutorial = tutorial.def` under `[Files]` in a character's `.def`, and see [Writing Trials and Lessons](Writing-Trials-And-Lessons.md). Write your game's own tutorial by copying `gametutorial.def`. You can also find community definition files [here](https://github.com/two4teezee/Ikemen-GO-Sample-Trials-Definition-Files).
7. **Share your definition files with others!**

## What's in `external/mods/dojo/`

| File | Role |
|---|---|
| `dojo.lua` | The module itself - the only file the engine loads directly. Reads every trial and lesson file, checks steps against the match, drives demos and dummy scripts, draws the HUD, list and menus, and reads/writes `config.ini` and the save files. You will not need to edit this. |
| `gametutorial.lua` | The Game Tutorial's match script. The `systemtutorial` main-menu item points the engine here. |
| `dojo.def` | The UI configuration for every mode, loaded by `dojo.lua` (not by the screenpack): positions, fonts, sprites, anims and sounds. **Ships with a reference implementation for `ikemen1` - you'll likely edit this.** See [dojo.def Options](dojo.def-Options.md). |
| `+system.def` | The hand-off into the *screenpack's* menus: the main-menu entries, the select screen titles, and the `[Trials Pause Menu]` and `[Tutorial Pause Menu]` sections. See [Pause Menu Options](Pause-Menu-Options.md). |
| `config.ini` | Mode switches, default characters and stages, gating, and the player's saved preferences. The module rewrites the file the moment a preference changes in the pause menu; your values are kept, but comments are lost. See [Configuration](Configuration.md). |
| `dojo.zss` | Engine-side global states and functions the modes depend on (dummy and player repositioning, camera reset, dummy and guard modes, button jams, life refills, and the scripted inputs of demos and dummy scripts). Loaded automatically by `dojo.lua`. |
| `dojo.sff` | The module's bundled sprite sheet, auto-detected on load. Supplies default art so the modes look right even if the screenpack's `system.sff` carries no matching sprites. |
| `gametutorial.def` | Sample game-wide lessons, in two chapters (Movement and Defence), that work with any MUGEN-standard character. |
| `README.md` / `MIGRATION.md` / `LICENSE` | Reference documentation, the upgrade guide from Trials Mode 1.x, and the GNU LGPL v2.1 license text. |
| *(not shipped)* `dojo.snd` | Optional. Drop one in beside `dojo.lua` and every `snd` parameter in `dojo.def` is read from it instead of the screenpack's `system.snd`. Auto-detected. |
| *(not shipped)* `dojo.air` | Optional. An additional source for `anim` definitions used by the modes, sitting between the screenpack's and the ones at the bottom of `dojo.def`. |

### Where sprites and sounds come from

- **Sprites.** Every `spr` and `anim` parameter is resolved out of the module's bundled `dojo.sff` when one sits beside `dojo.lua`, and out of the screenpack's `system.sff` when it does not.
- **Anim definitions** can be declared at the bottom of `dojo.def` or in `dojo.air`.
- **Sounds.** Every `snd` parameter in `dojo.def` (`success.snd`, `allclear.snd`, `instructions.snd`, `repcounter.snd`, ...) is resolved out of an optional `dojo.snd` beside `dojo.lua`, and out of the screenpack's `system.snd` when there is none. The module ships **no** `dojo.snd`, so out of the box those sounds come from the screenpack. It is the whole file that switches, not one sound at a time: once a `dojo.snd` is present, a `group,number` missing from it plays nothing rather than falling back to `system.snd`.
- **Pause menu sounds** (`cursor.move`, `cursor.done`, `enter`, `cancel`) are read from the screenpack's pause menu sections and always play from `system.snd`, so the menu answers like every other menu in the screenpack.
- **Portraits** in the textbox and the instruction pages can come from the module's sprites (`source = "system"`) or from P1's own `.sff` (`source = "char"`).

## Main Menu Entries

The module's `+system.def` adds the Dojo as one submenu at the end of the main menu:

```ini
[Title Info]
menu.itemname.dojo = "Dojo"
menu.itemname.dojo.trials = "Trials"
; menu.itemname.dojo.combinedtutorial = "Tutorial"
menu.itemname.dojo.systemtutorial = "Game Tutorial"
menu.itemname.dojo.characterguides = "Character Guides"
menu.itemname.dojo.back = "Back"
```

| Itemname | Mode |
|---|---|
| `trials` | [Trials](The-Dojo-Modes.md#trials) |
| `systemtutorial` | [Game Tutorial](The-Dojo-Modes.md#game-tutorial) |
| `characterguides` | [Character Guides](The-Dojo-Modes.md#character-guides) |
| `combinedtutorial` | [Combined Tutorial](The-Dojo-Modes.md#combined-tutorial) (off by default in [`[Modes]`](Configuration.md#modes)) |

To place the modes elsewhere, copy these lines into your screenpack's `system.def` where you want them, and comment them out in `+system.def`.
Each item can stand at the top level or in any submenu - for example, `menu.itemname.trials = "Trials Mode"` on its own at the top level, as Trials Mode 1.x did.
A mode switched off in `config.ini` is hidden even when the screenpack lists it.
The standalone Tutorial Mode's itemnames (`tutorialgame`, `tutorialchars`, `tutorial`) are still accepted.

### Select Screen Titles

`+system.def` also sets the select screen's title for each mode, under `[Select Info]`:

```ini
[Select Info]
title.trials.text = "Trials Mode"
title.systemtutorial.text = "Game Tutorial"
title.characterguides.text = "Character Guides"
; title.combinedtutorial.text = "Tutorial"
; title.tutorial.text = "Tutorial Mode"
```

The tutorial modes fall back to `title.tutorial.text` when theirs is not set.
The Game Tutorial only shows the select screen when [`TutorialPlayerChar`](Configuration.md#tutorialplayerchar) is blank.

## Default Characters and Stages

By default, the player picks the dummy (P2) and the stage on the select screen.
To force either one, set it in the `[Config]` section of `external/mods/dojo/config.ini`. This works like training mode's `TrainingChar` and `TrainingStage`, but each family has its own keys:

```ini
[Config]
TrialsDummy =
TrialsStage =
TutorialPlayerChar = kfm_zss
TutorialDummy = kfm_zss
TutorialStage = stages/stage0.def
```

See [Configuration](Configuration.md#config) for every key.
