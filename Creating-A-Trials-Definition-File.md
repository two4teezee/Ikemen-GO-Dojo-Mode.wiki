Trials data are created on a per-character basis. 
To specify new trials for a character, you'll want to create a new file in the character's folder to hold the trials data. 
For the purposes of this tutorial, I name this file `trials.def`, but you can call it whatever you want. 
As mentioned before, each character gets its own `trials.def`. 
You can specify as many trials as you want, in any order you want.

A sample `trials.def` for kfmZ is provided as part of the [readme.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/README.md#creating-a-characters-trials-definition-file). 
The trials are presented to the player in the order in which they are listed in `trials.def`. 
Detailed information for each configurable parameter can be found in this template.

> [!TIP]
> For the purposes of the wiki, we also make use of Warusaki3's excellent CVS Ryu, which can be found [here](https://www.mediafire.com/folder/j8srioxidnmi6/CVS). 
> Thanks to this character's complexity, we can explore advanced functionality of trials mode definition files.
> **It is highly recommended you familiarize yourself with the KFM example `trials.def` before moving to the CVS Ryu example.**
> A sample `trials.def` meant for Warusaki3's CVS Ryu that you can experiment with is available [here]().
> Don't forget to add `trials = trials.def` under `[Files]` to `cvsryu.def`!

## `[TrialDef]` Options

Each trial within the `trials.def` file is introduced by the `[TrialDef]` lead-in. 
Some options can be generally specified for the entirety of the trial, while each trial step can be defined separately.

### Trial Name

> [TrialDef, *name*] (string)<br>
>> To specify a trial name, include it in the `[TrialDef]` lead-in after a comma.
> If the trial name is unspecified, the Trials Mode will automatically use the trial order as the trial name.

Example:

```ini
[TrialDef, KFM's First Trial]
trialstep.1.text = Strong Kung Fu Palm
trialstep.1.glyphs = _QDF^Y
trialstep.1.stateno = 1010
```

### Trial Dummy Options

> [!TIP]
> Unless you plan on having the dummy do anything specific, you can leave these fields unspecified in the trial definition!

> trial.dummymode = *dummymode* (string) <br>
> trial.guardmode = *guardmode* (string) <br>
> trial.dummybuttonjam = *button* (string) <br>
>> The dummy mode for the trial can be specified using `trial.dummymode`. 
> Valid options for *dummymode* are `stand`, `crouch`, `jump`.
> Defaults to `stand` if unspecified.
>
>> The guard mode for the dummy can be specified using `trial.guardmode`.
> Valid options for *guardmode* are `none`, `auto`, and `random`.
> Defaults to `none` if unspecified.
>
>> The dummy can spam an attack button, if specified.
> Valid options for *button* are `none`, `a`, `b`, `c`, `x`, `y`, `z`, `start`, `d` and `w`.
> Defaults to `none` if unspecified.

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

### Variable-Value Pairs
> [!TIP]
> Variable-Value Pairs is an **optional** feature that is useful for characters that use grooves or have alternate selectable modes.
> Using this feature, you can create branching trials for a character, all in a single file.
> The `trials.def` provided for Warusaki3's CVS Ryu, as an example, has the following branching structure:
> ![image](https://github.com/user-attachments/assets/4a0f843d-9102-446a-af56-3b2c63d99a5a) <br>
> With this function, you can create a single trials file for your multi-mode character.

> [!NOTE]
> The trials definition file is parsed after round start.
> Trials which do not meet the desired variable-value pair are parsed out after round start, and will not be accessible until the trials session is restarted. 

> trial.validforvarvalpairs = *var1*, *val1*, *val2*, *var2*, ... *var_n*, *val_n* (int, int) <br>
>> Will show the trial only if any number of variables are set to the corresponding value.
>> *var_n* is the variable number, while *val_n* is the value of the variable for which the trial should be displayed.
>> Note the order in which variable-value pairs are specified.
>>
>> Optionally, multiple values can be specified for a single variable, acting as an "OR" statement.
>> Values should be separated by the "|" character, as demonstrated below.

Example:

```ini
; Show trial only when the player has selected Normal Ryu (var(12) = 0) 
[TrialDef, Shinkuu Hadoken] 
trial.showforvarvalpairs = 12, 0

trialstep.1.text 		= Shinkuu Hadoken
trialstep.1.glyphs 	    = _QCF_QCF_+^P
trialstep.1.stateno 	= 7300
trialstep.1.isproj      = true

[TrialDef, Close Shin Shoryuken]
; Show trial only when the player has selected Normal Ryu (var(12) = 0) and is in C-, P-, N-, K-, or EX-Groove (var(20) = 0, 2, 4, 5, or 6)
trial.showforvarvalpairs = 12, 0, 20, 0|2|4|5|6

trialstep.1.text = Shin Shoryuken (Close)
trialstep.1.glyphs = _QCF_QCF_+^K^K
trialstep.1.stateno = 3500, 3501
trialstep.1.numofhits = 1, 3
```
### `trialstep` Options and a Discussion on `trialstep`

Text

#### `trialstep.X.text` and `trialstep.X.glyphs`

> [!IMPORTANT]
> It is highly recommended that the `trialstep.X.text` and `trialstep.X.glyphs` fields be included with each `trialstep` to maximize compatibility.

> trialstep.X.text = *trialstep_name* (string) <br>
>> Optionally specified field for text to be displayed for the trial step.
> Only displayed in vertical trials layout.
>
> trialstep.X.glyphs = *glyph_string* (string) <br>
>> Same syntax as movelist glyphs. 
> Glyphs are displayed in vertical and horizontal trials layouts.
> See Ikemen-GO's [glyph documentation](https://github.com/ikemen-engine/Ikemen-GO/wiki/Miscellaneous-info#movelists) for syntax.

#### `trialstep.X.stateno` 

> trialstep.X.stateno = *stateno* (integer or comma-separated integers) <br>
>> **Mandatory** field which specifies the state the player, projectile, or helper is in during the trialstep.
>> The state number is the primary verification vehicle for each trialstep, and is therefore a mandatory field.
>> All other options presented from here on out can be thought of as "modifiers" to this monitored state.
>>
>> Trial

Example:

```ini
[TrialDef, Standing Light Punch]
trialstep.1.text = Standing Light Punch
trialstep.1.glyphs = ^X		
trialstep.1.stateno = 200

[TrialDef, Condensed Standing Punch Chain]
trialstep.1.text = Standing Light to Strong Punch Chain		
trialstep.1.glyphs = ^X_-^Y			
trialstep.1.stateno = 200, 210
```

> [!NOTE]
> The syntax for `trialstep` options is to include the `trialstep.` lead-in followed by the trial step number, then the option.
> The options specified for that trialstep are only valid for that trialstep.

