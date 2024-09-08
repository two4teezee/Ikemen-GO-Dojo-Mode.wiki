Using this external module allows full customization of the trials mode in system.def, with sprites in `system.sff` or in `trials.sff`, if so desired. If you are using `trials.sff`, make sure you point to it in the system.def's [Files] section as `trialsbgdef = trials.sff`.

The universal trials mode supports **vertical** trials readouts, and **horizontal** readouts as seen in KOF XIV, among other games. The sample `system.def` included in this file can be configured to support either layouts, but as shown, it is configured to work exclusively with default assets (only uses fonts and stock glyphs, for instance). Below you'll find a brief summary of screenpack features supported by trials mode. For more detail, please consult the example `system.def` templates provided in this file for both vertical and horizontal layouts.

You can make the trials mode look as fancy or as basic as you want. The `system.def` trials mode example included in the readme only leverage "stock" Ikemen fonts and sprites in the most minimal way possible.

For a complete implementation, refer to [readme.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/README.md). This wiki page provides greater detail on each parameters in that example.

## resetonsuccess 
Valid options are "true" and "false". When set to "true", resets character positions after each trial success (except the final one). Defaults to "false" if not specified. Can optionally specify fadein and fadeout parameters - will default to shown values.

## trialslayout
Valid options are `"vertical"` and `"horizontal"`. Defaults to "vertical" if not specified. This field affects scrolling logic (vertical or line returns) and the manner in which the trials are stepped. The horizontal trials layout can accept additional background elements for each step type called `tail` and `head` - more information on this in later sections.

## selscreenpalfx
selscreenpalfx affects the Trials Select Screen. Specifying values here will apply the specified palFX characteristics to character portraits WITHOUT trials files in the trials select screen. Valid subfields pf selscreenpalfx are as follows:
> **selscreenpalfx.color**: an integer value from 256 (full color) to 0 (grayscale)

> selscreenpalfx.invertall: 

> selscreenpalfx.sinadd = 0, 0, 0, 0

> selscreenpalfx.mul = 100, 100, 100

> selscreenpalfx.add = 0, 0, 0