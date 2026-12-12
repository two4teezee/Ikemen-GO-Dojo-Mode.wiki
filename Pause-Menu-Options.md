Pausing during a Dojo match opens the mode's own pause menu: **Trials** opens `[Trials Pause Menu]`, and the **Game Tutorial**, **Character Guides** and **Combined Tutorial** open `[Tutorial Pause Menu]`.
Both menus offer every feature in every mode; they differ only in their itemnames and labels ("Trial" or "Lesson").

https://github.com/user-attachments/assets/eb6d62d2-ecfe-4d47-b597-8a0f40c46978

https://github.com/user-attachments/assets/140c4ef1-34a6-43d8-95eb-02000f9ebaa7

## Contents
- [How the Pause Menus Are Registered](#how-the-pause-menus-are-registered)
- [Menu Items](#menu-items)
- [The Shipped Menus](#the-shipped-menus)
- [Value Labels](#value-labels)
- [Player Preferences and `config.ini`](#player-preferences-and-configini)
- [Position Reset](#position-reset)
- [Speedrun](#speedrun)
- [Progress](#progress)

## How the Pause Menus Are Registered

The Dojo's pause menus are **engine-native**. The engine turns any `system.def` section whose name matches `*pause*menu` into a pause menu, and opens the one named for the current game mode - `trials` or `tutorial` - so the `[Trials Pause Menu]` and `[Tutorial Pause Menu]` sections are the whole of the registration.

The module ships both sections in `external/mods/dojo/+system.def`. A screenpack customizes either menu by declaring the same section in its **own** `system.def` (copy it from `+system.def` and edit). There is nothing to change in `dojo.lua`.

Standard Ikemen menu styling (`menu.window`, `menu.item.font`, `menu.boxbg`, cursor sounds, etc.) is shared with the screenpack's `[Pause Menu]` / `[Menu Info]` unless overridden in the Dojo's sections. Cursor and confirm sounds always play from the screenpack's `system.snd`.

## Menu Items

Each section uses its own mode's itemnames: `trials*` ones in `[Trials Pause Menu]` (Trials Mode 1.x's, where a row already had one), `tutorial*` ones in `[Tutorial Pause Menu]`. `[Trials Pause Menu]` also accepts the `tutorial*` names.

| Trials itemname | Tutorial itemname | Label (Trials / tutorials) | What it does |
|---|---|---|---|
| `back` | `back` | Continue | Close the menu and resume. |
| `trialsinstructions` | `tutorialinstructions` | Show Instructions | Shows the current entry's [instruction pages](Writing-Trials-And-Lessons.md#pagentitle-and-pagentext) again. |
| `trialsdemo` | `tutorialdemo` | Watch Demo | The CPU performs the entry. See [Watch Demo](Demos-And-Dummy-Scripts.md#watch-demo). |
| `trialsrecord` | `tutorialrecord` | Record Demo | Records your inputs as a `demoscript`. See [Recording a Demo](Demos-And-Dummy-Scripts.md#recording-a-demo). |
| `trialsrecorddummy` | `tutorialrecorddummy` | Record Dummy | Records your inputs as a `dummyscript`. See [Recording a Dummy Script](Demos-And-Dummy-Scripts.md#recording-a-dummy-script). |
| `trialsrestart` | `tutorialrestart` | Restart Trial / Restart Lesson | Back to the first step and the start positions. |
| `trialslist` | `tutoriallist` | Trials List / Lesson List | Opens the [list](The-Dojo-Modes.md#the-list-screen). Picking an entry jumps to it, starts its progress over, and resets the pair. `.back` returns. |
| `nexttrial` | `tutorialnext` | Next Trial / Next Lesson | Advance to the next entry. Won't move onto a locked one. **Supported but commented out** in the shipped menus. |
| `previoustrial` | `tutorialprevious` | Previous Trial / Previous Lesson | Return to the previous entry. Supported but commented out by default. |
| `trialsopts` | `tutorialopts` | Trials Mode Options / Tutorial Options | Submenu holding the rows below. |
| `trialsspeedrun` | `tutorialspeedrun` | Speedrun Mode | On / Off. See [Speedrun](#speedrun). |
| `trialadvancement` | `tutorialadvancement` | Advancement | Auto-Advance / Repeat - whether a clear moves to the next entry or replays it (so a single entry can be drilled). |
| `trialresetonsuccess` | `tutorialresetonsuccess` | Reset on Success | Yes / No - puts both sides back at their start positions after each clear. |
| `trialslayout` | `tutoriallayout` | Layout | Vertical / Horizontal, switchable mid-match. |
| `trialstextboxes` | `tutorialtextboxes` | Textboxes | Show / Hide an entry's [textbox](Writing-Trials-And-Lessons.md#textbox). |
| `trialshints` | `tutorialhints` | Hints | Show / Hide an entry's [hint](Writing-Trials-And-Lessons.md#hint-and-hintafter). |
| `trialsprogress` | `tutorialprogress` | Clear Progress | Submenu: clear this character's records, or everything in the mode's save file. |
| `trialsclearcharprogress` | `tutorialclearcharprogress` | Clear This Character's Progress / Lessons | → `trialsclearcharconfirm` / `tutorialclearcharconfirm` ("Yes, Erase This Character") / `back` ("Cancel"). |
| `trialsclearprogress` | `tutorialclearprogress` | Clear All Progress | → `trialsclearconfirm` / `tutorialclearconfirm` ("Yes, Erase Everything") / `back` ("Cancel"). |
| `menuinput` | `menuinput` | Button Config | → Key Config / Joystick Config / Default. |
| `commandlist` | `commandlist` | Command List | The character's movelist. |
| `characterchange` | `characterchange` | Character Change | Return to character select (or, in a Game Tutorial without one, to the lesson list). |
| `exit` | `exit` | Exit | Leave the mode. |

Spacer rows (`menu.itemname.<path>.spacer = -`) draw a divider between groups.

### Rows That Hide Themselves

A row that would do nothing for the entry being played is left out of the menu automatically, so shipping every row in your section costs nothing:

- **Show Instructions** only appears for an entry that has pages.
- **Watch Demo** only appears for an entry that has a `demoscript`, and never during a Speedrun or in a demonstrations-only mode.
- **Trials List / Lesson List** is hidden during a Speedrun.
- **Record Demo** and **Record Dummy** only appear with [`RecordDemo = true`](Configuration.md#recorddemo), and never in a demonstrations-only mode.
- **Speedrun Mode** does nothing in a demonstrations-only mode, nor in a Game Tutorial whose lessons use different players or dummies.

## The Shipped Menus

The shipped `[Trials Pause Menu]`:

| Item name | Label |
|---|---|
| `back` | Continue |
| *(`trialsinstructions`)* | *(Show Instructions - commented out)* |
| `trialsdemo` | Watch Demo |
| `trialsrecord` | Record Demo |
| `trialsrecorddummy` | Record Dummy |
| *(`trialsrestart`)* | *(Restart Trial - commented out)* |
| `trialslist` | Trials List |
| `trialsopts` | Trials Mode Options |
| `trialsopts.trialsspeedrun` | Speedrun Mode |
| *(`trialsopts.nexttrial`, `trialsopts.previoustrial`)* | *(Next / Previous Trial - commented out)* |
| `trialsopts.trialadvancement` | Advancement |
| `trialsopts.trialresetonsuccess` | Reset on Success |
| `trialsopts.trialslayout` | Layout |
| `trialsopts.trialstextboxes` | Textboxes |
| `trialsopts.trialshints` | Hints |
| `trialsopts.trialsprogress` | Clear Trials Progress |
| `menuinput` | Button Config |
| `commandlist` | Command List |
| `characterchange` | Character Change |
| `exit` | Exit |

The shipped `[Tutorial Pause Menu]` follows the same layout with the `tutorial*` itemnames, labelled **Lesson List**, **Tutorial Options** and **Clear Tutorial Progress**. Its **Speedrun Mode** row is commented out by default.

Uncomment any of the commented rows in `+system.def` (or your screenpack's copy) to use them.

## Value Labels

The right-hand text for each toggle is set with `menu.valuename.*` in each section. `[Trials Pause Menu]`:

```ini
menu.valuename.trialadvancement_autoadvance = Auto-Advance
menu.valuename.trialadvancement_repeat = Repeat
menu.valuename.trialresetonsuccess_enabled = Yes
menu.valuename.trialresetonsuccess_disabled = No
menu.valuename.trialslayout_vertical = Vertical
menu.valuename.trialslayout_horizontal = Horizontal
menu.valuename.trialstextboxes_show = Show
menu.valuename.trialstextboxes_hide = Hide
menu.valuename.trialshints_show = Show
menu.valuename.trialshints_hide = Hide
menu.valuename.trialsspeedrun_enabled = On
menu.valuename.trialsspeedrun_disabled = Off
menu.valuename.trialsclearprogress_ready =
menu.valuename.trialsclearprogress_cleared = Cleared
```

`[Tutorial Pause Menu]` uses the same names with `tutorial` in place of `trial` / `trials` (`tutorialadvancement_autoadvance`, `tutoriallayout_vertical`, `tutorialhints_show`, ...).

### Chapter Labels

The [chapter](Writing-Trials-And-Lessons.md#chapter) filter on the list takes its names from the same sections:

```ini
; [Trials Pause Menu]
menu.valuename.trialschapter_all = All
menu.valuename.trialschapter_other = Other

; [Tutorial Pause Menu]
menu.valuename.tutorialchapter_all = All
menu.valuename.tutorialchapter_other = Other
menu.valuename.tutorialchapter_movement = Movimiento
```

- `_all` is every entry; `_other` collects the entries that declare no chapter.
- A chapter is shown under its own name. To translate or rename one, add `menu.valuename.trialschapter_<id>` or `menu.valuename.tutorialchapter_<id>`, where the id is the chapter's name in lowercase with anything other than letters and digits turned into `_` (`Advanced Movement` → `advanced_movement`).

> [!NOTE]
> The `trialsdifficulty_*` labels of Trials Mode 1.x are gone, along with difficulty tiers. Use chapters instead.

## Player Preferences and `config.ini`

**Advancement**, **Reset on Success**, **Layout**, **Textboxes** and **Hints** - plus the two timer toggles - are **player preferences**, but you can set their defaults for your game:

- The values shipped in `config.ini`'s [`[Options]`](Configuration.md#options) are the defaults; edit them to set yours.
- The moment the player changes one in the pause menu, the choice is written to `external/mods/dojo/config.ini`.
- That file wins on the next launch.
- Trials (`Trials.*`) and the tutorial modes (`Tutorial.*`) each keep their own.

```ini
[Options]
Trials.Advancement    = autoadvance   ; autoadvance | repeat
Trials.Layout         = vertical      ; vertical | horizontal
Trials.ResetOnSuccess = false         ; true | false
Trials.Textboxes      = show          ; show | hide
Trials.Hints          = true          ; true | false
Trials.TotalTimer     = true          ; true | false - show the run timer
Trials.TrialTimer     = true          ; true | false - show the current trial's timer

Tutorial.Advancement    = autoadvance
Tutorial.Layout         = vertical
Tutorial.ResetOnSuccess = false
Tutorial.Textboxes      = show
Tutorial.Hints          = true
Tutorial.TotalTimer     = true
Tutorial.LessonTimer    = true
```

> [!NOTE]
> The module **rewrites** `config.ini` whenever a preference changes, so any comments you add to it are lost.
> The `[Modes]`, `[Config]` and `[Gating]` keys are never changed by the pause menu, and their values are kept when the file is rewritten.

**Speedrun is the exception** - it is never written to `config.ini`. See below.

## Position Reset

During a match the player can put the player and dummy back at the entry's start positions (or centre stage) with the reset key combination (`d + w` by default).
A reset also restarts the dummy's [`dummyscript`](Writing-Trials-And-Lessons.md#dummyscript) from the top.
This is configured in `dojo.def` via `reset.enabled` and `reset.buttonpress`; see [dojo.def Options](dojo.def-Options.md#reset-enable-and-reset-reminder).

## Speedrun

Speedrun is a run at every entry, in order, against the clock. Turning it on from the pause menu:

- takes the **list** off the pause menu, so no entry can be skipped;
- holds **Advancement** at Auto-Advance, since Repeat would stall a run;
- restarts from the first entry with the total timer running;
- skips instruction pages (they can still be opened from the pause menu);
- hides **Watch Demo**.

With Speedrun on, loading into a match skips the list and starts on the first entry. Clearing every entry in one uninterrupted run records the total as that character's best run time; jumping to an entry or restarting one voids the run, so a run only counts if it was played straight through. Individual clears and best times are recorded during a speedrun exactly as they are outside one.

The best run time is shown beside the Speedrun item in the pause menu once there is one.

Speedrun is **not saved**: it belongs to the sitting it was started in, and turns itself off whenever the player returns to the character select screen - via Character Change, the end of a match, or leaving the mode. Recorded clears and best run times are of course kept.

> [!NOTE]
> In the tutorial modes, Speedrun ships commented out in `[Tutorial Pause Menu]`. In the Game Tutorial, it records a single game-wide best time, and is unavailable when the lessons use different players or dummies (a run can't span a match reload). It is never available in a demonstrations-only mode.

## Progress

Each [mode family](The-Dojo-Modes.md#mode-families) has its own save file, next to the engine's own save data, written the moment something is cleared:

- **Trials:** `save/trials.json`, as in Trials Mode 1.x.
- **The tutorial modes:** `save/tutorial.json`.

For each entry it records whether it has been cleared and the best time; for each character it also records the best full-run time from Speedrun.

```json
{
  "version": 1,
  "chars": {
    "chars/kfm_zss/kfm_zss.def": {
      "trials": {
        "KFM's First Trial": { "cleared": true, "besttime": 214 }
      },
      "speedrun": { "cleared": true, "besttime": 4820 }
    }
  }
}
```

`save/tutorial.json` keeps a character's records under `lessons` rather than `trials`. It also holds the game-wide lessons and the Game Tutorial's speedrun:

```json
{
  "version": 1,
  "chars": {
    "chars/kfm_zss/kfm_zss.def": {
      "lessons": { "Kung Fu Palm": { "cleared": true, "besttime": 180 } }
    }
  },
  "system": {
    "external/mods/dojo/gametutorial.def": {
      "lessons": { "Walking": { "cleared": true, "besttime": 95 } }
    }
  },
  "game": { "speedrun": { "cleared": true, "besttime": 3105 } }
}
```

- Characters are keyed by their **def path**, so renaming a character's display name keeps its progress.
- Entries are keyed by the name in `[TrialDef, <name>]` or `[Lesson, <name>]`, so they can be reordered, added or removed without losing anything. Two with the same name in one file are told apart as `Name` and `Name #2`. Renaming one starts a fresh record and leaves the old one orphaned, which is harmless.
- **Game-wide lessons** are recorded once for everyone, keyed by their file. Clearing "Walking" with one character clears it for all, in every tutorial mode.
- Times are in **ticks** (60 to the second).
- Deleting a save file resets that family's progress. **Clear This Character's Progress** and **Clear All Progress** in the pause menu do the same from in-game, each behind a confirmation step, and only for the family being played.
