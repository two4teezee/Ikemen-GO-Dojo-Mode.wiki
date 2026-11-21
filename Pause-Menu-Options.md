Pausing a Trials match opens the mode's own pause menu.

https://github.com/user-attachments/assets/eb6d62d2-ecfe-4d47-b597-8a0f40c46978

https://github.com/user-attachments/assets/140c4ef1-34a6-43d8-95eb-02000f9ebaa7

## How the Pause Menu Is Registered

The Trials pause menu is **engine-native**. The engine turns any `system.def` section whose name matches `*pause*menu` into a pause menu, and opens the one named for the current game mode - so the `[Trials Pause Menu]` section is the whole of the registration.

The module ships that section in `external/mods/trials/+system.def`. A screenpack customizes the menu by declaring the same `[Trials Pause Menu]` section in its **own** `system.def` (copy it from `+system.def` and edit). There is nothing to change in `trials.lua` - the old `motif.setBaseTrialsInfo()` hook is gone, as is the `[Trials Info]` / `[Trial_Info]` block that used to live in the mode's `system.def`.

Standard Ikemen menu styling (`menu.window`, `menu.item.font`, `menu.boxbg`, cursor sounds, etc.) is shared with the screenpack's `[Pause Menu]` / `[Menu Info]` unless overridden in `[Trials Pause Menu]`. Cursor and confirm sounds always play from the screenpack's `system.snd`.

## Menu Structure

The default menu shipped in `+system.def`:

