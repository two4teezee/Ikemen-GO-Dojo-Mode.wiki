Trials Mode is a drop-in module. Everything it needs lives in `external/mods/trials/`, and Ikemen GO automatically loads any module placed in that folder.

> [!NOTE]
> The current release is tested against Ikemen GO nightly `v1.0.0-nightly-20260124`.
> For older Ikemen GO builds, check the releases tab for a compatible release of Trials Mode.

## Installation Steps

1. **Extract the archive into your Ikemen GO directory.** You should see new content under `./external/mods/trials/`. Because the engine auto-loads modules from `external/mods/`, `trials.lua` registers itself on launch, inserts `external/mods/trials/trials.zss` into the common states, and loads its own `trialsmode.def` and `config.ini`. There is nothing to add to `save/config.ini`.
2. **(Recommended) Merge `+system.def` into your screenpack's `system.def`.** This adds the main-menu entry (`[Title Info]` / `[Select Info]`) and the `[Trials Pause Menu]` section that the engine turns into the in-match pause menu. Instructions and the exact text to copy are in `external/mods/trials/+system.def`. If you skip this step, uncomment the `menu.itemname.trials` line in `+system.def` to append Trials Mode to the end of the main menu instead.
3. **(Optional) Customize the look and feel.** Edit `external/mods/trials/trialsmode.def` to reposition or restyle any UI element. Drop sprites into the bundled `trials.sff` (or into your screenpack's `system.sff`), and sounds into an optional `trials.snd` beside `trials.lua` (or into your screenpack's `system.snd`). Both `trials.sff` and `trials.snd` are auto-detected when present.
4. **Create trials for your character(s).** As a starting point, use the templates in the [module readme](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/README.md) to create a `trials.def` file, and add `trials = trials.def` under `[Files]` in the character's `.def` (see [Creating A Trials Definition File](Creating-A-Trials-Definition-File.md)). A sample `trials.def` and matching `.def` edit for `kfm_zss` are provided in the readme. You can also find community trials files [here](https://github.com/two4teezee/Ikemen-GO-Sample-Trials-Definition-Files).
5. **Share your trials definition files with others!**

## What's in `external/mods/trials/`

| File | Role |
|---|---|
| `trials.lua` | The module itself - the only file the engine loads directly. Parses each character's `trials.def`, checks trial steps against match state, draws the Trial Select and pause menus, and reads/writes `config.ini` and `save/trials.json`. You will not need to edit this. |
| `trialsmode.def` | The mode's own UI configuration (named `system.def` before 1.1), loaded by `trials.lua` (not by the screenpack). Everything under `[Trials Mode]`: title text, layout, Trial Select banner and rows, glyph/anim wiring, textbox styling. This is the file you edit to change how Trials Mode looks. |
| `+system.def` | The hand-off into the *screenpack's* menus. Provides the main-menu entry and the `[Trials Pause Menu]` section, plus instructions for merging into the screenpack's own `system.def`. |
| `config.ini` | Per-install settings. `[Config]` holds the [default character and stage](#default-character-and-stage) (`TrialsChar`, `TrialsStage`), which you set by hand. `[Options]` holds player preferences (Advancement, Layout, Reset on Success, Textboxes, timers). The module rewrites the file the moment a preference changes in the pause menu. Your `[Config]` values are kept, but any comments you add are lost. |
| `trials.zss` | Engine-side state and helper functions the mode depends on (camera framing, dummy/player repositioning, button-jam handling). Loaded automatically by `trials.lua`. |
| `trials.sff` | The mode's bundled sprite sheet, auto-detected on load. Supplies default art so the mode looks right even if the screenpack's `system.sff` carries no matching sprites. |
| `README.md` / `LICENSE` | Reference documentation and the GNU LGPL v2.1 license text. |
| *(not shipped)* `trials.snd` | Optional. Drop one in beside `trials.lua` and every `snd` parameter in the module's `trialsmode.def` is read from it instead of the screenpack's `system.snd`. Auto-detected. |
| *(not shipped)* `trials.air` | Optional. An additional source for `anim` definitions used by the mode, sitting between the screenpack's def and the module's `trialsmode.def`. |

### Where sprites and sounds come from

- **Sprites.** Every `spr` and `anim` parameter is resolved out of the module's bundled `trials.sff` when one sits beside `trials.lua`, and out of the screenpack's `system.sff` when it does not. The module ships a `trials.sff` and it is auto-detected on load - there is no `trialsbgdef` pointer to set.
- **Anim definitions** anims can be declared at the bottom of the module `trialsmode.def` or in `trials.air`.
- **Sounds.** Every `snd` parameter in this file (`success.snd`, `allclear.snd`) is resolved out of an optional `trials.snd` beside `trials.lua`, and out of the screenpack's `system.snd` when there is none. The module ships **no** `trials.snd`, so out of the box those sounds come from the screenpack; drop one in and it is detected on load exactly as `trials.sff` is. It is the whole file that switches, not one sound at a time: once a `trials.snd` is present, a `group,number` missing from it plays nothing rather than falling back to `system.snd`.
- **Pause menu sounds** (`cursor.move`, `cursor.done`, `enter`, `cancel`) are read from the screenpack's `[Trials Pause Menu]` / `[Pause Menu]` section and always play from `system.snd`, so the menu answers like every other menu in the screenpack.

## Default Character and Stage

By default, the player picks the dummy (P2) and the stage on the select screen. 
To force either one, set it in the `[Config]` section of `external/mods/trials/config.ini`. 
This works like training mode's `TrainingChar` and `TrainingStage`.

```ini
[Config]
TrialsChar  = kfm
TrialsStage = stages/stage0.def
```

- **`TrialsChar`** is the dummy, written the way `select.def` lists it (e.g. `kfm` or `kfm/kfm.def`). When it is set, P2's pick is skipped. A character that is not in `select.def` still loads, but it is left out of random select.
- **`TrialsStage`** is a stage def path. When it is set, stage select is skipped, and this stage is used even if the dummy's `select.def` entry names a `stage`.
- Leave either one blank to pick it on the select screen.
- If a path fails to load, a warning is printed. The mode then falls back to the select screen (for the character) or to the default stage (for the stage).

The pause menu never changes these keys.

> [!NOTE]
> Trials Mode no longer reads the engine's `TrainingChar` / `TrainingStage`. Use `TrialsChar` / `TrialsStage` instead.

## Upgrading from 1.0

- **`system.def` is now `trialsmode.def`.** If you edited `external/mods/trials/system.def`, rename it to `trialsmode.def` or move your edits into the new file. Only the name changed, not the contents.
- **`TrainingChar` / `TrainingStage` no longer apply to Trials.** Set [`TrialsChar` / `TrialsStage`](#default-character-and-stage) in the module's `config.ini` instead.
- **Jump modes with a button jam now do jump attacks.** A jump [`trial.dummymode`](Creating-A-Trials-Definition-File.md#trialdummymode) combined with [`trial.dummybuttonjam`](Creating-A-Trials-Definition-File.md#trialdummybuttonjam) now presses the button once per jump, instead of on a timer. Check any existing trials that rely on the old behaviour.
