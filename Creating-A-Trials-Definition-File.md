Trials data are created on a per-character basis. 
To specify new trials for a character, you'll want to create a new file in the character's folder to hold the trials data. 
For the purposes of this tutorial, I name this file `trials.def`, but you can call it whatever you want. 
As mentioned before, each character gets its own `trials.def`. 
You can specify as many trials as you want, in any order you want.

A sample `trials.def` for kfmZ is provided as part of the [readme.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/README.md#creating-a-characters-trials-definition-file). 
The trials are presented to the player in the order in which they are listed in `trials.def`. 
Detailed information for each configurable parameter can be found in this template.

## `[TrialDef]` Options

Each trial within the `trials.def` file is introduced by the `[TrialDef]` lead-in. 
Some options can be generally specified for the entirety of the trial, while each trial step can be defined separately.

### Trial Name

> [TrialDef, *name*] (string)<br>
>> To specify a trial name, include it in the `[TrialDef]` lead-in after a comma.
> If the trial name is unspecified, the Trials Mode will automatically use the trial order as the trial name.

Example:

```ini
[TrialDef, Trial Name]
```

### Trial Dummy Options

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

```ini
; Set dummy to spam crouching sweep
trial.dummymode = crouch
trial.guardmode = none
trial.dummybuttonjam = c
```

### Variable-Value Pairs

> trial.validforvarvalpairs = *var1*, *val1*, *val2*, *var2*, ... *var_n*, *val_n* (int, int) <br>
>> Will show the trial only if any number of variables are set to the corresponding value.
> *var_n* is the variable number, while *val_n* is the value of the variable for which the trial should be displayed.
> Note the order in which variable-value pairs are specified.

```ini
; Show trial only when the player has selected Evil Ryu (var(12) = 10) and is in S-Groove (var(20) = 3)
trial.showforvarvalpairs = 12, 10, 20, 3
```

> [!TIP]
> Variable-Value Pairs are useful for characters that use grooves or have alternate selectable modes.
> For the purposes of the wiki, we will use Warusaki3's excellent CVS Ryu, which can be found [here](https://www.mediafire.com/folder/j8srioxidnmi6/CVS). 
> A sample `trials.def` meant for Warusaki3's CVS Ryu that you can experiment with is available [here]().
> Don't forget to add `trials = trials.def` under `[Files]` to `cvsryu.def`!

> [!TIP]
> You can create branching trials for characters, all in a single file.
> The `trials.def` provided for CVS Ryu, as an example, has the following branching structure:
> ![image](https://github.com/user-attachments/assets/4a0f843d-9102-446a-af56-3b2c63d99a5a)
> With this function, you can create a single trials file for your multi-mode character.
> A showcase for this functionality using the aforementioned CVS Ryu `trials.def` can be seen below:

https://github.com/user-attachments/assets/499385c9-6879-42e1-812b-a190120a6c65


https://github.com/user-attachments/assets/904ecab3-2b80-429c-904a-744803c2f572

