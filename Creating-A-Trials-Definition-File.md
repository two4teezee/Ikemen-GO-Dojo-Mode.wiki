Trials data are created on a per-character basis. 
To specify new trials for a character, you'll want to create a new file in the character's folder to hold the trials data. 
For the purposes of this tutorial, I name this file `trials.def`, but you can call it whatever you want. 
As mentioned before, each character gets its own `trials.def`. 
You can specify as many trials as you want, in any order you want.

A sample `trials.def` for `kfm_zss` is provided as part of the [readme.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/README.md#kfm_zss-sample-trial-definition-file). 
The trials are presented to the player in the order in which they are listed in `trials.def`, unless the file uses difficulty tiers (see [Trial Difficulty](#trialdifficulty) below). 
Detailed information for each configurable parameter can be found in this template.

## Editing the Character's `.def` File

First, modify the character's definition file so that Ikemen knows to read the trials data for that character. 
In the character's `.def` file (e.g. `kfm_zss.def` for `kfm_zss`), under `[Files]`, add the line `trials = trials.def`.

```ini
[Files]
trials = trials.def        ;Ikemen feature: Trials mode data
```

The filename after `trials =` must match whatever you named your trials definition file.

## `[TrialDef]` Options

Each trial within the `trials.def` file is introduced by the `[TrialDef]` lead-in. 
Some options can be generally specified for the entirety of the trial, while each trial step can be defined separately.

### Trial Name
> To specify a trial name, include it in the `[TrialDef]` lead-in after a comma.
>> [TrialDef, *name*] (string)<br>
>
> If the trial name is unspecified, the Trials Mode will automatically use the trial order number as the trial name.

Example:

```ini
[TrialDef, KFM's First Trial]
trialstep.1.text = Strong Kung Fu Palm
trialstep.1.glyphs = _QDF^Y
trialstep.1.stateno = 1010
```

### Trial Options
The following options are set for the current trial only, but are true for every trial step.

> [!TIP]
> Unless you plan on having the dummy do anything specific, you can leave these fields unspecified in the trial definition!

#### trial.difficulty
> Sorts the trial into a difficulty tier.
>> trial.difficulty = *difficulty* (string) <br>
>
> Valid options for *difficulty* are `Beginner`, `Intermediate`, `Advanced`, and `Expert` (case-insensitive).
> When at least one trial in the file declares a difficulty, the [Trial Select](trialsmode.def-Options.md#trial-select-menu-trialsmenu-options) screen presents the trials behind a difficulty filter that the player cycles with left and right, and each filter keeps its own "cleared" tally.
> Trials that do not declare a difficulty are collected under the **Other** filter.
> If **no** trial in the file declares a difficulty, there is nothing to filter by: the list stays flat and in def order, exactly as it did before this feature existed.
> An unrecognised value is ignored (the trial is treated as uncategorised) and a warning is printed to the console.
> Defaults to uncategorised ("Other") if unspecified.

Example:

```ini
[TrialDef, KFM's First Trial]
trial.difficulty = Beginner
trialstep.1.text = Strong Kung Fu Palm
trialstep.1.glyphs = _QDF^Y
trialstep.1.stateno = 1010
```

#### trial.dummymode
> Sets the dummy's stance or jump.
>> trial.dummymode = *dummymode* (string) <br>
>
> Valid options for *dummymode* are `stand`, `crouch`, `jump`, `wjump`, `fjump`, `bjump`, `fwjump`, and `bwjump`.
> Defaults to `stand` if unspecified.
>
> - `jump` jumps straight up; `fjump` and `bjump` jump forward and backward, relative to the way the dummy is facing.
> - `wjump` adds the extra mid-air jump; `fwjump` and `bwjump` are its forward and backward versions.
>
> In the jump modes the dummy keeps jumping for the whole trial. See [`trial.dummyjumpdelay`](#trialdummyjumpdelay) to space the jumps out, and [`trial.dummybuttonjam`](#trialdummybuttonjam) to make each jump a jump attack.
#### trial.guardmode
> Sets the dummy's guard mode.
>> trial.guardmode = *guardmode* (string) <br>
>
> Valid options for *guardmode* are `none` and `auto`.
> Defaults to `none` if unspecified.
#### trial.dummybuttonjam
> Sets the dummy's repeated button press. 
> Useful when the trial is a counter move or similar mechanic.
>> trial.dummybuttonjam = *button* (string) <br>
>
> Valid options for *dummybuttonjam* are `none`, `a`, `b`, `c`, `x`, `y`, `z`, `start`, `d` and `w`.
> Defaults to `none` if unspecified.
>
> In `stand` and `crouch` the button is pressed repeatedly, every [`trial.dummybuttondelay`](#trialdummybuttondelay) frames.
> With a jump [`trial.dummymode`](#trialdummymode), the dummy instead presses the button **once per jump**, in the air, which makes it a jump attack.

#### trial.dummybuttondelay
> Sets the timing of the dummy's button press. Has no effect unless [`trial.dummybuttonjam`](#trialdummybuttonjam) is set.
>> trial.dummybuttondelay = *frames* (integer) <br>
>
> In `stand` and `crouch`, *frames* is the number of frames between presses. Defaults to `11`.
> In the jump modes, *frames* is the number of frames after takeoff before the jump attack is pressed. Defaults to `0`.

#### trial.dummyjumpdelay
> Sets how long the dummy waits after landing before it jumps again.
>> trial.dummyjumpdelay = *frames* (integer) <br>
>
> Defaults to `0`. It only applies to the jump modes, and has no effect in `stand` or `crouch`.
> The extra mid-air jump of the `wjump`, `fwjump` and `bwjump` modes is not delayed.

Example:

```ini
[TrialDef, Kongoshin (Low)]
; Set dummy to spam crouching sweep
trial.dummymode = crouch
trial.guardmode = none
trial.dummybuttonjam = c

trialstep.1.text = Kongoshin (Low)
trialstep.1.glyphs = _DSB^LP
trialstep.1.stateno = 1610
```

Example of a jump attack:

```ini
[TrialDef, Anti-Air]
; Dummy jumps forward and presses y 8 frames after takeoff,
; then waits 30 frames after landing before the next jump
trial.dummymode = fjump
trial.dummybuttonjam = y
trial.dummybuttondelay = 8
trial.dummyjumpdelay = 30
trial.dummypos = far
```

#### trial.textbox
> Optionally specified field for textbox to be displayed for the trial.
> Textboxes can be toggled on and off in the pause menu, or in the screenpack definition file.
> You can use these textboxes to give the player hints, or teach them about the trial they are performing.
> Note that `trial.textbox` also has multilingual support.
>> trial.textbox = *textbox_text* (string) <br>
>> (optional) trial.textbox.*language_code* = *language_textbox_text* (string) <br>
>
> You can use `\n` inside of *textbox_text* to have a line return in the text box.
> *language_code* uses [ISO 639 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) such as `en` for English, `ja` for Japanese and `es` for Spanish.
> If a language is specified in the config for Ikemen GO, or if the language is changed through the Options Menu, Trials Mode will look for a `trials.textbox.*language_code*` that matches the selected language.
> If a match cannot be found, it will default to `trial.textbox.en`, if found, or `trial.textbox`, if found.

Example:

```ini
[TrialDef, KFM's First Trial]
trial.textbox = 'This is KFM's first trial. Good luck!'
```

#### trial.playerlife and trial.dummylife
> Optionally specified field to set the player's and/or dummy's life to a desired value for that trial.
> This is particularly useful for characters that have access to special moves or features with low life totals, or to demonstrate the damage potential of certain combos.
>> trial.playerlife = *player_life_value* (integer)
> trial.dummylife = *dummy_life_value* (integer)
>
> *player_life_value* and *dummy_life_value* are integer values for the life points that should be set.
> This is an absolute value, not a percentage.
> When these optional fields are not specified, player and dummy life are set to their max life values.

Example:

```ini
[TrialDef, KFM's Critical Life Super]
trial.playerlife = 100
trial.dummylife = 250
```

#### trial.playerpos and trial.dummypos
> Optionally specified field to set player's and/or dummy's position respective to the stage (and each other) to a desired value for that trial.
> This is particularly useful for trials that have specific conditions for success, such as starting from a corner.
> Note that the player can also hit `d` and `w` at the same time to reset the trial to the specified position (or back to center stage).
>> trial.playerpos = *player_pos* (string)
> trial.dummypos = *dummy_pos* (string)
>
> Valid values for *player_pos* and *dummy_pos* are `left-corner`, `right-corner`, `far`, `medium`, and `close`.
> One or both of *player_pos* and *dummy_pos* can be specified.
> For instance, setting *dummy_pos* to `far` but not specifying *player_pos* will move the player and dummy to center stage and set them far apart.
> If one of *player_pos* or *dummy_pos* are specified as `left-corner`, `right-corner` but the other is left blank, it will default to `medium`.
>
> When *dummy_pos* is `close`, `medium` or `far` and the dummy has something to do (a jump [`trial.dummymode`](#trialdummymode) or a [`trial.dummybuttonjam`](#trialdummybuttonjam)), the dummy walks back to that distance before each action. A `stand` or `crouch` dummy with no button jam is never moved.

Example:

```ini
[TrialDef, KFM's Corner Combo]
trial.dummypos = right-corner
```

#### trial.validforvarvalpairs

> [!WARNING]
> The Variable-Value Pairs functionality is advanced.
> **It is highly recommended you familiarize yourself with the KFM example `trials.def` before moving to this section.**
> For the purposes of this section, we use Warusaki3's excellent CVS Ryu, which can be found [here](https://www.mediafire.com/folder/j8srioxidnmi6/CVS). 
> Thanks to this character's complexity, we can explore advanced functionality of trials mode definition files.
> A sample `trials.def` meant for Warusaki3's CVS Ryu that you can experiment with is available [here](https://github.com/two4teezee/Ikemen-GO-Sample-Trials-Definition-Files).

Variable-Value Pairs is an **optional** feature that is useful for characters that use grooves or have alternate selectable modes.
Using this feature, you can create branching trials for a character, all in a single file.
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
id0.5.3 --> id0.5.4[stuff]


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

id10.9 -- Evil Ryu, C-Groove --> id10.10.1[C-Groove Level 2 Shinkuu Hadoken Cancel]
id10.9 -- Evil Ryu, A-Groove --> id10.11.1[A-Groove Normal Ryu Ground Starter Custom]
id10.9 -- Evil Ryu, P-Groove --> id10.12.1[P-Groove Super Cancel Combo]
id10.9 -- Evil Ryu, S-Groove --> id10.13.1[S-Groove Combo]
id10.9 -- Evil Ryu, N-Groove --> id10.14.1[N-Groove Combo]
id10.9 -- Evil Ryu, K-Groove --> id10.15.1
id10.9 -- Evil Ryu, EX-Groove --> id10.16.1
```
With this function, you can create a single trials file for your multi-mode character.

> [!NOTE]
> The trials definition file is parsed after round start.
> Trials which do not meet the desired variable-value pair are parsed out after round start, and will not be accessible until the trials session is restarted. 
> Because the variables that hold a character's groove or mode do not exist until the match is up, a character with **any** trial using `trial.showforvarvalpairs` always uses the "start" [Trial Select](trialsmode.def-Options.md#trialslistdisplay) view (shown over the frozen pair), even when the screenpack requests the pre-fight "select" view.

> Use this option to show a trial only when specific variable values are met.
> Used for characters with grooves or multiple modes selected before the start of a match.
>> trial.validforvarvalpairs = *var_1*, *val_1*, *val_2*, *var_2*, ... *var_n*, *val_n* (int, int) <br>
>
> Will show the trial only if any number of variables are set to the corresponding value.
> *var_n* is the variable number, while *val_n* is the value of the variable for which the trial should be displayed.
> Note the order in which variable-value pairs are specified.
>
> Optionally, multiple valid values can be specified for a single variable, acting as an "OR" statement.
> Values should be separated by the "|" character, as demonstrated below.

Example:

```ini
; Show trial only when the player has selected Normal Ryu (var(12) = 0) 
[TrialDef, Shinkuu Hadoken] 
trial.showforvarvalpairs = 12, 0

trialstep.1.text 		= Shinkuu Hadoken
trialstep.1.glyphs 	    = _QCF_QCF^P
trialstep.1.stateno 	= 7300
trialstep.1.isproj      = true

[TrialDef, Close Shin Shoryuken]
; Show trial only when the player has selected Normal Ryu (var(12) = 0) and is in C-, P-, N-, K-, or EX-Groove (var(20) = 0, 2, 4, 5, or 6)
trial.showforvarvalpairs = 12, 0, 20, 0|2|4|5|6

trialstep.1.text = Shin Shoryuken (Close)
trialstep.1.glyphs = _QCF_QCF^K
trialstep.1.stateno = 3500, 3501
```

### `trialstep` Options
Trial steps are the lifeblood of a trials definition.
They define each step that must be fulfilled for the trial to be completed successfully.
There is a wide gamut of trial step options that allow users to cover just about every scenario for a trial; of course, if you use the trials mode for your custome game, it is possible that you would need to implement additional functionality not captured in these options.
Please consult this section carefully and take a look at the examples, which provide ideas on how each field can be used to achieve your objectives.
The table below provides a simple cheat sheet on the different trialstep options.

| Option Name                       | Description                                              | Mandatory? | Microsteps? | 'OR' Operand? | Default Value |
| --------------------------------- | -------------------------------------------------------- | ---------- | ----------- | ------------- | ------------- |
| `trialstep.X.text`                | Trial step description                                   | No         | N/A         | No            | ""            |
| `trialstep.X.glyphs`              | Glyphs for trial step                                    | Yes        | N/A         | No            | N/A           |
| `trialstep.X.stateno`             | State number(s) to be checked to pass trial step         | Yes\*      | Yes         | Yes           | N/A           |
| `trialstep.X.animno`              | Animation number(s) to be checked to pass trial step     | No         | Yes         | Yes           | `nil`         |
| `trialstep.X.projid`              | Projectile ID(s) to be checked to pass trial step        | No         | Yes         | Yes           | `nil`         |
| `trialstep.X.hitcount`            | Hit count to pass trial step. Can be set to 0            | No         | Yes         | No            | `1`           |
| `trialstep.X.isthrow`             | Flags whether the trial step is a throw                  | No         | Yes         | No            | `false`       |
| `trialstep.X.iscounterhit`        | Flags whether the trial step is a counter hit            | No         | Yes         | No            | `false`       |
| `trialstep.X.ishelper`            | Flags whether the trial step is a hit from a helper      | No         | Yes         | No            | `false`       |
| `trialstep.X.isproj`              | Flags whether the trial step is a projectile             | No         | Yes         | No            | `false`       |
| `trialstep.X.validforvarvalpairs` | Checks variable/value pairs to pass trial step           | No         | No          | Yes           | `nil`         |
| `trialstep.X.validfortickcount`   | Retains trial step validity for the specified tick count | No         | Yes         | No            | `nil`         |

> [!NOTE]
> \* `trialstep.X.stateno` is mandatory **except** on a step whose `trialstep.X.projid` already identifies the projectile on its own - see [`trialstep.X.projid`](#trialstepxprojid) and [How to Handle Projectiles](#how-to-handle-projectiles).

> [!TIP]
> Most trialstep options are not mandatory, meaning they don't have to be specified.
> If they are not specified, the default will be used by Trials Mode for that trial step.

> [!TIP]
> For options that support Microsteps, you can specify a single value, or a set of comma-separated values.
> This capability allows you to specify a sequence of states, animation numbers, etc. in a single trial step. 
> This can be useful for chains, target combos, or multi-hit/multi-part moves that you would prefer to be considered in a single step.
> Note that using this capability will require all other specified comma-separable fields for that trial step to also use comma-separated values.
> It might sound a little weird here, but check out the examples and it will all make sense!

> [!TIP]
> For some trialsteps options, the 'OR' operand (specified using the `|` character) can be used to allow a trialstep to be met by multiple different values.
> This capability is useful for normal moves that have different state or animation numbers based on the strength of the button used, but where trial success is not dependent on that button strength.
> Examples will be provided throughout.

#### `trialstep.X.text`
> Optional field for text to be displayed for the trial step.
> Note that `trialstep.X.text` has optional multilingual support.
>> trialstep.X.text = *trialstep_text* (string) <br>
>> trialstep.X.text.*language_code* = *trialstep_lang_text* (string) <br>
>
> Only displayed in vertical trials layout.
> *language_code* uses [ISO 639 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) such as `en` for English, `ja` for Japanese and `es` for Spanish.
> If a language is specified in the config for Ikemen GO, or if the language is changed through the Options Menu, Trials Mode will look for a `trialstep.X.text.*language_code*` that matches the selected language.
> If a match cannot be found, it will default to `trialstep.X.text.en`, if found, or `trialstep.X.text`, if found.

#### `trialstep.X.glyphs`
> **Mandatory** field for glyphs associated with the trial step.
>> trialstep.X.glyphs = *glyph_string* (string) <br>
>
> Same syntax as movelist glyphs. 
> Glyphs are displayed in vertical and horizontal trials layouts.
> See Ikemen-GO's [glyph documentation](https://github.com/ikemen-engine/Ikemen-GO/wiki/Miscellaneous-info#movelists) for syntax.

#### `trialstep.X.stateno` 
> **Mandatory** field specifying a state that has to be met for the trial step to be passed.
> The one exception is a step whose [`trialstep.X.projid`](#trialstepxprojid) already identifies the projectile: there, `stateno` may be safely omitted.
>> trialstep.X.stateno = *stateno* (integer, comma-separated integers, or integers separated by `|`) <br>
>
> Specifies the state the player, projectile, or helper is in during the trialstep.
> The state number is the primary verification vehicle for each trialstep, and is therefore a mandatory field in the general case.
> All other options presented from here on out can be thought of as "modifiers" to this monitored state.
>
> On a **projectile** step, `stateno` means the state the projectile was **fired from** - the module records this when the projectile spawns.
> For a projectile fired by way of a helper, this is the **root's** move state (for example, `1000` for a Hadoken thrown by a helper out of state `1000`), not the helper's own state number.

Example:

```ini
[TrialDef, Standing Light Punch]
trialstep.1.text = Standing Light Punch
trialstep.1.glyphs = ^X		
trialstep.1.stateno = 200

[TrialDef, Standing Punch Chain]
trialstep.1.text = Standing Light to Strong Punch Chain		
trialstep.1.glyphs = ^X_-^Y			
trialstep.1.stateno = 200, 210 ;Microstep example

[TrialDef, Shoryuken]
trialstep.1.text.en = Shoryuken ;English text
trialstep.1.text.ja = 昇龍拳 ;Japanese text
trialstep.1.glyphs = _DSF^P		
trialstep.1.stateno = 1200|1210|1220 ;'OR' operand example
```

#### `trialstep.X.animno`
> **Optional** field which specifies the animation the player, projectile, or helper is in during the trialstep.
>> trialstep.X.animno = *animno* (integer or comma-separated integers) <br>
>
> Specifying the animation of the trial step can help differentiate for moves of varying strengths as they generally share state numbers.
> If unspecified, the animation number is not checked for trial validity.

Example: 

```ini
[TrialDef, Light Shoryuken]
trialstep.1.text = Light Shoryuken
trialstep.1.glyphs = _DSF^LP		
trialstep.1.stateno = 1100
trialstep.1.animno = 1100

[TrialDef, Hard Shoryuken]
trialstep.1.text = Hard Shoryuken
trialstep.1.glyphs = _DSF^HP		
trialstep.1.stateno = 1100
trialstep.1.animno = 1120
```

#### `trialstep.X.projid`
> **Optional** field which specifies the ID given to a projectile by the character's `Projectile` sctrl.
>> trialstep.X.projid = *projid* (integer, comma-separated integers, or integers separated by `|`) <br>
>
> Character authors spell the ID parameter `ProjID`, `projid`, or plain `id` in the `Projectile` sctrl; whichever they use, that value is what goes here.
> The step passes on the frame a projectile carrying that ID connects with the dummy.
> A `projid` is enough on its own to mark a step as a projectile step - [`trialstep.X.isproj`](#trialstepxisproj) is not needed alongside it (setting both is harmless).
> Use `|` where a character fires more than one projectile for the same move, or where the ID is an expression - for example `projid = 3005|3006` for a `Projectile` sctrl with `ID = 3005 + (var(5) = 2)`.
> `projid` has no effect when `hitcount` is `0`.
> See [How to Handle Projectiles](#how-to-handle-projectiles) for the full picture.
> Defaults to `nil` (not checked) if unspecified.

Example:

```ini
[TrialDef, Hadoken]
trialstep.1.text = Hadoken
trialstep.1.glyphs = _QCF_+^P
trialstep.1.stateno = 7000
trialstep.1.projid = 7000

[TrialDef, Heavy Tiger Shot]
; CvS Sagat reuses ProjID 1000 across states 1000/1050/1070 - stateno isolates the heavy version.
trialstep.1.text = Heavy Tiger Shot
trialstep.1.glyphs = _QCF^HP
trialstep.1.stateno = 1070
trialstep.1.projid = 1000
```

#### `trialstep.X.hitcount`
> **Optional** field which specifies the number of hits for the trial step.
> Can be set to `0` for moves that do not hit, such as taunts, teleports, etc.
>> trialstep.X.hitcount = *numofhits* (integer or comma-separated integers) <br>
>
> An important feature if you want to guarantee that a trial step only is valid if a *minimum* number of hits is met.
> Can also be set to `0` for moves that do not hit, such as taunts, teleports, etc.
> If unspecified, assumes that the trialstep or each microstep has a hitcount of 1.

Example: 

```ini
[TrialDef, Ashura Senku]
trial.showforvarvalpairs = 12, 10

trialstep.1.text = Ashura Senku
trialstep.1.glyphs = _DSF_+^P^P
trialstep.1.stateno = 1401
trialstep.1.hitcount = 0
```

#### `trialstep.X.isthrow`
> **Optional** field which specifies whether the trialstep is a throw.
> Note that trialsteps involving a throw will likely not register if this is not set to `true`.
>> trialstep.X.isthrow = *throw_bool* (boolean or comma-separated booleans) <br>
>
> Valid options are `true` and `false`.
> Technicaly equivalent to setting `hitcount` to `0` - setting `isthrow` to `true` sets `hitcount` to `0`, but this flag was retained to improve readability and continued support of legacy trials definition files.
> If unspecified, defaults to `false`.

Example: 

```ini
[TrialDef, Shun Goku Satsu]
trial.showforvarvalpairs = 12, 10

trialstep.1.text = Shun Goku Satsu
trialstep.1.glyphs = ^LP^LP_F^LK^HP
trialstep.1.stateno = 3301
trialstep.1.isthrow = true
```

#### `trialstep.X.iscounterhit`
> **Optional** field which specifies whether the trialstep is a counter hit.
>> trialstep.X.iscounterhit = *counter_bool* (boolean or comma-separated booleans) <br>
>
> Valid options are `true` and `false`.
> Will only validate the trial step or microstep if the movehit registered as a counter hit.
> Obviously will not work if `hitcount` is set to `0`.
> If unspecified, defaults to `false`.

Example: 

```ini
[TrialDef, Counterhit Crouching MK to Hadoken]
trial.dummybuttonjam = x

trialstep.1.text = Crouching Medium Kick
trialstep.1.glyphs = _D^MK
trialstep.1.stateno = 440
trialstep.1.iscounterhit = true

trialstep.2.text = Hadoken
trialstep.2.glyphs = _QCF_+^P
trialstep.2.stateno = 7000
trialstep.2.isproj = true
```

#### `trialstep.X.ishelper`
> **Optional** field which specifies whether the trialstep is actually a helper hitting the trials dummy.
> Using this flag is **mandatory** if the trial step is a movehit inflicted on the dummy by a helper.
>> trialstep.X.ishelper = *helper_bool* (boolean or comma-separated booleans) <br>
>
> Valid options are `true` and `false`.
> When `ishelper` is set to true, the state number and animation number (if specified) checked for trial validity should be that of the helper, not of the player.
> If unspecified, defaults to `false`.

Example: 

```ini
[TrialDef, Volatile Doll]
trialstep.1.text 		= Volatile Doll
trialstep.1.glyphs 	    = ^HP
trialstep.1.stateno     = 602
trialstep.1.ishelper    = true
```

> [!TIP]
> If you're having a hard time identifying the helper's state and/or animation number during the desired movehit, open `trials.lua` and search for `print`. 
> You should find a block of three print statements commented out - uncomment those, then boot up Ikemen using a terminal window, and go in trials mode with the desired character.
> Monitor the terminal window - it'll give you a read out of the helper state and animation number on movehit!

#### `trialstep.X.isproj`
> **Optional** field which specifies whether the trialstep is a projectile hitting the trials dummy.
>> trialstep.X.isproj = *proj_bool* (boolean or comma-separated booleans) <br>
>
> Valid options are `true` and `false`.
> When `isproj` is set to true, the step passes only when the projectile actually **connects** with the dummy, not when it is fired, and the state number checked for validity is the state the projectile was fired from (see [`trialstep.X.stateno`](#trialstepxstateno)).
> This flag is **not needed** alongside a [`trialstep.X.projid`](#trialstepxprojid), which already identifies the step as a projectile step - it is only required when the projectile is identified by `stateno` instead. Setting both is harmless.
> If unspecified, defaults to `false`.

Example: 

```ini
[TrialDef, Hadoken]
trialstep.1.text = Hadoken
trialstep.1.glyphs = _QCF_+^P
trialstep.1.stateno = 7000
trialstep.1.isproj = true
```

> [!TIP]
> Because projectiles often reuse the same state and animation number across strengths, `stateno` alone cannot always tell two projectiles apart. Use [`trialstep.X.projid`](#trialstepxprojid) - and where a single ID is reused across moves, pair `projid` with `stateno` to narrow it down.

#### `trialstep.X.validforvarvalpairs`
> **Optional** field which specifies a check against whether certain variable-value pairs are being met at the time of trialstep validity.
>> trialstep.X.validforvarvalpairs = *var_1*, *val_1*, *val_2*, *var_2*, ... *var_n*, *val_n* (int, int) <br>
>
> *var_n* is the variable number, while *val_n* is the value of the variable for which the trialstep would be valid.
> Note the order in which variable-value pairs are specified.
> Additionally, these variable-value pairs will be checked for validity for all microsteps that make up a trialstep.
> While this functionality is similar to `trial.showforvarvalpairs`, it differs in that it does not support the "|" operand.
> Defaults to *nil* if unspecified (not checked).

Example: 

```ini
[TrialDef, A-Groove Custom Combo]
; For CVS_raiden by H"
; var(30) = 2 (A-Groove)
; var(47) = 1 (Custom Combo active)

trial.showforvarvalpairs        = 30,2

trialstep.1.text 		        = Custom Activation
trialstep.1.glyphs 	            = ^HP_+^HK
trialstep.1.stateno 	        = 4200
trialstep.1.hitcount            = 0
trialstep.1.validfortickcount   = 300

trialstep.2.text 		        = Taunt
trialstep.2.glyphs 	            = ^S
trialstep.2.validforvarvalpairs = 47,1
trialstep.2.stateno 	        = 195
trialstep.2.hitcount            = 0
trialstep.2.validfortickcount   = 300

trialstep.3.text 		        = Weak Giant Bomb
trialstep.3.glyphs 	            = ~B_CHG_F^LP
trialstep.3.validforvarvalpairs = 47,1
trialstep.3.stateno 	        = 1400

trialstep.4.text 		        = Weak Giant Bomb
trialstep.4.glyphs 	            = ~B_CHG_F^LP
trialstep.4.validforvarvalpairs = 47,1
trialstep.4.stateno 	        = 1400

trialstep.5.text 		        = Weak Giant Bomb
trialstep.5.glyphs 	            = ~B_CHG_F^LP
trialstep.5.validforvarvalpairs = 47,1
trialstep.5.stateno 	        = 1400

trialstep.6.text 		        = Crazy Train
trialstep.6.glyphs 	            = _QCF_QCF^LP
trialstep.6.stateno 	        = 3100
```

> [!TIP]
> This functionality is useful if you want to force a trial step to be executed when a certain variable-value pair is set.
> For instance, verifying that the character is in a Custom Combo state.

#### `trialstep.X.validfortickcount`
> **Optional** field which specifies a grace period from the time the trial step validity is met until the next trial step can be performed.
>> trialstep.X.validfortickcount = *ticks* (integer or comma-separated integers) <br>
>
> *ticks* is an integer specifying the number of ticks for which the trials mode will keep the current trial step validity state "alive".
> This validity period ends when either a number of ticks greater than *ticks* has elapsed, a movehit was caused by a move state other than the one being checked for the next trial step, or the player has successfully moved on to the next trial step.

Example: 

```ini
[TrialDef, A-Groove Custom Combo]
; For CVS_raiden by H"
; var(30) = 2 (A-Groove)
; var(47) = 1 (Custom Combo active)
trial.showforvarvalpairs        = 30,2

trialstep.1.text 		        = Custom Activation
trialstep.1.glyphs 	            = ^HP_+^HK
trialstep.1.stateno 	        = 4200
trialstep.1.hitcount            = 0
trialstep.1.validfortickcount   = 300

trialstep.2.text 		        = Taunt
trialstep.2.glyphs 	            = ^S
trialstep.2.validforvarvalpairs = 47,1
trialstep.2.stateno 	        = 195
trialstep.2.hitcount            = 0
trialstep.2.validfortickcount   = 300

trialstep.3.text 		        = Weak Giant Bomb
trialstep.3.glyphs 	            = ~B_CHG_F^LP
trialstep.3.validforvarvalpairs = 47,1
trialstep.3.stateno 	        = 1400

trialstep.4.text 		        = Weak Giant Bomb
trialstep.4.glyphs 	            = ~B_CHG_F^LP
trialstep.4.validforvarvalpairs = 47,1
trialstep.4.stateno 	        = 1400

trialstep.5.text 		        = Weak Giant Bomb
trialstep.5.glyphs 	            = ~B_CHG_F^LP
trialstep.5.validforvarvalpairs = 47,1
trialstep.5.stateno 	        = 1400

trialstep.6.text 		        = Crazy Train
trialstep.6.glyphs 	            = _QCF_QCF^LP
trialstep.6.stateno 	        = 3100
```

> [!TIP]
> This functionality is useful if you want to inject a trial step which uses a move that does not hit in its trial sequence.
> For instance, you may elect the first step of a trial to be a taunt, or a Custom Combo activation which has a `hitcount` of `0`.
> Using `validfortickcount` would specify a window of time during which the next trial step validity check window remains active.

## How to Handle Projectiles

A projectile step passes only when the projectile actually connects with the dummy - not when it is fired. There are two ways to identify the projectile:

- **By `projid`** - the ID given to the projectile in the character's `Projectile` sctrl (`ProjID`, `projid`, or `id`). A `projid` alone marks the step as a projectile step; [`isproj`](#trialstepxisproj) is not needed alongside it.
- **By `stateno` + `isproj = true`** - the state the projectile was **fired from**. This is the legacy approach and is still fully supported.

Rules of thumb:

- Use `|` where a character fires more than one projectile for the same move, or where the ID is an expression - e.g. `projid = 3005|3006` for `ID = 3005 + (var(5) = 2)`.
- Add `stateno` alongside `projid` when a character reuses one ID across several moves. For example, CvS Sagat reuses ProjID `1000` across states `1000` / `1050` / `1070`; `projid = 1000` with `stateno = 1070` isolates the heavy Tiger Shot.
- If the `Projectile` sctrl declares no ID, it defaults to `0`, so `projid = 0` matches every ID-less projectile - pair it with `stateno` to narrow it down.
- A step with `isproj = true` and no `projid` matches on `stateno` alone and still requires a connect.
- `projid` has no effect when `hitcount = 0`.
- For a projectile fired **by way of a helper**, the `stateno` to check is the **root's** move state, not the helper's own state number.

```ini
[TrialDef, Shinku Hadoken]
trialstep.1.text = Shinku Hadoken
trialstep.1.glyphs = _QCF_QCF^P
trialstep.1.stateno = 7300
trialstep.1.projid = 7300

[TrialDef, EX Hadoken]
; ID = 7000 + (var(5) = 2) -> either 7000 or 7001
trialstep.1.text = EX Hadoken
trialstep.1.glyphs = _QCF^P^P
trialstep.1.projid = 7000|7001
```

## How to Handle Helpers

If a trial step is a movehit the dummy takes from one of the player's **helpers** (rather than from the player directly), the step **must** set [`trialstep.X.ishelper = true`](#trialstepxishelper). Otherwise the hit will not register.

When `ishelper` is set:

- `trialstep.X.stateno` (and `animno`, if used) refer to the **helper's** state and animation numbers, not the player's.
- A helper that fires a projectile is handled as a projectile step, not a helper step - see [How to Handle Projectiles](#how-to-handle-projectiles). In that case `stateno` is the root's move state.

> [!TIP]
> If you are having a hard time identifying the helper's state and/or animation number during the desired movehit, open `external/mods/trials/trials.lua` and search for `print`.
> You should find a block of `print` statements commented out - uncomment those, then boot Ikemen from a terminal window and enter Trials Mode with the character.
> The terminal will read out the helper (and projectile) state and animation number on each movehit.

## Tips and Tricks When Writing Your `trials.def` File

- **Non-hitting steps** (taunts, teleports, stance changes, Custom Combo activations) need `trialstep.X.hitcount = 0`. Pair with `trialstep.X.validfortickcount` to hold the checking window open until the following step lands.
- **Condensed steps vs. the `|` operand.** Use comma-separated (condensed) values when every listed state must be passed **in sequence** within one step - magic series, target combos, multi-part moves. Use `|` when **any one** of several values should satisfy a single check - typically a normal whose state number changes with button strength but where strength does not matter.
- **Difficulty tiering.** Decide up front whether a file uses `trial.difficulty` at all. If any trial declares one, undeclared trials fall under **Other**; if none do, the list stays flat. Mixing a handful of tiered trials with mostly-untiered ones tends to read worse than committing to one approach.
- **Groove / mode branching.** `trial.showforvarvalpairs` lets a single file carry every groove's or mode's trials; only the trials whose variable-value pairs match the player's selection survive parsing after round start.
- **Start from the `kfm_zss` sample** in the readme before reaching for `showforvarvalpairs` or projectile IDs - it exercises most of the common patterns.