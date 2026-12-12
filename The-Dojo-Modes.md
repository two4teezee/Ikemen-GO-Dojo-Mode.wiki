The Dojo adds four game modes to Ikemen GO, all running on one shared core.
Each one reads [trials or lessons](Writing-Trials-And-Lessons.md), checks the player's actions against their steps, and saves progress - they differ in **where their content comes from** and **who the player is**.

| Mode | Main-menu itemname | Content | P1 | P2 (dummy) |
|---|---|---|---|---|
| [Trials](#trials) | `trials` | The character's `trials.def` | Picked on the select screen | [`TrialsDummy`](Configuration.md#trialsdummy), or picked |
| [Game Tutorial](#game-tutorial) | `systemtutorial` | Game-wide lesson files from [`SystemTutorial`](Configuration.md#systemtutorial) | `playerchar`, else [`TutorialPlayerChar`](Configuration.md#tutorialplayerchar), else picked | `dummychar`, else [`TutorialDummy`](Configuration.md#tutorialdummy), else picked, else a mirror of P1 |
| [Character Guides](#character-guides) | `characterguides` | The character's `tutorial.def`, plus game-wide lessons narrowed to it | Picked on the select screen | [`TutorialDummy`](Configuration.md#tutorialdummy), or picked |
| [Combined Tutorial](#combined-tutorial) | `combinedtutorial` | Game-wide lessons and the character's own, in one list | Picked on the select screen | [`TutorialDummy`](Configuration.md#tutorialdummy), or picked |

Any mode can be switched off in [`config.ini`'s `[Modes]`](Configuration.md#modes); a mode that is off is hidden from every menu.
By default, the module's `+system.def` adds a **Dojo** submenu at the end of the main menu holding Trials, Game Tutorial and Character Guides (see [Installation](Installation.md#main-menu-entries) to place them elsewhere).

Here is an example of the Dojo in action, using the templates provided in the readme with the [Ikemen GO base assets](https://github.com/ikemen-engine/Ikemen_GO-Elecbyte-Screenpack).

https://github.com/user-attachments/assets/c0d08e4e-ea2b-4c0e-bd4c-ca88552f112c

## Contents
- [Trials](#trials)
- [Game Tutorial](#game-tutorial)
- [Character Guides](#character-guides)
- [Combined Tutorial](#combined-tutorial)
- [Mode Families](#mode-families)
- [The List Screen](#the-list-screen)
- [Gating](#gating)
- [During a Match](#during-a-match)

## Trials

Per-character combo trials, the mode Trials Mode 1.x shipped as.

- The player picks a character on the select screen. Characters with no `trials =` file are greyed out with [`selscreenpalfx`](dojo.def-Options.md#selscreenpalfx).
- The dummy and the stage are picked on the select screen, unless [`TrialsDummy`](Configuration.md#trialsdummy) or [`TrialsStage`](Configuration.md#trialsstage) fixes them.
- The trial list then appears according to [`listdisplay`](dojo.def-Options.md#listdisplay), and play starts on the picked trial.
- Trials runs as the `trials` game mode, so a character's `gameMode = "trials"` checks keep working, and its pause menu is `[Trials Pause Menu]`.
- Progress is saved to `save/trials.json`.

Trials can use every feature the tutorials can - instruction pages, hints, demos, repetitions, scripted dummies, chapters and gating - but none of them are required: a trial that is just a list of steps behaves exactly as it did in Trials Mode 1.x.

## Game Tutorial

Lessons about your **game's** systems, such as movement, offence and defence, written once in a game-wide file rather than per character.

- Content comes from the files listed in [`SystemTutorial`](Configuration.md#systemtutorial). The module ships `external/mods/dojo/gametutorial.def`, eight lessons in two chapters (Movement and Defence) that work with any MUGEN-standard character, so the Game Tutorial has something to play straight away.
- When [`TutorialPlayerChar`](Configuration.md#tutorialplayerchar) is set (it ships as `kfm_zss`), the Game Tutorial opens straight on its lesson list - no select screen. When it is blank, P1 is picked on the select screen first.
- Each lesson can force its own player and dummy with [`playerchar`](Writing-Trials-And-Lessons.md#playerchar) and [`dummychar`](Writing-Trials-And-Lessons.md#dummychar). When the next lesson needs a different pair from the one loaded, the match reloads with it.
- Without any dummy set or picked, P2 is a mirror of P1.
- Lessons narrowed to certain characters with [`showforchars`](Writing-Trials-And-Lessons.md#showforchars) are left out of the Game Tutorial; they belong to Character Guides.
- Game-wide lessons are recorded **once for everyone**: clearing "Walking" with one character clears it for all, in every tutorial mode.
- The Game Tutorial can be made [demonstrations-only](Demos-And-Dummy-Scripts.md#demonstrations-only), and its lessons are [gated](#gating) by default.

## Character Guides

Lesson plans that teach **one character**: their specials, their combos, and the way they are meant to be played.

- Content comes from the character's `tutorial =` file, plus any game-wide lessons that name the character with [`showforchars`](Writing-Trials-And-Lessons.md#showforchars).
- On the select screen, only characters that have lessons to offer are left ungreyed.
- The dummy and stage come from [`TutorialDummy`](Configuration.md#tutorialdummy) and [`TutorialStage`](Configuration.md#tutorialstage), or are picked.
- Character Guides can be made [demonstrations-only](Demos-And-Dummy-Scripts.md#demonstrations-only) independently of the Game Tutorial.

## Combined Tutorial

The Game Tutorial and Character Guides in a single list: after the select screen, the player sees every game-wide lesson that applies to the character, followed by the character's own lessons.

- Off by default. Turn it on with `CombinedTutorial = on` under [`[Modes]`](Configuration.md#modes), and add `combinedtutorial` to the main menu (the line is shipped commented out in `+system.def`).
- Game-wide lessons without `showforchars` are offered to every character; narrowed ones only to the characters they name.
- Each lesson follows the [gating](#gating) setting of the file it came from.
- It is demonstrations-only only when **both** the Game Tutorial and Character Guides are.

## Mode Families

The four modes come in two **families**, and the family decides which settings, labels, pause menu and save file a mode uses:

| | Trials family | Tutorial family |
|---|---|---|
| Modes | Trials | Game Tutorial, Character Guides, Combined Tutorial |
| Game mode | `trials` | `tutorial` |
| Pause menu section | `[Trials Pause Menu]` | `[Tutorial Pause Menu]` |
| Player preferences (`config.ini [Options]`) | `Trials.*` | `Tutorial.*` |
| Per-mode `dojo.def` keys | `.trials` | `.tutorial` |
| Save file | `save/trials.json` | `save/tutorial.json` |
| Default labels | "Trial", "Trial Selection" | "Lesson", "Lessons" |

When every mode of a family is off in [`[Modes]`](Configuration.md#modes), the Dojo doesn't read that family's files at all.

## The List Screen

After choosing a character, the player picks a trial or lesson from a list.
When the list appears is set by [`listdisplay`](dojo.def-Options.md#listdisplay) in `dojo.def` (or `listdisplay.trials` / `listdisplay.tutorial` to differ per family):

- `select` - between stage select and the fight. Pressing cancel on this list goes back one step: to stage select, or to P2's pick when the stage is fixed.
- `start` - once the match is up, over the frozen pair.
- `off` - no list; the match starts on the first entry.

The same list is always available mid-match from the pause menu's **Trials List** / **Lesson List**.

On the list:

- **Chapters.** When any entry declares a [`chapter`](Writing-Trials-And-Lessons.md#chapter), left and right step through the filters: **All**, each chapter, and **Other**. The banner shows how many of the filter's entries are cleared, and what percentage.
- **Status.** Each row is marked cleared, uncleared or locked, with its best time.
- **Cursor.** The cursor starts on the first entry not yet cleared.
- **The current entry** is highlighted while one is being played.

Every part of the list - rows, cursor, highlight bar, filter banner, markers, best times, scroll arrows, and per-chapter colours - is styled in the [`menu`](dojo.def-Options.md#list-menu-menu-options) block of `dojo.def`.

> [!NOTE]
> Characters whose entries use [`showforvarvalpairs`](Writing-Trials-And-Lessons.md#showforvarvalpairs) always get the `start` list, since their groove or mode can't be read before the match.

## Gating

Gating opens a file's entries **one at a time**: each entry is locked until the one before it, from the same file, has been cleared.
Locked entries are shown in the list (marked **LOCKED**) but can't be picked, and **Next** in the pause menu won't move onto one.

Gating is set per **source** in `config.ini`, under [`[Gating]`](Configuration.md#gating):

| Key | Applies to | Shipped |
|---|---|---|
| `Trials` | Character trial files | `off` |
| `SystemTutorial` | Game-wide lesson files | `on` |
| `CharacterGuides` | Character lesson files | `off` |

The Combined Tutorial follows the setting of the file each lesson came from. Demonstrations-only modes ignore gating.

## During a Match

While a trial or lesson is up:

- The **steps** are drawn in the vertical layout (step text plus input glyphs) or the horizontal layout (glyphs in a row of boxes, in the style of KOF XIV). The player can switch between them from the pause menu.
- Steps light up as **upcoming**, **current** and **completed** as the player works through them.
- A **counter** and two **timers** (the run and the current entry) are shown, along with a reminder of the **reset** key (`d + w` by default), which puts both sides back at their start positions.
- Instruction **pages**, a **textbox**, a **hint**, a **repetition counter**, a **demo prompt** and the **SUCCESS** / **ALL CLEAR** banners appear as the entry calls for them.
- The pause menu offers the list, restart, instructions, demos, player preferences, Speedrun and progress management - see [Pause Menu Options](Pause-Menu-Options.md).
