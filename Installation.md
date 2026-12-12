The Dojo is a drop-in module. Everything it needs lives in `external/mods/dojo/`, and Ikemen GO automatically loads any module placed under `external/mods/`.

> [!NOTE]
> Check the releases tab for the Ikemen GO nightly each release of the Dojo was tested against.
> For older Ikemen GO builds, use an older, compatible release.

> [!IMPORTANT]
> **Upgrading from Trials Mode 1.x?** Delete `external/mods/trials/` first - the two modules can't be installed side by side. Your `trials.def` files and saved progress carry over. See [Migrating From Trials Mode](#migrating-from-trials-mode).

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

# Migrating from Trials Mode

The Dojo replaces Trials Mode 1.x. 
Trials is still there, and works the way you're used to. 
It now sits beside three new modes - the Game Tutorial, Character Guides and the Combined Tutorial - which run on the same engine.

Most of what you already have carries over without changes:

- your characters' `trials.def` files;
- your saved clears and best times (`save/trials.json`);
- your `config.ini` settings;
- a customised `trialsmode.def`;
- a screenpack's own `[Trials Pause Menu]`.

What you do have to do is replace the module folder and copy a few files across. 
This page covers that, and the few behaviour changes trial authors should know about.

## Contents
- [Migrating from Trials Mode](#migrating-from-trials-mode)
  - [Contents](#contents)
  - [Quick Checklist](#quick-checklist)
  - [Remove the Old Module](#remove-the-old-module)
  - [Install the Dojo](#install-the-dojo)
  - [Carry Over Your Settings](#carry-over-your-settings)
  - [Carry Over a Customised Look](#carry-over-a-customised-look)
    - [Quickest: drop your old file in](#quickest-drop-your-old-file-in)
    - [Recommended: move your changes into the new layout](#recommended-move-your-changes-into-the-new-layout)
  - [Screenpacks: Main Menu and Pause Menu](#screenpacks-main-menu-and-pause-menu)
    - [Main menu](#main-menu)
    - [Pause menu](#pause-menu)
  - [Trial Authors: What Changed in trials.def](#trial-authors-what-changed-in-trialsdef)
  - [What Stays the Same](#what-stays-the-same)
  - [Name Changes at a Glance](#name-changes-at-a-glance)
  - [Troubleshooting](#troubleshooting)

## Quick Checklist
1. Back up `external/mods/trials/`, then delete it.
2. Extract the Dojo into your Ikemen GO folder, so you have `external/mods/dojo/`.
3. Copy your `Trials.*`, `TrialsChar` and `TrialsStage` values from the old `config.ini` into the new one. `TrialsChar` is now called `TrialsDummy`; the old name is still read.
4. If you customised the look, copy your old `trialsmode.def` to `external/mods/dojo/dojo.def`, and your own `trials.sff` / `trials.snd` / `trials.air` to `dojo.sff` / `dojo.snd` / `dojo.air`.
5. Leave `save/trials.json` and your characters' `trials.def` files where they are.
6. Start the game and look at the console. The Dojo warns you there if the old folder is still installed.

## Remove the Old Module
Delete `external/mods/trials/` before you install the Dojo. Back it up first if you've edited anything in it.

You can't keep both installed. Ikemen GO loads every module under `external/mods/`, and the two would register the same `trials` menu item and the same `[Trials Pause Menu]`. Whichever loads last would break the other. If the Dojo finds `external/mods/trials/trials.lua` at startup, it prints this warning:

```
Dojo: external/mods/trials/trials.lua is still installed; remove its folder, the Dojo replaces it.
```

The same applies to the standalone Tutorial Mode module (`external/mods/tutorial/`), if you had that too.

## Install the Dojo
Extract the archive into your Ikemen GO folder. Everything lives in `external/mods/dojo/`:

| Trials Mode 1.x | Dojo | Notes |
|---|---|---|
| `trials.lua` | `dojo.lua` | The module itself. |
| `trials.zss` | `dojo.zss` | Loaded automatically. |
| `trialsmode.def` | `dojo.def` | The look of every mode. See [Carry Over a Customised Look](#carry-over-a-customised-look). |
| `trials.sff` | `dojo.sff` | The module's sprites. |
| `trials.snd`, `trials.air` (optional, not shipped) | `dojo.snd`, `dojo.air` | Still optional. |
| `+system.def` | `+system.def` | Now adds a **Dojo** submenu, not a single Trials Mode item, plus a `[Tutorial Pause Menu]`. |
| `config.ini` | `config.ini` | Same keys, plus new ones for the tutorial modes. |
| | `gametutorial.lua`, `gametutorial.def` | New: the Game Tutorial and its sample lessons. |

By default the main menu gains a **Dojo** submenu holding Trials, Game Tutorial and Character Guides. If you only want Trials, switch the others off in `config.ini`:

```ini
[Modes]
Trials           = on
SystemTutorial   = off
CharacterGuides  = off
CombinedTutorial = off
```

A mode that's off is hidden from every menu, even if a screenpack lists it.

## Carry Over Your Settings
Use the new `config.ini` and copy your values into it. Don't drop the old file in its place: the old file lacks the new sections, such as `[Modes]` and `SystemTutorial`, so the Game Tutorial would have no lessons to offer.

Every Trials key kept its name except `TrialsChar`, now `TrialsDummy` (the old name is still read, with a console reminder):

| Section | Keys |
|---|---|
| `[Config]` | `TrialsDummy` (was `TrialsChar`), `TrialsStage` |
| `[Options]` | `Trials.Advancement`, `Trials.Layout`, `Trials.ResetOnSuccess`, `Trials.Textboxes`, `Trials.TotalTimer`, `Trials.TrialTimer` |

There is one new Trials option, `Trials.Hints` (default `true`). It shows or hides a trial's hint, for trials that have one.

The module still rewrites `config.ini` when a player changes an option in the pause menu, and the comments are lost when it does. Keep a copy of the commented file if you want the legend.

See [Configuration](Configuration.md) for every key, old and new.

## Carry Over a Customised Look
If you never edited `trialsmode.def` or `trials.sff`, skip this step. The shipped `dojo.def` and `dojo.sff` look the same as before.

### Quickest: drop your old file in
Copy your `trialsmode.def` to `external/mods/dojo/dojo.def`. It works as it is:

- An old file has no `[Dojo]` section, so its `[Trials Mode]` section is used as the look of **every** mode, the tutorials included.
- Every old key name is still read (`trialtitle`, `trialsteps`, `trialsmenu`, `trialcounter`, ...).

To give the tutorials their own labels, add `.tutorial` keys to that section: copy the `*.tutorial` lines from the shipped `dojo.def` (`counter.text.tutorial = "Lesson %s of %t"`, ...). A key ending in `.tutorial` is used by the tutorials only, in place of the plain key. See [Per-Mode Keys](dojo.def-Options.md#per-mode-keys).

Two things to check:

- **Sprites.** If you made your own `trials.sff`, rename it `dojo.sff`. The shipped `dojo.sff` has a narrower tail sprite for the horizontal step readout (6552,2: 9px wide, was 16px). If your layout was tuned to the old sprite, keep your own file.
- **Sounds and actions.** Rename a `trials.snd` to `dojo.snd`, and a `trials.air` to `dojo.air`.

### Recommended: move your changes into the new layout
The shipped `dojo.def` has one section, **`[Dojo]`**, the look every mode shares. Positions, fonts, sprites, sounds and the list all go here.

A key that should differ between modes gets a `.trials` or `.tutorial` ending. Shipped, only the labels do this (`counter.text.trials = "Trial %s of %t"`, `counter.text.tutorial = "Lesson %s of %t"`, ...). A mode with no variant of a key uses the plain key.

To move across, take the keys you changed in your old file and put them into `[Dojo]`:

- Changes that should apply everywhere keep their name.
- Changes for Trials only, such as label text that should say "Trial", get `.trials` appended (`title.vertical.text.text.trials`).

The shipped file also uses shorter, mode-neutral key names. You don't have to rename your keys, because the old names still work in any section. If you do use both spellings for the same setting in one section, the new name wins.

| Trials Mode 1.x key | Dojo key |
|---|---|
| `trialslocalcoord` | `localcoord` |
| `trialslistdisplay` | `listdisplay` |
| `trialtitle.*` | `title.*` |
| `trialsteps.*` | `steps.*` |
| `trialcounter.*` | `counter.*` |
| `trialcounter.notrialsdata.*` | `counter.nodata.*` |
| `totaltrialtimer.*` | `totaltimer.*` |
| `currenttrialtimer.*` | `currenttimer.*` |
| `trialreset.*` | `reset.*` |
| `trialsmenu.*` | `menu.*` |

Every other key (`upcomingstep`, `currentstep`, `completedstep`, `glyphs`, `textbox`, `success`, `allclear`, `selscreenpalfx`, `fadein`, `fadeout`) is unchanged.
`trialsresetonsuccess` is no longer read from the def: Reset on Success is set by `Trials.ResetOnSuccess` in `config.ini`.

The new file also has blocks your old one won't have, for the new features: [`instructions`](dojo.def-Options.md#instructions), [`hint`](dojo.def-Options.md#hint), [`demo`, `demoprompt`, `demoonlyprompt`](dojo.def-Options.md#demonstration-elements), [`repcounter`](dojo.def-Options.md#repetition-counter), and the [locked rows](dojo.def-Options.md#menuitem) in the list. Without them, each feature falls back to built-in defaults when a trial uses it. Copy the blocks from the shipped `dojo.def` to style them for your screenpack.

## Screenpacks: Main Menu and Pause Menu

### Main menu
Trials Mode 1.x added a single `menu.itemname.trials = "Trials Mode"` item. The Dojo's `+system.def` adds a submenu instead:

```ini
menu.itemname.dojo = "Dojo"
menu.itemname.dojo.trials = "Trials"
menu.itemname.dojo.systemtutorial = "Game Tutorial"
menu.itemname.dojo.characterguides = "Character Guides"
menu.itemname.dojo.back = "Back"
```

If your screenpack's own `system.def` already lists `menu.itemname.trials`, that line still works. In that case, comment out the Dojo lines in `+system.def`, or remove `trials` from the submenu, so Trials isn't listed twice. Any of the Dojo's items can stand at the top level or in another submenu. See [Main Menu Entries](Installation.md#main-menu-entries).

### Pause menu
A screenpack's own `[Trials Pause Menu]` keeps working as it is. The shipped section still uses Trials Mode 1.x's itemnames (`trialslist`, `trialsopts`, `trialadvancement`, `trialslayout`, `nexttrial`, ...). Inside the module, both pause menus share one set of `tutorial*` itemnames, and `[Trials Pause Menu]`'s are renamed to those when the module loads, along with their `menu.valuename.*` labels. So a `[Trials Pause Menu]` may also use the `tutorial*` names.

An old section won't offer the new rows. To get them, use the shipped `[Trials Pause Menu]` in `+system.def`, or copy its lines into your own:

- **Show Instructions** (`trialsinstructions`). It only appears for a trial that has instruction pages.
- **Watch Demo** (`trialsdemo`). It only appears for a trial that has a demo, and never during a speedrun.
- **Restart Trial** (`trialsrestart`).
- **Hints** (`trialshints`), in the options submenu.
- **Record Demo / Record Dummy** (`trialsrecord`, `trialsrecorddummy`). They're authoring aids, only listed with `RecordDemo = true` in `config.ini`.

Chapter names can be relabelled with `menu.valuename.trialschapter_<id>`, and the All and Other filters with `trialschapter_all` and `trialschapter_other`. The `trialsdifficulty_*` labels are gone, along with difficulties.

Rows that would do nothing for the current trial are hidden automatically. Shipping them in your section costs nothing. See [Pause Menu Options](Pause-Menu-Options.md).

## Trial Authors: What Changed in trials.def
Existing `trials.def` files load as they are, `trial.` and `trialstep.` prefixes included. New files can drop the prefixes: inside a `[TrialDef]` section, `trial.hint` is just `hint` and `trialstep.1.text` is `step.1.text`. Trials now run on the same engine as the tutorials, though, so a few parsing rules are stricter or different:

- **Keys must be written in full.** Trials Mode used to accept any line that merely contained a key's name. A misspelt or abbreviated key is now ignored, so check the console for warnings.
- **A language suffix always wins.** If a step has both a plain and a language-suffixed version of its text, the suffixed one is now always used.
- **All `validforvarvalpairs` pairs are checked.** Trials Mode could ignore every pair after the first. A trial with several pairs might now be hidden where it used to show.
- **A hit step can follow a step that doesn't hit.** Before, such a step reset the trial to step 1 straight away, so a trial like "dash, then attack" couldn't be cleared. Combos that drop still reset exactly as before.
- **`guardmode` has two more values:** `afterhit` and `random`.
- **No `difficulty`.** Trials are grouped by `chapter =` only. A trial that still sets `difficulty` loads, with a console warning, and the key is ignored. To keep the old grouping, write `chapter = Beginner` (or Intermediate, and so on) in its place.
- **No `[Chapter]` or `[Tutorial]` sections.** Name a chapter with `chapter =` on its trials; gating is set in `config.ini` under `[Gating]`. A file that still has either section loads, with a console warning, and the section is skipped.

Trials can now also use everything the tutorials can. These are all optional, and a trial without them behaves as before:

- instruction pages shown before the trial starts (`page.N.*`);
- a hint (`hint`, `hintafter`);
- a demo the CPU performs (`demoscript`, `demoafter`), and scripted dummy routines (`dummyscript`);
- repetitions (`repeat`);
- chapters (`chapter`);
- blocking and blocked-move steps (`guard`, `isguarded`), and steps on the dummy's state (`p2stateno`);
- trials that open one at a time (`Trials = on` under `[Gating]` in `config.ini`).

With `RecordDemo = true` in `config.ini`, Record Demo in the pause menu captures your inputs and prints a ready-to-paste `demoscript = ...` line. See [Writing Trials and Lessons](Writing-Trials-And-Lessons.md) and [Demos and Dummy Scripts](Demos-And-Dummy-Scripts.md) for the full reference.

## What Stays the Same
- **Progress.** `save/trials.json` keeps its layout and location. Clears and best times carry over, and the pause menu's progress options still clear only Trials progress. The tutorial modes keep theirs separately, in `save/tutorial.json`.
- **Characters.** The `trials = trials.def` line in a character's def file is unchanged.
- **Game mode.** Trials still runs as the `trials` game mode, so anything keyed on it keeps working, such as a character's `gameMode = "trials"` checks or a `[Trials Pause Menu]`.
- **Select screen title.** `title.trials.text` in `[Select Info]` is unchanged.

## Name Changes at a Glance

| What | Trials Mode 1.x | Dojo |
|---|---|---|
| Module folder | `external/mods/trials/` | `external/mods/dojo/` |
| UI def | `trialsmode.def`, `[Trials Mode]` | `dojo.def`: `[Dojo]`, with `.trials` / `.tutorial` keys for what differs per mode |
| Sprites / sounds / actions | `trials.sff` / `.snd` / `.air` | `dojo.sff` / `.snd` / `.air` |
| Main menu | `trials` item, top level | `dojo` submenu holding `trials`, `systemtutorial`, `characterguides` |
| Dummy key | `TrialsChar` | `TrialsDummy` (old name still read) |
| Trial grouping | `trial.difficulty` | `chapter` |
| Console messages | | Prefixed `Dojo:` |

The game mode (`trials`), save file (`save/trials.json`), config keys (`TrialsStage`, `Trials.*`), char def key (`trials =`), pause section (`[Trials Pause Menu]`) and its itemnames are unchanged.

## Troubleshooting
- **Trials is listed twice, or the menu misbehaves.** The old `external/mods/trials/` folder is probably still installed; delete it. Or your screenpack lists `trials` itself as well as the Dojo submenu; see [Main menu](#main-menu).
- **The Game Tutorial says there are no lessons.** `SystemTutorial` is missing from `config.ini`, probably because an old config file was copied over the new one. Set it back to `SystemTutorial = external/mods/dojo/gametutorial.def`.
- **My custom look is gone.** The Dojo reads `dojo.def`, not `trialsmode.def`. Copy yours across under the new name (see [Carry Over a Customised Look](#carry-over-a-customised-look)).
- **The tutorials use my Trials labels.** Your `dojo.def` is an old `trialsmode.def`, so its `[Trials Mode]` is the shared look. Add the lesson labels to it as `.tutorial` keys, copied from the shipped `dojo.def`.
- **A trial that used to work no longer clears or no longer shows.** Check the console for warnings, then see [Trial Authors: What Changed in trials.def](#trial-authors-what-changed-in-trialsdef). An abbreviated key, or a second `validforvarvalpairs` pair that doesn't match, are the usual causes.
