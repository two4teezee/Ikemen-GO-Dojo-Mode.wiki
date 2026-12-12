Every mode in the Dojo is driven by definition files: plain-text files that list **trials** or **lessons**, and the **steps** the player has to perform to clear each one.
Trials and lessons are written the same way and read by the same parser, so everything on this page applies to both.
What changes between them is mostly where the file lives, and which features you will want to lean on.

| File | Introduced by | Used by | Where it lives |
|---|---|---|---|
| `trials.def` | `[TrialDef, <name>]` | [Trials](The-Dojo-Modes.md#trials) | In the character's folder, pointed to by the character's `.def`. |
| `tutorial.def` | `[Lesson, <name>]` | [Character Guides](The-Dojo-Modes.md#character-guides) and the [Combined Tutorial](The-Dojo-Modes.md#combined-tutorial) | In the character's folder, pointed to by the character's `.def`. |
| Game-wide lesson files (e.g. `gametutorial.def`) | `[Lesson, <name>]` | The [Game Tutorial](The-Dojo-Modes.md#game-tutorial) and the [Combined Tutorial](The-Dojo-Modes.md#combined-tutorial) | Anywhere in your Ikemen GO folder, listed in [`config.ini`](Configuration.md#systemtutorial). |

For the purposes of this page I name these files `trials.def` and `tutorial.def`, but you can call them whatever you want.
You can write as many trials or lessons as you like in each file; they are presented to the player in the order they are listed.

Sample files for some of my favourite characters are available in the [sample definition files repo](https://github.com/two4teezee/Ikemen-GO-Sample-Trials-Definition-Files), and the module itself ships `external/mods/dojo/gametutorial.def`, a full set of game-wide lessons that works with any MUGEN-standard character.

## Contents
- [Pointing a Character at Its Files](#pointing-a-character-at-its-files)
- [General Syntax](#general-syntax)
- [`[TrialDef]` and `[Lesson]` Options](#trialdef-and-lesson-options)
  - [Organisation and Game-Wide Lesson Options](#organisation-and-game-wide-lesson-options)
  - [Teaching Aids](#teaching-aids)
  - [Dummy Behaviour](#dummy-behaviour)
  - [Life and Positions](#life-and-positions)
  - [showforvarvalpairs](#showforvarvalpairs)
- [`step` Options](#step-options)
- [Blocking, Blocked Moves and the Dummy's State](#blocking-blocked-moves-and-the-dummys-state)
- [How to Handle Projectiles](#how-to-handle-projectiles)
- [How to Handle Helpers](#how-to-handle-helpers)
- [Full Examples](#full-examples)
- [Tips and Tricks](#tips-and-tricks)

## Pointing a Character at Its Files

Modify the character's definition file so that Ikemen knows where to find its trials and lessons.
In the character's `.def` file (e.g. `kfm_zss.def` for `kfm_zss`), under `[Files]`, add a `trials =` line, a `tutorial =` line, or both.

```ini
[Files]
trials = trials.def        ; Dojo: Trials Mode data
tutorial = tutorial.def    ; Dojo: Character Guide lessons
```

The filenames after `trials =` and `tutorial =` must match whatever you named your files, relative to the character's folder.

Game-wide lessons are not attached to a character. They are listed in `config.ini` instead - see [`SystemTutorial`](Configuration.md#systemtutorial).

## General Syntax

- **Sections.** Each trial or lesson starts with a section header. `[TrialDef, <name>]` and `[Lesson, <name>]` are read the same way in any file; by convention, use `[TrialDef]` in a trials file and `[Lesson]` in a lesson file.
- **Names.** The name after the comma is shown to the player and is what [progress](Pause-Menu-Options.md#progress) is keyed on. If the name is left out, the Dojo uses `Trial N` or `Lesson N`. Two entries with the same name in one file are told apart internally as `Name` and `Name #2`.
- **Comments.** Anything after a `;` is ignored.
- **Short keys.** Keys are written without a prefix: `dummymode`, `hint`, `step.1.stateno`. The prefixed forms used by Trials Mode 1.x (`trial.dummymode`, `trialstep.1.stateno`) and the old standalone Tutorial Mode (`lesson.hint`, `lessonstep.1.text`) are still read, so older files load as they are.
- **Keys must be written in full.** A misspelt or unknown key is reported in the console, with its line number, and ignored.
- **Empty values.** A key declared with nothing after the `=` keeps its default.
- **Entries need steps.** A trial or lesson with no steps is reported in the console and skipped - even a lesson that is mostly instruction pages needs at least one step.

> [!TIP]
> Launch Ikemen GO from a terminal while you write. Every problem the Dojo finds in your files is printed there, prefixed `Dojo:`, with the file (or character) and line it came from.

### Multilingual Text

Every piece of text the player reads can be translated by adding a language suffix to its key: `textbox`, `hint`, `page.N.title`, `page.N.text` and `step.N.text`.

```ini
textbox.en = This is an English textbox!
textbox.es = Este es un cuadro de texto en español.
step.1.text.en = Kung Fu Taunt
step.1.text.es = Kung Fu Pulla
```

*language_code* uses [ISO 639 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes), such as `en` for English, `ja` for Japanese and `es` for Spanish.
The Dojo picks the text for the language set in Ikemen GO's config (or the Options menu), then falls back to the `.en` version, then to the key with no suffix.
A language suffix always wins over the bare key.

## `[TrialDef]` and `[Lesson]` Options

The following options are set once per trial or lesson, and hold for every step in it.

> [!TIP]
> Most of these options are optional. A plain combo trial against a dummy that just stands there needs nothing but its steps!

### Organisation and Game-Wide Lesson Options

#### chapter
> Groups the trial or lesson into a chapter.
>> chapter = *name* (string)<br>
>
> When any entry for the current character (or the current lesson list) names a chapter, the [list screen](The-Dojo-Modes.md#the-list-screen) is filtered by chapter: the player cycles left and right between **All**, each chapter in the order they first appear, and **Other**, and each filter keeps its own cleared tally.
> Entries without a chapter are collected under **Other**.
> If no entry names a chapter, the list stays flat.
>
> Chapters suit both modes: group lessons by topic (Movement, Offence, Defence, Combos) or trials by difficulty (Beginner, Intermediate, Advanced).
> A chapter's *id* - used to [style its rows](dojo.def-Options.md#per-chapter-overrides) and to [rename it in the pause menu](Pause-Menu-Options.md#chapter-labels) - is its name in lowercase, with anything other than letters and digits turned into `_` (`Advanced Movement` becomes `advanced_movement`).

Example:

```ini
[TrialDef, KFM's First Trial]
chapter = Beginner
step.1.text = Strong Kung Fu Palm
step.1.glyphs = _QDF^Y
step.1.stateno = 1010
```

> [!NOTE]
> The `difficulty` key of Trials Mode 1.x is no longer read. A trial that still sets it loads with a console warning; write `chapter = Beginner` (or Intermediate, and so on) in its place to keep the old grouping.

#### playerchar
> **Game-wide lessons only.** Forces the character P1 plays this lesson with in the Game Tutorial.
>> playerchar = *character* (string)<br>
>
> Written the way `select.def` lists it (e.g. `kfm` or `kfm/kfm.def`).
> Defaults to [`TutorialPlayerChar`](Configuration.md#tutorialplayerchar) in `config.ini`.
> Useful when a lesson demonstrates a mechanic best shown with one specific character.
> In a character's own file, P1 is that character already: the key is ignored, with a console warning.

#### dummychar
> **Game-wide lessons only.** Forces the dummy (P2) this lesson is played against in the Game Tutorial.
>> dummychar = *character* (string)<br>
>
> Written the way `select.def` lists it.
> Defaults to [`TutorialDummy`](Configuration.md#tutorialdummy) in `config.ini`.
> When the next lesson needs a different player or dummy than the one loaded, the match reloads with it.
> For instance, force a character who throws fireballs as the dummy for a parry or projectile-jumping lesson.
> In a character's own file the key is ignored, with a console warning.

Example:

```ini
[Lesson, Blocking Specials]
; Always face Kung Fu Man here, whoever the player is using
dummychar = kfm_zss
dummypos = medium
dummyscript = 6:D, 3:D+F, 3:F+x, 60:_
dummyscriptloop = true

step.1.text = Block the Kung Fu Palm
step.1.glyphs = _B
step.1.guard = high
```

#### showforchars
> **Game-wide lessons only.** Narrows a game-wide lesson to the characters it names, turning it into character content.
>> showforchars = *char_1*, *char_2*, ... (comma-separated strings)<br>
>
> Each entry is matched, case-insensitively, against the character's display name, its folder, its def file name and its def path - so `kfm`, `kfm_zss.def` and `chars/kfm/kfm.def` all work.
>
> A narrowed lesson changes which modes offer it:
> - The **Game Tutorial** leaves it out.
> - **Character Guides** offers it to the characters it names, alongside their own `tutorial.def` lessons.
> - The **Combined Tutorial** offers it to the characters it names.
>
> This lets one shared file hold lessons for a whole family of characters (every shoto, every grappler) without copying them into each character's folder.
> `chars` is accepted as an older spelling.

Example:

```ini
[Lesson, Shoto Fundamentals: Fireball]
showforchars = ryu, ken, chars/akuma/akuma.def
step.1.text = Hadoken
step.1.glyphs = _QCF^P
step.1.stateno = 1000|1010|1020
```

### Teaching Aids

The Dojo ships five teaching aids, available to trials and lessons alike: **instruction pages**, **hints**, **textboxes**, **repetitions** and **demos**.

- **Pages** are instruction screens shown when the entry starts. Play is held until the player has read them.
- **Hints** appear after the player has failed a set number of times.
- **Textboxes** are shown beside the steps while the entry is played.
- **Repetitions** require the entry to be cleared several times before it counts.
- **Demos** let the CPU perform the entry, from the pause menu, after a set number of failures, or automatically in [demonstrations-only](Demos-And-Dummy-Scripts.md#demonstrations-only) tutorials.

> [!NOTE]
> A **failure** is an attempt that got partway and was dropped, such as a combo that ends early, or a link whose [`validfortickcount`](#stepxvalidfortickcount) window ran out. In a blocking lesson, being hit instead of blocking is also a failure. Standing around does not count.

#### page.N.title and page.N.text
> Instruction pages shown when the trial or lesson starts.
>> page.N.title = *title* (string)<br>
>> page.N.text = *body* (string)<br>
>
> *N* counts from 1; pages are shown in order.
> The body text wraps inside its window and types itself out; write `\n` for a line break.
> The title defaults to the entry's name.
> Play is held while the pages are up, and nothing of the entry (steps, glyphs, counter) is drawn until they are cleared: the menu's done key turns the page (or finishes the typing), and its cancel key goes back one.
> The pages can be read again at any time from the pause menu's **Show Instructions**, and are skipped during a [Speedrun](Pause-Menu-Options.md#speedrun).
> Both keys accept [language suffixes](#multilingual-text).

#### page.N.portrait.spr, page.N.portrait.anim and page.N.portrait.source
> Gives page *N* its own portrait instead of the default set in `dojo.def`.
>> page.N.portrait.spr = *group, number* (int, int)<br>
>> page.N.portrait.anim = *action* (int)<br>
>> page.N.portrait.source = *source* (string)<br>
>
> Setting either `spr` or `anim` on a page replaces both of the [`instructions.portrait`](dojo.def-Options.md#instructionsportrait) defaults.
> `page.N.portrait.spr = -1` shows no portrait on that page.
> Valid values for *source* are `system` (the module's own sprites and actions, from `dojo.sff` / `dojo.air` or the screenpack) and `char` (P1's own `.sff` and `.air`).
> Use it to show a different expression per page, or a diagram from your screenpack's sprites.

#### page.N.snd
> A sound played when page *N* is shown, instead of [`instructions.page.snd`](dojo.def-Options.md#instructions).
>> page.N.snd = *group, number* (int, int)<br>
>
> `-1` plays nothing on that page.

Example:

```ini
[Lesson, Walking]
chapter = Movement
page.1.title = Welcome
page.1.text = These lessons cover what every fighter can do.\nEach one starts with a page like this one.
page.2.title = Walking
page.2.text = Hold forward or back to walk. Walking is slow, but you can stop and block at any moment.
page.2.portrait.spr = 9000,2
page.2.snd = 5,0
```

#### hint and hintafter
> Help shown once the player has failed the entry a set number of times.
>> hint = *hint_text* (string)<br>
>> hintafter = *failures* (int)<br>
>
> *failures* defaults to `0`, which shows the hint from the start.
> The player can hide hints with the pause menu's **Hints** option.
> `hint` accepts [language suffixes](#multilingual-text).

#### textbox
> A short note shown beside the steps while the entry is played.
> Use it to give the player context, or commentary on the trial they are performing.
>> textbox = *textbox_text* (string)<br>
>
> You can use `\n` inside of *textbox_text* to have a line return in the text box.
> Textboxes can be toggled on and off in the pause menu, and styled with the [`textbox`](dojo.def-Options.md#textbox) block of `dojo.def`.
> `textbox` accepts [language suffixes](#multilingual-text).

Example:

```ini
[TrialDef, KFM's First Trial]
textbox = This is KFM's first trial. Good luck!
hint = Quarter circle forward: down, down-forward, forward - then punch.
hintafter = 3
```

#### repeat
> How many times the entry must be cleared before it counts.
>> repeat = *clears* (int)<br>
>
> Defaults to `1`.
> While it is above 1, a [repetition counter](dojo.def-Options.md#repetition-counter) shows the clears made so far.
> Useful for drilling a motion until it sticks, or for blocking lessons where one lucky block should not be enough.

#### demoscript and demoafter
> A demonstration the CPU performs for the player, and when to point the player at it.
>> demoscript = *input_script* (string)<br>
>> demoafter = *failures* (int)<br>
>
> *input_script* uses the Dojo's [input script notation](Demos-And-Dummy-Scripts.md#input-scripts), e.g. `6:D, 3:D+F, 3:F+x, 40:_`.
> With a `demoscript`, **Watch Demo** appears in the pause menu for this entry.
> *failures* is how many failures before an on-screen prompt points the player at Watch Demo; `0` (the default) never prompts, though Watch Demo is still in the pause menu.
> You don't have to write scripts by hand: the Dojo can [record one for you](Demos-And-Dummy-Scripts.md#recording-a-demo).
> See [Demos and Dummy Scripts](Demos-And-Dummy-Scripts.md) for the full picture.

Example:

```ini
[Lesson, Kung Fu Palm]
repeat = 3
demoscript = 4:D, 3:D+F, 3:F, 1:F+x, 40:_
demoafter = 3
step.1.text = Kung Fu Palm (any strength)
step.1.glyphs = _QCF^P
step.1.stateno = 1000|1010
```

### Dummy Behaviour

Often, we want the dummy to simply stand there and get hit - no need to specify anything!
But in other cases, we want the dummy to block, jump, attack, or perform a complex series of actions.

#### dummymode
> Sets the dummy's stance or jump.
>> dummymode = *dummymode* (string) <br>
>
> Valid options for *dummymode* are `stand`, `crouch`, `jump`, `wjump`, `fjump`, `bjump`, `fwjump`, and `bwjump`.
> Defaults to `stand` if unspecified.
>
> - `jump` jumps straight up; `fjump` and `bjump` jump forward and backward, relative to the way the dummy is facing.
> - `wjump` adds the extra mid-air jump; `fwjump` and `bwjump` are its forward and backward versions.
>
> In the jump modes the dummy keeps jumping for the whole entry. See [`dummyjumpdelay`](#dummyjumpdelay) to space the jumps out, and [`dummybuttonjam`](#dummybuttonjam) to make each jump a jump attack.

#### guardmode
> Sets the dummy's guard mode.
>> guardmode = *guardmode* (string) <br>
>
> Valid options for *guardmode* are:
> - `none` - never blocks (default).
> - `auto` - blocks everything. `all` is a synonym.
> - `afterhit` - blocks for a moment after being hit, so a combo can be started but a dropped one cannot be continued.
> - `random` - blocks about half the time.
>
> `guardmode` still applies while a [`dummyscript`](#dummyscript) plays, and while you [record the dummy](Demos-And-Dummy-Scripts.md#recording-a-dummy-script).

#### dummybuttonjam
> Sets the dummy's repeated button press.
> Useful when the trial is a counter move, a parry, or a block.
>> dummybuttonjam = *button* (string) <br>
>
> Valid options for *button* are `none`, `a`, `b`, `c`, `x`, `y`, `z`, `s` (or `start`), `d` and `w`.
> Defaults to `none` if unspecified.
>
> In `stand` and `crouch` the button is pressed repeatedly, every [`dummybuttondelay`](#dummybuttondelay) frames.
> With a jump [`dummymode`](#dummymode), the dummy instead presses the button **once per jump**, in the air, which makes it a jump attack.

#### dummybuttondelay
> Sets the timing of the dummy's button press. Has no effect unless [`dummybuttonjam`](#dummybuttonjam) is set.
>> dummybuttondelay = *frames* (integer) <br>
>
> In `stand` and `crouch`, *frames* is the number of frames between presses. Defaults to `11`.
> In the jump modes, *frames* is the number of frames after takeoff before the jump attack is pressed. Defaults to `0`.

#### dummyjumpdelay
> Sets how long the dummy waits after landing before it jumps again.
>> dummyjumpdelay = *frames* (integer) <br>
>
> Defaults to `0`. It only applies to the jump modes, and has no effect in `stand` or `crouch`.
> The extra mid-air jump of the `wjump`, `fwjump` and `bwjump` modes is not delayed.

Example:

```ini
[TrialDef, Kongoshin (Low)]
; Set dummy to spam crouching sweep
dummymode = crouch
dummybuttonjam = c

step.1.text = Kongoshin (Low)
step.1.glyphs = _DSB^LP
step.1.stateno = 1610
```

Example of a jump attack:

```ini
[TrialDef, Anti-Air]
; Dummy jumps forward and presses y 8 frames after takeoff,
; then waits 30 frames after landing before the next jump
dummymode = fjump
dummybuttonjam = y
dummybuttondelay = 8
dummyjumpdelay = 30
dummypos = far
```

#### dummyscript
> A scripted routine for the dummy, for attacks a button jam can't express: mixups, specials, throws, pressure strings.
>> dummyscript = *input_script* (string)<br>
>
> *input_script* uses the Dojo's [input script notation](Demos-And-Dummy-Scripts.md#input-scripts), with `F` and `B` relative to the way the **dummy** faces.
> While it plays, `dummymode`, `dummybuttonjam` and the distance keeping of [`dummypos`](#playerpos-and-dummypos) are off (except as [`dummyscriptloop`](#dummyscriptloop) describes); `guardmode` still works.
> A reset (the reset key, or Reset on Success) starts the script over from the top.
> Like demos, dummy scripts can be [recorded](Demos-And-Dummy-Scripts.md#recording-a-dummy-script) rather than written.

#### dummyscriptloop
> Starts `dummyscript` over each time it ends.
>> dummyscriptloop = *loop_bool* (boolean)<br>
>
> Defaults to `false`: the script plays once.
> With [`dummypos`](#playerpos-and-dummypos) set to `close`, `medium` or `far`, the dummy walks back to that distance during the script's idle (`_`) frames, and an attack it reaches out of place waits for it to get there before the script starts over.

#### dummyscriptdelay
> Frames between loops of `dummyscript`.
>> dummyscriptdelay = *frames* (integer)<br>
>
> Defaults to `0`. Only meaningful with `dummyscriptloop = true`.

Example:

```ini
[Lesson, Mixed Guard]
chapter = Defence
page.1.text = Now the dummy mixes standing and crouching attacks. Block each one the right way.
dummypos = close
dummyscript = 50:_, 1:x, 50:_, 6:D, 1:D+a, 6:D
dummyscriptloop = true

step.1.text = Block the standing attack
step.1.glyphs = _B
step.1.guard = high
step.2.text = Block the crouching attack
step.2.glyphs = _DB
step.2.guard = low
```

### Life and Positions

#### playerlife and dummylife
> Sets the player's and/or dummy's life to a desired value for that entry.
> This is particularly useful for characters that have access to special moves or features with low life totals, or to demonstrate the damage potential of certain combos.
>> playerlife = *player_life_value* (integer)<br>
>> dummylife = *dummy_life_value* (integer)
>
> These are absolute values, not percentages.
> Life refills to this value after a moment.
> When unspecified, player and dummy life are set to their max life values.

Example:

```ini
[TrialDef, KFM's Critical Life Super]
playerlife = 100
dummylife = 250
```

#### playerpos and dummypos
> Sets the player's and/or dummy's starting position on the stage (and relative to each other).
> This is particularly useful for entries that have specific conditions for success, such as starting from a corner.
>> playerpos = *player_pos* (string)<br>
>> dummypos = *dummy_pos* (string)
>
> Valid values for *player_pos* and *dummy_pos* are `left-corner`, `right-corner`, `far`, `medium`, and `close`.
> One or both can be specified; both sides start centre stage when neither is.
> For instance, setting *dummy_pos* to `far` but not specifying *player_pos* will move the player and dummy to center stage and set them far apart.
> If one of them is set to `left-corner` or `right-corner` but the other is left blank, the other defaults to `medium`.
>
> The player can return both sides to these positions at any time with the [reset key combination](dojo.def-Options.md#reset-enable-and-reset-reminder) (`d + w` by default).
>
> When *dummy_pos* is `close`, `medium` or `far` and the dummy has something to do (a jump [`dummymode`](#dummymode) or a [`dummybuttonjam`](#dummybuttonjam)), the dummy walks back to that distance before each action. A `stand` or `crouch` dummy with no button jam is never moved.

#### playerposoffset and dummyposoffset
> A nudge from the position set above.
>> playerposoffset = *x, y* (int, int)<br>
>> dummyposoffset = *x, y* (int, int)
>
> Defaults to `0, 0`.

Example:

```ini
[TrialDef, KFM's Corner Combo]
dummypos = right-corner
playerposoffset = -20, 0
```

### showforvarvalpairs

> [!WARNING]
> The Variable-Value Pairs functionality is advanced.
> **It is highly recommended you familiarize yourself with the KFM example files before moving to this section.**
> For the purposes of this section, we use Warusaki3's excellent CVS Ryu, which can be found [here](https://www.mediafire.com/folder/j8srioxidnmi6/CVS).
> Thanks to this character's complexity, we can explore advanced functionality of definition files.
> A sample `trials.def` meant for Warusaki3's CVS Ryu that you can experiment with is available [here](https://github.com/two4teezee/Ikemen-GO-Sample-Trials-Definition-Files).

Several of MUGEN's and Ikemen's most exciting characters have a mode selection when entering the fight, like a Groove or ISM select.
Because these modes alter gameplay mechanics, not every trial or lesson is valid for every mode.
Character modes are almost always detectable by monitoring variables and their values, so the Dojo can show an entry only when a variable/value condition is met.

Using this feature, you can create branching trials or lessons for a character, all in a single file.
The `trials.def` provided for Warusaki3's CVS Ryu, as an example, has the following branching structure:
```mermaid
flowchart TD
id0[Hadoken] --> id1[Shakunetsu Hadoken]
id1 --> id2[Tatsumaki Senpuu Kyaku]
id2 --> id3[Shoryuken]

id3 -- Ryu --> id0.1[Shinkuu Hadoken]
id0.1 --> id0.2[Shinkuu Tatsumaki Senpuu Kyaku]
id0.2 -- C, P, N, K and EX-Groove --> id0.2.1[Close Shin Shoryuken]
id0.2 -- S-Groove --> id0.2.2[Close Shin Shoryuken]
id0.2.1 --> id0.3.1[Crouching Links Into Hadoken]
id0.2.2 --> id0.3.1[Crouching Links Into Hadoken]
id0.3.1 --> id0.3.2[Crouching Light to Heavy Punch Link]
id0.3.2 -- Ryu, C-Groove --> id0.4.1[C-Groove Level 2 Shinkuu Hadoken Cancel]
id0.3.2 -- Ryu, A-Groove --> id0.4.2[A-Groove Normal Ryu Ground Starter Custom]
id0.3.2 -- Ryu, P-Groove --> id0.4.3[P-Groove Super Cancel Combo]
id0.3.2 -- Ryu, S-Groove --> id0.4.4[S-Groove Combo]
id0.3.2 -- Ryu, N-Groove --> id0.4.5[N-Groove Combo]
id0.3.2 -- Ryu, K-Groove --> id0.4.6[K-Groove Combo]
id0.3.2 -- Ryu, EX-Groove --> id0.4.7[EX-Groove Combo]
id0.4.3 --> id0.5.3[P-Groove Super Cancel Corner Combo]

id3 -- Evil Ryu --> id10.1[Ashura Senku];
id10.1 --> id10.2[Shinkuu Hadoken];
id10.2 --> id10.3[Metsu Goshoryu];
id10.3 -- C, P, N, K and EX-Groove --> id10.4.1[Denjin Hadoken]
id10.3 -- S-Groove --> id10.4.2[Denjin Hadoken]
id10.4.1 --> id10.5.1[Shun Goku Satsu]
id10.4.2 --> id10.5.2[Shun Goku Satsu]
id10.5.1 --> id10.6[Evil Ryu Target Combo]
id10.5.2 --> id10.6
id10.3 -- A-Groove --> id10.6
id10.6 --> id10.7[Crouching Light to Heavy Punch Link]
id10.7 --> id10.8[Crouching LK Confirm]
id10.8 --> id10.9[Air Tatsu Combo]
```

> Shows the trial or lesson only while each of the player's listed variables holds its value.
>> showforvarvalpairs = *var_1*, *val_1*, *var_2*, *val_2*, ... *var_n*, *val_n* (int, int)<br>
>
> *var_n* is the variable number, while *val_n* is the value of the variable for which the entry should be displayed.
> Note the order in which variable-value pairs are specified. **Every** pair must match.
>
> Optionally, multiple valid values can be specified for a single variable, acting as an "OR" statement.
> Values should be separated by the `|` character: `12, 0|2|4` shows the entry when `var(12)` is 0, 2 or 4.
> `showvarvalpairs` is accepted as an alternative spelling.

> [!NOTE]
> The variables that hold a character's groove or mode do not exist until the match is up, so entries are filtered after round start.
> Entries which do not match are not accessible until the session is restarted.
> For the same reason, a character with **any** entry using `showforvarvalpairs` always uses the "start" [list view](dojo.def-Options.md#listdisplay) (shown over the frozen match), even when `dojo.def` requests the pre-fight "select" view - asking before the fight would list every groove's entries.

Example:

```ini
; Show trial only when the player has selected Normal Ryu (var(12) = 0)
[TrialDef, Shinkuu Hadoken]
showforvarvalpairs = 12, 0

step.1.text   = Shinkuu Hadoken
step.1.glyphs = _QCF_QCF^P
step.1.stateno = 7300
step.1.isproj  = true

[TrialDef, Close Shin Shoryuken]
; Show trial only when the player has selected Normal Ryu (var(12) = 0) and is in C-, P-, N-, K-, or EX-Groove (var(20) = 0, 2, 4, 5, or 6)
showforvarvalpairs = 12, 0, 20, 0|2|4|5|6

step.1.text = Shin Shoryuken (Close)
step.1.glyphs = _QCF_QCF^K
step.1.stateno = 3500, 3501
```

## `step` Options
Steps are the lifeblood of a trial or lesson.
They define each action that must be performed for the entry to be cleared: a hit, a throw, a projectile, a movement, a block, a move the dummy blocks.
There is a wide gamut of step options that allow you to cover just about every scenario; of course, if you use the Dojo for your custom game, it is possible that you would need to implement additional functionality not captured in these options.
Please consult this section carefully and take a look at the examples, which provide ideas on how each field can be used to achieve your objectives.

Steps are written `step.N.<option>`, with *N* counting from 1.
Steps may be written in any order in the file; a missing number is reported in the console, and the steps after it move up.

The table below provides a simple cheat sheet on the different step options.

| Option Name                  | Description                                              | Mandatory? | Microsteps? | 'OR' Operand? | Default Value |
| ---------------------------- | -------------------------------------------------------- | ---------- | ----------- | ------------- | ------------- |
| `step.N.text`                | Step description                                         | No         | N/A         | No            | ""            |
| `step.N.glyphs`              | Glyphs for the step                                      | No\*\*     | N/A         | No            | ""            |
| `step.N.stateno`             | State number(s) to be checked to pass the step           | Yes\*      | Yes         | Yes           | N/A           |
| `step.N.animno`              | Animation number(s) to be checked to pass the step       | No         | Yes         | Yes           | `nil`         |
| `step.N.projid`              | Projectile ID(s) to be checked to pass the step          | No         | Yes         | Yes           | `nil`         |
| `step.N.hitcount`            | Hit count to pass the step. Can be set to 0              | No         | Yes         | No            | `1`           |
| `step.N.isthrow`             | Flags whether the step is a throw                        | No         | Yes         | No            | `false`       |
| `step.N.iscounterhit`        | Flags whether the step is a counter hit                  | No         | Yes         | No            | `false`       |
| `step.N.ishelper`            | Flags whether the step is a hit from a helper            | No         | Yes         | No            | `false`       |
| `step.N.isproj`              | Flags whether the step is a projectile                   | No         | Yes         | No            | `false`       |
| `step.N.isguarded`           | The player's move must be blocked by the dummy           | No         | Yes         | No            | `false`       |
| `step.N.guard`               | The player must block an attack                          | No         | Yes         | No            | `nil`         |
| `step.N.p2stateno`           | State number(s) the dummy must be in                     | No         | Yes         | Yes           | `nil`         |
| `step.N.validforvarvalpairs` | Checks variable/value pairs to pass the step             | No         | No          | No            | `nil`         |
| `step.N.validfortickcount`   | Retains step validity for the specified tick count       | No         | Yes         | No            | `nil`         |

> [!NOTE]
> \* `step.N.stateno` is mandatory **except** on a step that is identified some other way: a [`guard`](#stepxguard) step, a step whose only condition is [`p2stateno`](#stepxp2stateno), or a step whose [`projid`](#stepxprojid) already identifies the projectile on its own.

> [!NOTE]
> \*\* `step.N.glyphs` is not checked against the match, but glyphs are the only thing the horizontal layout draws for a step. Give every step glyphs if your players can use the horizontal layout.

> [!TIP]
> For options that support **Microsteps** (also called **condensed steps**), you can specify a single value, or a set of comma-separated values.
> This capability allows you to specify a sequence of states, animation numbers, etc. in a single step; each one has to be met, in turn, before the step passes.
> This can be useful for chains, target combos, or multi-hit/multi-part moves that you would prefer to be considered in a single step.
> When one option of a step is condensed, give every other condensed option you specify on that step the same number of entries. `text` and `glyphs` are given once per step.
> It might sound a little weird here, but check out the examples and it will all make sense!

> [!TIP]
> For some step options, the 'OR' operand (specified using the `|` character) can be used to allow a step to be met by any of several values.
> This capability is useful for moves that have different state or animation numbers based on the strength of the button used, but where success is not dependent on that button strength.
> Examples will be provided throughout.

#### `step.X.text`
> Optional field for text to be displayed for the step.
>> step.X.text = *step_text* (string) <br>
>> step.X.text.*language_code* = *step_lang_text* (string) <br>
>
> Only displayed in the vertical layout.
> Accepts [language suffixes](#multilingual-text).

#### `step.X.glyphs`
> Glyphs associated with the step.
>> step.X.glyphs = *glyph_string* (string) <br>
>
> Same syntax as movelist glyphs.
> Glyphs are displayed in the vertical and horizontal layouts.
> See Ikemen-GO's [glyph documentation](https://github.com/ikemen-engine/Ikemen-GO/wiki/Miscellaneous-info#movelists) for syntax.

#### `step.X.stateno`
> Specifies a state that has to be met for the step to be passed.
>> step.X.stateno = *stateno* (integer, comma-separated integers, or integers separated by `|`) <br>
>
> Specifies the state the player, projectile, or helper is in during the step.
> The state number is the primary verification vehicle for each step that the player performs, and is therefore mandatory in the general case.
> All other options presented from here on out can be thought of as "modifiers" to this monitored state.
>
> On a **projectile** step, `stateno` means the state the projectile was **fired from** - the module records this when the projectile spawns.
> For a projectile fired by way of a helper, this is the **root's** move state (for example, `1000` for a Hadoken thrown by a helper out of state `1000`), not the helper's own state number.
>
> On an [`isguarded`](#stepxisguarded) step, it is the state of the move the dummy must block.

Example:

```ini
[TrialDef, Standing Light Punch]
step.1.text = Standing Light Punch
step.1.glyphs = ^X
step.1.stateno = 200

[TrialDef, Standing Punch Chain]
step.1.text = Standing Light to Strong Punch Chain
step.1.glyphs = ^X_-^Y
step.1.stateno = 200, 210 ;Microstep example
step.1.hitcount = 1, 1

[TrialDef, Shoryuken]
step.1.text.en = Shoryuken ;English text
step.1.text.ja = 昇龍拳 ;Japanese text
step.1.glyphs = _DSF^P
step.1.stateno = 1200|1210|1220 ;'OR' operand example
```

#### `step.X.animno`
> **Optional** field which specifies the animation the player, projectile, or helper is in during the step.
>> step.X.animno = *animno* (integer, comma-separated integers, or integers separated by `|`) <br>
>
> Specifying the animation of the step can help differentiate between moves of varying strengths, as they often share state numbers.
> If unspecified, the animation number is not checked.

Example:

```ini
[TrialDef, Light Shoryuken]
step.1.text = Light Shoryuken
step.1.glyphs = _DSF^LP
step.1.stateno = 1100
step.1.animno = 1100

[TrialDef, Hard Shoryuken]
step.1.text = Hard Shoryuken
step.1.glyphs = _DSF^HP
step.1.stateno = 1100
step.1.animno = 1120
```

#### `step.X.projid`
> **Optional** field which specifies the ID given to a projectile by the character's `Projectile` sctrl.
>> step.X.projid = *projid* (integer, comma-separated integers, or integers separated by `|`) <br>
>
> Character authors spell the ID parameter `ProjID`, `projid`, or plain `id` in the `Projectile` sctrl; whichever they use, that value is what goes here.
> The step passes on the frame a projectile carrying that ID connects with the dummy.
> A `projid` is enough on its own to mark a step as a projectile step - [`isproj`](#stepxisproj) is not needed alongside it (setting both is harmless).
> Use `|` where a character fires more than one projectile for the same move, or where the ID is an expression - for example `projid = 3005|3006` for a `Projectile` sctrl with `ID = 3005 + (var(5) = 2)`.
> `projid` has no effect when `hitcount` is `0`.
> See [How to Handle Projectiles](#how-to-handle-projectiles) for the full picture.

Example:

```ini
[TrialDef, Hadoken]
step.1.text = Hadoken
step.1.glyphs = _QCF_+^P
step.1.stateno = 7000
step.1.projid = 7000

[TrialDef, Heavy Tiger Shot]
; CvS Sagat reuses ProjID 1000 across states 1000/1050/1070 - stateno isolates the heavy version.
step.1.text = Heavy Tiger Shot
step.1.glyphs = _QCF^HP
step.1.stateno = 1070
step.1.projid = 1000
```

#### `step.X.hitcount`
> **Optional** field which specifies the number of hits for the step.
>> step.X.hitcount = *numofhits* (integer or comma-separated integers) <br>
>
> An important feature if you want to guarantee that a step only passes if a *minimum* number of hits is met.
> Can be set to `0` for moves that do not hit, such as movement, taunts, teleports, stance changes or Custom Combo activations: the step passes on entering the state.
> On a [`guard`](#stepxguard) or [`isguarded`](#stepxisguarded) step, it is the number of blocks needed.
> If unspecified, assumes that the step or each microstep has a hitcount of 1.

Example:

```ini
[TrialDef, Ashura Senku]
showforvarvalpairs = 12, 10

step.1.text = Ashura Senku
step.1.glyphs = _DSF_+^P^P
step.1.stateno = 1401
step.1.hitcount = 0

[Lesson, Running and Hopping Back]
step.1.text = Run
step.1.glyphs = _F_F
step.1.stateno = 100
step.1.hitcount = 0
step.2.text = Hop back
step.2.glyphs = _B_B
step.2.stateno = 105
step.2.hitcount = 0
```

#### `step.X.isthrow`
> **Optional** field which specifies whether the step is a throw.
> Steps involving a throw will likely not register if this is not set to `true`.
>> step.X.isthrow = *throw_bool* (boolean or comma-separated booleans) <br>
>
> Valid options are `true` and `false`.
> A throw step passes on reaching the throw's state, without waiting for a fresh hit - the same way a `hitcount = 0` step does. The flag is kept for readability and for legacy files.
> If unspecified, defaults to `false`.

Example:

```ini
[TrialDef, Shun Goku Satsu]
showforvarvalpairs = 12, 10

step.1.text = Shun Goku Satsu
step.1.glyphs = ^LP^LP_F^LK^HP
step.1.stateno = 3301
step.1.isthrow = true
```

#### `step.X.iscounterhit`
> **Optional** field which specifies whether the step must be a counter hit.
>> step.X.iscounterhit = *counter_bool* (boolean or comma-separated booleans) <br>
>
> Valid options are `true` and `false`.
> Will only validate the step or microstep if the hit registered as a counter hit.
> Obviously will not work if `hitcount` is set to `0`.
> Counter-hits are generally not detected for helpers or projectiles.
> If unspecified, defaults to `false`.

Example:

```ini
[TrialDef, Counterhit Crouching MK to Hadoken]
dummybuttonjam = x

step.1.text = Crouching Medium Kick
step.1.glyphs = _D^MK
step.1.stateno = 440
step.1.iscounterhit = true

step.2.text = Hadoken
step.2.glyphs = _QCF_+^P
step.2.stateno = 7000
step.2.isproj = true
```

#### `step.X.ishelper`
> **Optional** field which specifies whether the step is actually a helper hitting the dummy.
> Using this flag is **mandatory** if the step is a hit inflicted on the dummy by a helper.
>> step.X.ishelper = *helper_bool* (boolean or comma-separated booleans) <br>
>
> Valid options are `true` and `false`.
> When `ishelper` is set to true, the state number and animation number (if specified) checked for validity should be that of the helper, not of the player.
> If unspecified, defaults to `false`.

Example:

```ini
[TrialDef, Volatile Doll]
step.1.text    = Volatile Doll
step.1.glyphs  = ^HP
step.1.stateno = 602
step.1.ishelper = true
```

#### `step.X.isproj`
> **Optional** field which specifies whether the step is a projectile hitting the dummy.
>> step.X.isproj = *proj_bool* (boolean or comma-separated booleans) <br>
>
> Valid options are `true` and `false`.
> When `isproj` is set to true, the step passes only when the projectile actually **connects** with the dummy, not when it is fired, and the state number checked for validity is the state the projectile was fired from (see [`step.X.stateno`](#stepxstateno)).
> This flag is **not needed** alongside a [`step.X.projid`](#stepxprojid), which already identifies the step as a projectile step - it is only required when the projectile is identified by `stateno` instead. Setting both is harmless.
> If unspecified, defaults to `false`.

Example:

```ini
[TrialDef, Hadoken]
step.1.text = Hadoken
step.1.glyphs = _QCF_+^P
step.1.stateno = 7000
step.1.isproj = true
```

#### `step.X.isguarded`
> **Optional** field which requires the player's move to be **blocked** by the dummy.
>> step.X.isguarded = *guarded_bool* (boolean or comma-separated booleans) <br>
>
> Valid options are `true` and `false`.
> The move is identified by `stateno` / `animno` as usual. Pair it with [`guardmode = auto`](#guardmode) so the dummy blocks.
> Use it to teach pressure that is safe on block, frame traps, or chip damage.
> `hitcount` sets how many blocked hits are needed.
> With `projid`, the step passes when one of those projectiles is blocked, and `stateno` is the state it was fired from. Only projectiles fired by the character itself count, not those fired by its helpers.
> Consecutive `isguarded` steps must form a true **blockstring** - see [Blocking, Blocked Moves and the Dummy's State](#blocking-blocked-moves-and-the-dummys-state).
> If unspecified, defaults to `false`.

Example:

```ini
[TrialDef, Safe Pressure]
guardmode = auto

step.1.text = Crouching Light Kick
step.1.glyphs = _D^LK
step.1.stateno = 430
step.1.isguarded = true

step.2.text = Standing Light Punch
step.2.glyphs = ^LP
step.2.stateno = 200
step.2.isguarded = true
```

#### `step.X.guard`
> **Optional** field which requires the **player** to block an attack. Mostly useful for lessons.
>> step.X.guard = *guard_type* (string or comma-separated strings) <br>
>
> Valid options are `any`, `high` (a standing block), `low` (a crouching block) and `air` (an air block).
> An unknown value is reported in the console and read as `any`.
> `hitcount` sets how many blocks are needed.
> Being hit instead of blocking resets the attempt and counts as a failure.
> Blocks are read from the common guard-hit states 150-155.
> A `guard` step needs no `stateno`. Give the dummy something to attack with: a [`dummybuttonjam`](#dummybuttonjam), a jump [`dummymode`](#dummymode), or a [`dummyscript`](#dummyscript).

Example:

```ini
[Lesson, Crouching Guard]
chapter = Defence
repeat = 3
dummypos = close
dummymode = crouch
dummybuttonjam = a
dummybuttondelay = 45

step.1.text = Block a crouching attack
step.1.glyphs = _DB
step.1.guard = low
```

#### `step.X.p2stateno`
> **Optional** field which checks the dummy's state.
>> step.X.p2stateno = *stateno* (integer, comma-separated integers, or integers separated by `|`) <br>
>
> On its own, the step passes when the dummy enters one of the listed states - for example `5100` (knocked down), or the state of a character-specific crumple.
> On a hit step, the hit only counts while the dummy is in that state.
> Rarely needed, but handy for "knock them down" or "hit them while they're in X" objectives.

Example:

```ini
[Lesson, Knockdown]
step.1.text = Sweep the dummy off its feet
step.1.glyphs = _D^HK
step.1.p2stateno = 5100
```

#### `step.X.validforvarvalpairs`
> **Optional** field which specifies a check against whether certain variable-value pairs are being met when the step is performed.
>> step.X.validforvarvalpairs = *var_1*, *val_1*, *var_2*, *val_2*, ... *var_n*, *val_n* (int, int) <br>
>
> *var_n* is the variable number, while *val_n* is the value of the variable for which the step would be valid.
> Note the order in which variable-value pairs are specified. **Every** pair must hold.
> These pairs are checked for all microsteps that make up the step.
> While this functionality is similar to [`showforvarvalpairs`](#showforvarvalpairs), it differs in that it does not support the `|` operand.
> Defaults to *nil* if unspecified (not checked).

Example:

```ini
[TrialDef, A-Groove Custom Combo]
; For CVS_raiden by H"
; var(30) = 2 (A-Groove)
; var(47) = 1 (Custom Combo active)

showforvarvalpairs = 30,2

step.1.text               = Custom Activation
step.1.glyphs             = ^HP_+^HK
step.1.stateno            = 4200
step.1.hitcount           = 0
step.1.validfortickcount  = 300

step.2.text               = Taunt
step.2.glyphs             = ^S
step.2.validforvarvalpairs = 47,1
step.2.stateno            = 195
step.2.hitcount           = 0
step.2.validfortickcount  = 300

step.3.text               = Weak Giant Bomb
step.3.glyphs             = ~B_CHG_F^LP
step.3.validforvarvalpairs = 47,1
step.3.stateno            = 1400

step.4.text               = Crazy Train
step.4.glyphs             = _QCF_QCF^LP
step.4.stateno            = 3100
```

> [!TIP]
> This functionality is useful if you want to force a step to be executed when a certain variable-value pair is set.
> For instance, verifying that the character is in a Custom Combo state.

#### `step.X.validfortickcount`
> **Optional** field which specifies a grace period after the step passes, during which the next step can still be performed.
>> step.X.validfortickcount = *ticks* (integer or comma-separated integers) <br>
>
> *ticks* is the number of frames during which the combo counter may drop to 0 without resetting the attempt, as long as the next step lands inside them.
> Use it for links, for moves the combo counter doesn't join up, and for non-hitting setup steps such as a taunt or a Custom Combo activation.
> If the window runs out before the next step passes, the attempt resets and counts as a failure: always when the next step is a `guard`, `isguarded` or `p2stateno` step, and otherwise once no combo is still running.
> Blocking and blocked steps can open a window too.

> [!TIP]
> Inject a step that does not hit into a combo sequence by giving it `hitcount = 0` and a `validfortickcount` window. See the A-Groove Custom Combo example above.

## Blocking, Blocked Moves and the Dummy's State

`guard`, `isguarded` and `p2stateno` steps are judged on what happens on screen, not on the combo counter, so they work where nothing ever hits.

- **`guard`** passes when the player blocks: `high` is a standing block, `low` a crouching block, `air` an air block, `any` any of them. Being hit instead resets the attempt and counts as a failure.
- **`isguarded`** passes when the player's own move is blocked by the dummy.
- **Blockstrings.** Two or more `isguarded` steps in a row (or comma-separated parts of one step) must be a true blockstring: each block has to land while the dummy is still in blockstun from the one before (guard-hit states 150-155). If the dummy recovers in between, the attempt resets and counts as a failure - unless the step before sets [`validfortickcount`](#stepxvalidfortickcount).
- **`p2stateno`** on its own passes when the dummy enters one of the listed states. On a hit step, the hit only counts while the dummy is in that state.

A step that hits can follow one of these steps, or any other step that doesn't hit: block then punish, or dash then attack, are both valid entries.
A combo that drops still sends the player back to the first step.

Example of a block-then-punish lesson:

```ini
[Lesson, Punish a Block]
chapter = Basics
dummypos = close
dummybuttonjam = b
dummybuttondelay = 60

page.1.text = When an attack is blocked, the attacker is open for a moment. Block the dummy's kick, then hit back before it recovers.

step.1.text = Block the kick
step.1.glyphs = _B
step.1.guard = high
step.2.text = Punish with a crouching jab
step.2.glyphs = _D_+^X
step.2.stateno = 400
```

## How to Handle Projectiles

A projectile step passes only when the projectile actually connects with the dummy - not when it is fired. There are two ways to identify the projectile:

- **By `projid`** - the ID given to the projectile in the character's `Projectile` sctrl (`ProjID`, `projid`, or `id`). A `projid` alone marks the step as a projectile step; [`isproj`](#stepxisproj) is not needed alongside it.
- **By `stateno` + `isproj = true`** - the state the projectile was **fired from**. This is the legacy approach and is still fully supported.

Rules of thumb:

- Use `|` where a character fires more than one projectile for the same move, or where the ID is an expression - e.g. `projid = 3005|3006` for `ID = 3005 + (var(5) = 2)`.
- Add `stateno` alongside `projid` when a character reuses one ID across several moves. For example, CvS Sagat reuses ProjID `1000` across states `1000` / `1050` / `1070`; `projid = 1000` with `stateno = 1070` isolates the heavy Tiger Shot.
- If the `Projectile` sctrl declares no ID, it defaults to `0`, so `projid = 0` matches every ID-less projectile - pair it with `stateno` to narrow it down.
- A step with `isproj = true` and no `projid` matches on `stateno` alone and still requires a connect.
- `projid` has no effect when `hitcount = 0`.
- For a projectile fired **by way of a helper**, the `stateno` to check is the **root's** move state, not the helper's own state number.
- To require a projectile to be **blocked**, add [`isguarded = true`](#stepxisguarded).

```ini
[TrialDef, Shinku Hadoken]
step.1.text = Shinku Hadoken
step.1.glyphs = _QCF_QCF^P
step.1.stateno = 7300
step.1.projid = 7300

[TrialDef, EX Hadoken]
; ID = 7000 + (var(5) = 2) -> either 7000 or 7001
step.1.text = EX Hadoken
step.1.glyphs = _QCF^P^P
step.1.projid = 7000|7001
```

## How to Handle Helpers

If a step is a hit the dummy takes from one of the player's **helpers** (rather than from the player directly), the step **must** set [`step.X.ishelper = true`](#stepxishelper). Otherwise the hit will not register.

When `ishelper` is set:

- `step.X.stateno` (and `animno`, if used) refer to the **helper's** state and animation numbers, not the player's.
- A helper that fires a projectile is handled as a projectile step, not a helper step - see [How to Handle Projectiles](#how-to-handle-projectiles). In that case `stateno` is the root's move state.

> [!TIP]
> If you are having a hard time identifying the helper's state and/or animation number during the desired hit, open `external/mods/dojo/dojo.lua` and search for `Can uncomment this sec to debug helper/proj data`.
> You will find a block of `print` statements commented out - uncomment those, then boot Ikemen from a terminal window and enter Trials with the character.
> The terminal will read out the ID, source, ProjID, state and animation number on each hit.

## Full Examples

### A `trials.def`

A sample `trials.def` for `kfm_zss`, referenced from its def with `trials = trials.def`.

```ini
[TrialDef, KFM's First Trial]
chapter = Basics
step.1.text = Strong Kung Fu Palm
step.1.glyphs = _QDF^Y
step.1.stateno = 1010

;---------------------------------------------

[TrialDef, Kung Fu Throw]
chapter = Basics
step.1.text = Kung Fu Throw
step.1.glyphs = [_B/_F]_+^Y
step.1.stateno = 810
step.1.isthrow = true

;---------------------------------------------

[TrialDef, Kung Fu Taunt]
chapter = Basics
textbox.en = This is an English textbox!
textbox.es = Este es un cuadro de texto en español.

step.1.text.en = Kung Fu Taunt
step.1.text.es = Kung Fu Pulla
step.1.glyphs = ^S
step.1.stateno = 195
step.1.hitcount = 0

;---------------------------------------------

[TrialDef, Kung Fu Juggle Combo]
chapter = Combos
; The dummy starts in the right corner; d+w puts both sides back.
dummypos = right-corner
page.1.text = Juggle the dummy in the corner. Start with the Kung Fu Knee.
hint = Cancel the crouching jab into the palm as soon as it hits.
hintafter = 3

step.1.text = Kung Fu Knee and Extra Kick
step.1.glyphs = _F_F_+^K_.^K
step.1.stateno = 1060, 1055

step.2.text = Crouching Jab
step.2.glyphs = _D_+^X
step.2.stateno = 400

step.3.text = Weak Kung Fu Palm
step.3.glyphs = _QCF_+^X
step.3.stateno = 1000

;---------------------------------------------

[TrialDef, Kung Fu Super Cancel]
chapter = Combos

step.1.text = Jumping Strong Kick
step.1.glyphs = _AIR^B
step.1.stateno = 640

step.2.text = Standing Kick Chain
step.2.glyphs = ^A_-^B
step.2.stateno = 230, 240

step.3.text = Fast Kung Fu Zankou
step.3.glyphs = _QDF^A^B
step.3.stateno = 1420

step.4.text = Triple Kung Fu Palm
step.4.glyphs = _QDF_QDF^P
step.4.stateno = 3000
step.4.hitcount = 3
```

### A Character Guide `tutorial.def`

Referenced from `kfm.def` with `tutorial = tutorial.def`.

```ini
[Lesson, Kung Fu Palm]
chapter = Basics
repeat = 3

page.1.title = Kung Fu Palm
page.1.text = Kung Fu Man's main special. It travels forward and knocks the opponent away.\nLight is fast; strong reaches further.

hint = Quarter circle forward: down, down-forward, forward - then punch.
hintafter = 2

demoscript = 4:D, 3:D+F, 3:F, 1:F+x, 40:_
demoafter = 3

step.1.text = Kung Fu Palm (any strength)
step.1.glyphs = _QCF^P
step.1.stateno = 1000|1010

[Lesson, Punish a Block]
chapter = Basics
dummypos = close
dummybuttonjam = b
dummybuttondelay = 60

page.1.text = When an attack is blocked, the attacker is open for a moment. Block the dummy's kick, then hit back before it recovers.

step.1.text = Block the kick
step.1.glyphs = _B
step.1.guard = high
step.2.text = Punish with a crouching jab
step.2.glyphs = _D_+^X
step.2.stateno = 400

[Lesson, Kung Fu Juggle]
chapter = Combos
dummypos = right-corner

step.1.text = Kung Fu Knee, Extra Kick
step.1.glyphs = _F_F_+^K_.^K
step.1.stateno = 1060, 1055

step.2.text = Crouching Jab
step.2.glyphs = _D_+^X
step.2.stateno = 400

step.3.text = Light Kung Fu Palm
step.3.glyphs = _QCF_+^X
step.3.stateno = 1000
```

### Game-Wide Lessons

The module's own `external/mods/dojo/gametutorial.def` is the fullest example of game-wide lessons, in two chapters (Movement and Defence): pages, repeats, hints, demos, blocking steps and a scripted dummy mixup.
Because it only uses the common states (walking `20`, crouching `10`/`11`, jumping `40`, running `100`, hopping back `105`, and guard states `150`-`155`), it works with any MUGEN-standard character.
Copy it as the starting point for your own game's tutorial.

## Tips and Tricks

- **Start from the samples.** The `kfm_zss` examples above and the shipped `gametutorial.def` exercise most of the common patterns. Reach for `showforvarvalpairs` or projectile IDs only once those make sense.
- **Non-hitting steps** (movement, taunts, teleports, stance changes, Custom Combo activations) need `step.X.hitcount = 0`. Pair with `step.X.validfortickcount` to hold the checking window open until the following step lands.
- **Condensed steps vs. the `|` operand.** Use comma-separated (condensed) values when every listed state must be passed **in sequence** within one step - magic series, target combos, multi-part moves. Use `|` when **any one** of several values should satisfy a single check - typically a move whose state number changes with button strength but where strength does not matter.
- **Chapters.** Decide up front whether a file uses `chapter` at all. If any entry declares one, undeclared entries fall under **Other**; if none do, the list stays flat. Committing to chapters for every entry reads better than a handful of chaptered ones.
- **Groove / mode branching.** `showforvarvalpairs` lets a single file carry every groove's or mode's trials; only the entries whose variable-value pairs match the player's selection are offered after round start.
- **Write lessons as a teacher, trials as a test.** Lessons benefit from pages, hints, `repeat` and demos; trials are usually just steps, maybe with a textbox. Both modes support every feature, so use what fits.
- **Gate your lessons.** A game tutorial usually reads best when lessons open one at a time. Turn that on per source in `config.ini` under [`[Gating]`](Configuration.md#gating).
- **Watch the console.** Every typo, unknown key, unreadable script or missing step number is reported there, prefixed `Dojo:`.
