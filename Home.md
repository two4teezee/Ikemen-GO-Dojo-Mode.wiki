<center> <img width="271" height="116" alt="pure_logo" src="https://github.com/user-attachments/assets/bfb7bdda-f66d-40dc-98b1-77a4979bdbbe" /> </center>

Welcome to the Ikemen-GO Universal Trials Mode Wiki!

The Ikemen-GO Universal Trials Mode is a fully self-contained game mode that provides new screenpack features and engine features so that creators can create trials for their character creations, and fully customize the way the trials are presented. 

The mode ships as a drop-in module that lives entirely in `external/mods/trials/`. Ikemen GO automatically loads any module in that folder, so once the archive is extracted there is nothing to wire into `save/config.ini` - `trials.lua` registers itself, loads its own `trialsmode.def`, and adds `trials.zss` to the common states on its own.

The Trials Mode ships with several options for display of trials data inside the game mode, several ways of defining trials for characters, a variety of pause menu options to navigate the trials for each character, and the ability to apply palfx to character portraits in the Select Screen to easily convey which characters have valid Trials definition files.

Trials can optionally be sorted into **difficulty tiers** (Beginner, Intermediate, Advanced, Expert) and presented through a fully configurable **Trial Select** screen. A **Speedrun** mode runs the whole character against the clock, and **progress** - which trials are cleared, best times, and best full-run times - is saved per character to `save/trials.json`.

Here is an example of the Trials Mode in action, using the templates provided in `readme.md` when using Ikemen-GO with the [Ikemen GO base assets](https://github.com/ikemen-engine/Ikemen_GO-Elecbyte-Screenpack).

https://github.com/user-attachments/assets/c0d08e4e-ea2b-4c0e-bd4c-ca88552f112c

Here is yet another example of the Trials Mode in action when leveraging the advanced customization options it provides.

https://github.com/user-attachments/assets/45422137-2b38-46f4-8799-862c273dec77

## Wiki Pages

- **[Installation](Installation.md)** - how to add the module to your Ikemen GO install, set a default dummy and stage, and upgrade from 1.0.
- **[Creating A Trials Definition File](Creating-A-Trials-Definition-File.md)** - the `trials.def` authoring reference: trial and trial-step parameters, condensed steps, the `|` operand, projectiles, helpers, and variable-value pairs.
- **[trialsmode.def Options](trialsmode.def-Options.md)** - every UI parameter in the module's `trialsmode.def` (formerly `system.def`), including the Trial Select menu.
- **[Pause Menu Options](Pause-Menu-Options.md)** - the in-match pause menu, player preferences, Speedrun, and Progress.

