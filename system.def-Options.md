For a complete implementation, refer to [readme.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/README.md). This wiki page provides greater detail on each parameters in that example.

## resetonsuccess 
Valid options are "true" and "false". When set to "true", resets character positions after each trial success (except the final one). Defaults to "false" if not specified. Can optionally specify fadein and fadeout parameters - will default to shown values.

## trialslayout
Valid options are `"vertical"` and `"horizontal"`. Defaults to "vertical" if not specified. This field affects scrolling logic (vertical or line returns) and the manner in which the trials are stepped. The horizontal trials layout can accept additional background elements for each step type called `tail` and `head` - more information on this in later sections.

## selscreenpalfx
selscreenpalfx affects the Trials Select Screen. Specifying values here will apply the specified palFX characteristics to character portraits WITHOUT trials files in the trials select screen. Valid subfields pf selscreenpalfx are as follows:
> selscreenpalfx.color: an integer value from 256 (full color) to 0 (grayscale)

> selscreenpalfx.invertall: 

> selscreenpalfx.sinadd = 0, 0, 0, 0

> selscreenpalfx.mul = 100, 100, 100

> selscreenpalfx.add = 0, 0, 0