| Item name | Label | Purpose |
|---|---|---|
| `back` | Continue | Close the menu and resume. |
| `trialslist` | Trials List | Open the drawn [Trial Select](trialsmode.def-Options.md#trial-select-menu-trialsmenu-options) menu. Selecting a trial jumps to it, starts its progress over, and recenters the pair. `trialslist.back` returns. |
| `trialsopts` | Trials Mode Options | Submenu, below. |
| `trialsopts.trialsspeedrun` | Speedrun Mode | On / Off. See [Speedrun](#speedrun). The character's best run time is shown beside this item once they have one. |
| `trialsopts.nexttrial` | *(Next Trial)* | Advance to the next trial. **Supported but commented out** in the default menu - uncomment in `+system.def` to use it. |
| `trialsopts.previoustrial` | *(Previous Trial)* | Return to the previous trial. Supported but commented out by default. |
| `trialsopts.trialadvancement` | Advancement | Auto-Advance / Repeat - whether clearing a trial moves to the next one or replays it (so a single trial can be drilled). |
| `trialsopts.trialresetonsuccess` | Reset on Success | Yes / No - recenters the players when a trial is cleared. If the trial specifies dummy and/or player positions, they are moved accordingly. |
| `trialsopts.trialslayout` | Layout | Vertical / Horizontal, switchable mid-match. |
| `trialsopts.trialstextboxes` | Textboxes | Show / Hide a trial's explanatory text, for trials that carry any. |
| `trialsopts.trialsprogress` | Clear Trials Progress | Submenu, below. |
| `trialsopts.trialsprogress.trialsclearcharprogress` | Clear This Character's Progress | → `trialsclearcharconfirm` ("Yes, Erase This Character") / `back` ("Cancel"). |
| `trialsopts.trialsprogress.trialsclearprogress` | Clear All Progress | → `trialsclearconfirm` ("Yes, Erase Everything") / `back` ("Cancel"). |
| `menuinput` | Button Config | → Key Config / Joystick Config / Default. |
| `commandlist` | Command List | The character's movelist. |
| `characterchange` | Character Change | Return to character select. |
| `exit` | Exit | Leave Trials Mode. |

Spacer rows (`menu.itemname.<path>.spacer = -`) draw a divider between groups.

## Value Labels

The right-hand text for each toggle is set with `menu.valuename.*` in `[Trials Pause Menu]`:

```ini
menu.valuename.trialadvancement_autoadvance = Auto-Advance
menu.valuename.trialadvancement_repeat = Repeat
menu.valuename.trialresetonsuccess_enabled = Yes
menu.valuename.trialresetonsuccess_disabled = No
menu.valuename.trialslayout_vertical = Vertical
menu.valuename.trialslayout_horizontal = Horizontal
menu.valuename.trialstextboxes_show = Show
menu.valuename.trialstextboxes_hide = Hide
menu.valuename.trialsspeedrun_enabled = On
menu.valuename.trialsspeedrun_disabled = Off
menu.valuename.trialsclearprogress_ready =
menu.valuename.trialsclearprogress_cleared = Cleared
```

### Difficulty Filter Labels

The difficulty filter shown on the Trial Select screen takes its names from the same section:

```ini
menu.valuename.trialsdifficulty_all = All
menu.valuename.trialsdifficulty_beginner = Beginner
menu.valuename.trialsdifficulty_intermediate = Intermediate
menu.valuename.trialsdifficulty_advanced = Advanced
menu.valuename.trialsdifficulty_expert = Expert
menu.valuename.trialsdifficulty_none = Other
```

`_all` is every trial; `_none` collects the trials whose def declares no [`trial.difficulty`](Creating-A-Trials-Definition-File.md#trialdifficulty). These labels are used for translation and renaming; the tiers themselves are fixed.

## Player Preferences and `config.ini`

**Advancement**, **Layout**, **Reset on Success** and **Textboxes** - plus the two timer toggles - are **player preferences** but you can set them as a set default configuration, if you so wish:

- The module's `trialsmode.def` provides the authored default.
- The moment the player changes one in the pause menu, the choice is written to `external/mods/trials/config.ini`.
- That file wins on the next launch.

```ini
[Config]
TrialsChar  =
TrialsStage =

[Options]
Trials.Advancement    = autoadvance   ; autoadvance | repeat
Trials.Layout         = vertical      ; vertical | horizontal
Trials.ResetOnSuccess = false         ; true | false
Trials.Textboxes      = show          ; show | hide
Trials.TotalTimer     = true          ; true | false - show the run timer
Trials.TrialTimer     = true          ; true | false - show the current trial's timer
```

> [!NOTE]
> The module **rewrites** `config.ini` whenever a preference changes, so any comments you add to it are lost.
> The `[Config]` keys (`TrialsChar`, `TrialsStage`) are never changed by the pause menu, and their values are kept when the file is rewritten. See [Default Character and Stage](Installation.md#default-character-and-stage).

**Speedrun is the exception** - it is never written to `config.ini`. See below.

## Trial Position Reset

During a match the player can recenter the player and dummy - or snap them to the trial's specified positions - with the reset key combination (`d + w` by default). This is configured in the mode's `trialsmode.def` via `trialreset.enabled` and `trialreset.buttonpress`; see [trialsmode.def Options](trialsmode.def-Options.md#trial-reset-enable-and-trial-reset-reminder).

## Speedrun

Speedrun is a run at the whole character, in order, against the clock. Turning it on from the pause menu:

- takes **Trials List** off the pause menu, so no trial can be skipped;
- holds **Advancement** at Auto-Advance, since Repeat would stall a run;
- restarts from the first trial with the total timer running.

With Speedrun on, loading into a match skips the Trial Select view and starts on the first trial. Clearing every trial in one uninterrupted run records the total as that character's best run time; jumping to a trial invalidates the run, so a run only counts if it was played straight through. Individual clears and best times are recorded during a speedrun exactly as they are outside one.

The character's best run time is shown beside the Speedrun item in the pause menu once they have one.

Speedrun is **not saved**: it belongs to the sitting it was started in, and turns itself off whenever the player returns to the character select screen - via Character Change, the end of a match, or leaving the mode. Recorded clears and best run times are of course kept.

## Progress

Progress is saved per character to `save/trials.json`, next to the engine's own save data. For each trial it records whether it has been cleared and the best time; for each character it also records the best full-run time from Speedrun. It is written the moment a trial is cleared.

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

- Characters are keyed by their **def path**, so renaming a character's display name keeps its progress.
- Trials are keyed by the name in `[TrialDef, <name>]`, so trials can be reordered, added or removed without losing anything. Renaming a trial starts a fresh record and leaves the old one orphaned, which is harmless.
- Times are in **ticks** (60 to the second).
- Deleting `save/trials.json` resets all progress. **Clear This Character's Progress** and **Clear All Progress** in the pause menu do the same from in-game, each behind a confirmation step.
