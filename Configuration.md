The Dojo's behaviour is set in `external/mods/dojo/config.ini`: which modes are on, which characters and stage each mode loads, where the game-wide lessons live, which files open one entry at a time, and the player's saved preferences.

The look of the modes is set elsewhere, in [`dojo.def`](dojo.def-Options.md), and the pause menus in [`+system.def`](Pause-Menu-Options.md).

> [!WARNING]
> The module **rewrites** `config.ini` the moment a player changes a preference in the pause menu, and the comments in the file are lost when it does.
> Your values in every section are kept. Keep a copy of the commented file if you want the legend.

## Contents
- [`[Modes]`](#modes)
- [`[Config]`](#config)
- [`[Gating]`](#gating)
- [`[Options]`](#options)
- [The Shipped File](#the-shipped-file)

## `[Modes]`

Switches each mode `on` or `off`.

| Key | Mode | Shipped |
|---|---|---|
| `Trials` | [Trials](The-Dojo-Modes.md#trials) (`trials`) | `on` |
| `SystemTutorial` | [Game Tutorial](The-Dojo-Modes.md#game-tutorial) (`systemtutorial`) | `on` |
| `CharacterGuides` | [Character Guides](The-Dojo-Modes.md#character-guides) (`characterguides`) | `on` |
| `CombinedTutorial` | [Combined Tutorial](The-Dojo-Modes.md#combined-tutorial) (`combinedtutorial`) | `off` |

- `off`, `0`, `false` and `no` mean off; anything else means on. A mode left out of `[Modes]` is on.
- A mode that is off is hidden from every menu, even when the screenpack's `system.def` lists it.
- When every mode of a [family](The-Dojo-Modes.md#mode-families) is off, the module doesn't read that family's files at all.

Example - Trials only, as in Trials Mode 1.x:

```ini
[Modes]
Trials           = on
SystemTutorial   = off
CharacterGuides  = off
CombinedTutorial = off
```

## `[Config]`

Set by hand; the pause menu never changes these keys.
Characters are written the way `select.def` lists them (e.g. `kfm` or `kfm/kfm.def`), and stages as def paths (e.g. `stages/stage0.def`).

- A character that isn't in `select.def` is still loaded, but it is left out of random select - as the engine does for `TrainingChar`.
- A path that can't be loaded prints a warning. The mode then falls back to the select screen (for a character) or the default stage (for a stage).
- These settings are independent of training mode's `TrainingChar` and `TrainingStage`.

#### TrialsDummy
> The character always loaded as the dummy (P2) in Trials.
>> TrialsDummy = *character* (string)<br>
>
> When it is set, P2's pick is skipped. Blank: picked on the select screen.
> Formerly `TrialsChar`, which is still read (with a console reminder to rename it).

#### TrialsStage
> The stage always used in Trials.
>> TrialsStage = *stage_def_path* (string)<br>
>
> When it is set, stage select is skipped, and this stage is used even if the dummy's `select.def` entry names a `stage`. Blank: picked on the select screen.

#### TutorialDummy
> The dummy (P2) in every tutorial mode.
>> TutorialDummy = *character* (string)<br>
>
> Blank: picked on the select screen - or, in a Game Tutorial without a select screen, a mirror of P1.
> A game-wide lesson can override it with [`dummychar`](Writing-Trials-And-Lessons.md#dummychar).
> Formerly `TutorialChar`, which is still read.

#### TutorialPlayerChar
> **Game Tutorial only.** The character P1 plays the game-wide lessons with.
>> TutorialPlayerChar = *character* (string)<br>
>
> Ships as `kfm_zss`, so the Game Tutorial opens straight on its lesson list.
> A lesson can override it with [`playerchar`](Writing-Trials-And-Lessons.md#playerchar).
> Blank, or a character that can't be loaded: P1 is picked on the select screen before the lesson list.

#### TutorialStage
> The stage always used in every tutorial mode.
>> TutorialStage = *stage_def_path* (string)<br>
>
> Blank: picked on the select screen.

#### SystemTutorial
> The game-wide lesson files that make up the Game Tutorial.
>> SystemTutorial = *path_1*, *path_2*, ... (comma-separated strings)<br>
>
> Paths are relative to the Ikemen GO folder. Ships as `external/mods/dojo/gametutorial.def`.
> Several files can be listed; their lessons are offered in file order.
> A file that can't be read is reported in the console and skipped.
> Lessons narrowed with [`showforchars`](Writing-Trials-And-Lessons.md#showforchars) are character content: Character Guides offers them to the characters they name, and the Game Tutorial leaves them out.
> Blank: character lessons only.

Example:

```ini
SystemTutorial = external/mods/dojo/gametutorial.def, data/tutorial/advanced.def
```

#### RecordDemo
> **For authors.** Adds **Record Demo** and **Record Dummy** to the pause menus of every Dojo mode.
>> RecordDemo = *bool* (bool)<br>
>
> `true` or `false` (shipped `false`).
> Your inputs are printed as a `demoscript` / `dummyscript` line and saved to `save/dojo_demo.txt`.
> See [Recording a Demo](Demos-And-Dummy-Scripts.md#recording-a-demo). Leave it `false` when shipping.

#### GameTutorialDemonstrationsOnly
> Turns the Game Tutorial into a walkthrough the player watches rather than plays.
>> GameTutorialDemonstrationsOnly = *bool* (bool)<br>
>
> `true` or `false` (shipped `false`). Every lesson needs a `demoscript`.
> See [Demonstrations Only](Demos-And-Dummy-Scripts.md#demonstrations-only).

#### CharacterGuidesDemonstrationsOnly
> The same, for Character Guides.
>> CharacterGuidesDemonstrationsOnly = *bool* (bool)<br>
>
> `true` or `false` (shipped `false`).
> The Combined Tutorial is demonstrations-only only when both this and `GameTutorialDemonstrationsOnly` are `true`.

> [!NOTE]
> The older single `TutorialDemonstrationsOnly` key is still read, for either of the two keys left out.

## `[Gating]`

Opens a source's files one entry at a time: each entry is locked until the one before it, from the same file, has been cleared. See [Gating](The-Dojo-Modes.md#gating).
`on` or `off` per source; a source left out is `off`.

| Key | Files it applies to | Shipped |
|---|---|---|
| `Trials` | Character trial files (`trials = trials.def`). | `off` |
| `SystemTutorial` | The game-wide lesson files in [`SystemTutorial`](#systemtutorial). | `on` |
| `CharacterGuides` | Character lesson files (`tutorial = tutorial.def`). | `off` |

The Combined Tutorial follows the setting of the file each lesson came from.

## `[Options]`

The **player preferences**. Each is prefixed `Trials.` (for Trials) or `Tutorial.` (for every tutorial mode), so the two families keep their own.
The values shipped are the defaults; edit them to set your game's defaults. The moment the player changes one in the pause menu, the choice is written back here, and that value wins on the next launch.

| Key | Values | Description |
|---|---|---|
| `Advancement` | `autoadvance`, `repeat` | On a clear, move to the next entry or replay it. |
| `Layout` | `vertical`, `horizontal` | How the steps are arranged on screen. Switchable mid-match. |
| `ResetOnSuccess` | `true`, `false` | Put both sides back at their start positions after each clear (except the last one), with the [`fadein` / `fadeout`](dojo.def-Options.md#fadein--fadeout) of `dojo.def`. |
| `Textboxes` | `show`, `hide` | Show an entry's [`textbox`](Writing-Trials-And-Lessons.md#textbox), where it has one. |
| `Hints` | `true`, `false` | Show an entry's [`hint`](Writing-Trials-And-Lessons.md#hint-and-hintafter) once the player has failed `hintafter` times. |
| `TotalTimer` | `true`, `false` | Show the run timer. |
| `TrialTimer` | `true`, `false` | Trials: show the current trial's timer. |
| `LessonTimer` | `true`, `false` | Tutorials: show the current lesson's timer. |

**Speedrun is never saved** - see [Speedrun](Pause-Menu-Options.md#speedrun).

## The Shipped File

```ini
[Modes]
Trials = on
SystemTutorial = on
CharacterGuides = on
CombinedTutorial = off

[Config]
TrialsDummy =
TrialsStage =
TutorialPlayerChar = kfm_zss
TutorialDummy = kfm_zss
TutorialStage = stages/stage0.def
SystemTutorial = external/mods/dojo/gametutorial.def
GameTutorialDemonstrationsOnly = false
CharacterGuidesDemonstrationsOnly = false
RecordDemo = false

[Gating]
Trials = off
SystemTutorial = on
CharacterGuides = off

[Options]
Trials.Advancement = autoadvance
Trials.Layout = vertical
Trials.ResetOnSuccess = false
Trials.Textboxes = show
Trials.Hints = true
Trials.TotalTimer = true
Trials.TrialTimer = true

Tutorial.Advancement = autoadvance
Tutorial.Layout = vertical
Tutorial.ResetOnSuccess = false
Tutorial.Textboxes = show
Tutorial.Hints = true
Tutorial.TotalTimer = true
Tutorial.LessonTimer = true
```
