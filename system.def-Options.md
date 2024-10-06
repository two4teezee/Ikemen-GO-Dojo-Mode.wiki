Using this external module allows full customization of the trials mode in system.def, with sprites in `system.sff` or in `trials.sff`, if so desired. 
If you are using `trials.sff`, make sure you point to it in the system.def's [Files] section as `trialsbgdef = trials.sff`.

The universal trials mode supports **vertical** trials readouts, and **horizontal** readouts as seen in KOF XIV, among other games. 
The sample `system.def` included in this file can be configured to support either layouts, but as shown, it is configured to work exclusively with default assets (only uses fonts and stock glyphs, for instance). 
Below you'll find a brief summary of screenpack features supported by trials mode. 
For more detail, please consult the example `system.def` templates provided in this file for both vertical and horizontal layouts.

You can make the trials mode look as fancy or as basic as you want. 
The `system.def` trials mode example included in the readme only leverage "stock" Ikemen fonts and sprites in the most minimal way possible.

For a complete implementation, refer to [readme.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/README.md). 
This wiki page provides greater detail on each parameters in that example.

## General Trials Mode Options

### trialslayout 
> trialslayout = *layout* (string) <br>
>> Specifies trials layout, valid values for *layout* are 'vertical' or 'horizontal` (default: vertical).
> This field affects scrolling logic (vertical or line returns conforming to a window parameter defined later) and the manner in which the trials are displayed. 
>More information on the attributes of vertical and horizontal trial layouts can be found below in the section covering trialstep options.

Example:
```ini
trialslayout = vertical
```

### trialsresetonsuccess
> trialsresetonsuccess = *resetbool* (string) <br>
>> Specifies whether a fade animation and a reset to center stage is triggered when a trial is completed successfully. 
> Valid options are 'true' or 'false' (default: false).
> When set to `true`, triggers the `fadeout` animation, resets character positions after each trial success (except the final one), then triggers the `fadein` animation. Can be changed in the pause menu.

Example:
```ini
trialsresetonsuccess = true
```

### selscreenpalfx

> [!NOTE]
> `selscreenpalfx` affects the Trials Select Screen. 
> Specifying values here will apply the specified palFX characteristics to character portraits for characters **without** a trials definition file.

> [!TIP]
> All `selscreenpalfx` settings are optional.

> #### selscreenpalfx.color = *color* (int) <br>
>> *color* affects the color level of the palette (applied before invertall, add and mul) - if value is 0, the palette will be greyscale; if value is 256, there is no change in palette; values in between will have an intermediate effect (default: 256, range 0 to 256).
>
> #### selscreenpalfx.invertall = *inv* (int)<br>
>> If *inv* is non-zero, then the colors in the palette will be inverted (applied before effects of add and mul), creating a "film negative" effect (default: 0, range 0 to 256).
>
> #### selscreenpalfx.sinadd = *ampl_r, ampl_g, ampl_b, period* (int, int, int, int)<br>
>> *ampl_r, ampl_g, ampl_b,* and *period* create an additional sine-wave palette addition effect (period specifies the period of the sine wave in game ticks, and the amplitude parameters control the amplitude of the sine wave for the respective components) (default: 0,0,0, range 0 to 256).
>
> #### selscreenpalfx.mul = *mul_r, mul_g, mul_b* (int, int, int)<br>
>> Each add component is added to the appropriate component of the palette, and the result is multiplied by the appropriate mul component divided by 256 (default: 256,256,256, range 0 to 256).
>
> #### selscreenpalfx.add = *add_r, add_g, add_b* (int, int, int)<br>
>> See *mul* explanation below.

Example:
```ini
selscreenpalfx.color = 256
selscreenpalfx.invertall = 0
selscreenpalfx.sinadd = 0, 0, 0, 0
selscreenpalfx.mul = 100, 100, 100
selscreenpalfx.add = 0, 0, 0
```

### fadein and fadeout

> [!NOTE]
> The `fadein` and `fadeout` parameters set the fade when the characters are being repositioned to center stage; therefore, `fadein` and `fadeout` parameters are only used when `trialsresetonsuccess` is set to `true`. 
> These parameters are consistent with all `fadein` and `fadeout` implementations.

> [!CAUTION]
> `fadein.time` and `fadeout.time` must be equal to or greater than 2.
> This issue may be resolved at a later date.

> fadein.time = *duration* (int)<br>
>> *duration* is the length of time (measured in ticks) to fade the screen in, at the start of the scene. 
> Note that fadein.time does not affect the ending time of the scene.
> Defaults to `40` when unspecified.
>
> fadein.col = *r, g, b* (int, int, int)<br>
>> *r, g, b* represents the R,G and B values of the starting fade color. 
> Valid values for duration are from 0 (no fade) to the value of end.time. 
> Valid values for the *r, g, b* triplet are 0,0,0 (fade from black) and 255,255,255 (fade from white) only. 
> Other fade colors are currently not supported. 
> Defaults to `0,0,0` (fade from black) when unspecified.
>
> fadein.anim = *animno* (int)<br>
>> *animno* optionally specifies an animation for the fade, instead of a color fade as specified by *fadein.col*.
>
> fadeout.time = *duration* (int)<br>
> fadeout.col = *r, g, b* (int, int, int)<br>
> fadeout.anim = *animno* (int)<br>
>
>> Similar to the fadein parameters, except this fades the scene out.

Example:
```ini
fadein.time = 40
fadein.col = {0, 0, 0}
fadein.anim = -1
fadeout.time = 40
fadeout.col = {0, 0, 0}
fadeout.anim = -1
```

## trialtitle Options

> [!NOTE]
> In all following trialtitle options, *layout* is either *vertical* or *horizontal*.
> Trial title options can be separately specified for vertical and horizontal layouts. 
> Options between vertical and horizontal layouts are identical.

> [!TIP]
> All trial title options are optional.

### trialtitle.*layout*.pos
> trialtitle.*layout*.pos = *pos_x, pos_y* (int, int) <br>
>> Places origin for trial title elements. *pos_x* and *pos_y* are referefenced from the top left corner of the window.
> Defaults to `0,0` when unspecified.

### trialtitle.*layout*.text Options
> trialtitle.*layout*.text.offset = *offset_x, offset_y* (int, int) <br>
> trialtitle.*layout*.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
> trialtitle.*layout*.text.text = *string* (string)<br>
> trialtitle.*layout*.text.scale = *scale_x, scale_y* (int, int) <br>
> trialtitle.*layout*.text.font.height = *font_height* (int)<br>
>> Trial title text options support specifying an offset from `trialtitle.layout.pos`, a font, a text string to replace the trial name (should it not be provided in the trials definition file), a scale for the font, and a font height. 
> Notably, the `*.text.text` option allows the user to specify a default trial title string in case the trials definition file does not include a trial name where `%s` returns the trial number.

### trialtitle.*layout*.bg Options
> trialtitle.*layout*.bg.offset = *offset_x, offset_y* (int, int) <br>
> trialtitle.*layout*.bg.anim = *anim_no* (int)<br>
> trialtitle.*layout*.bg.spr = *spr_no* (int) <br>
> trialtitle.*layout*.bg.scale = *scale_x, scale_y* (int, int) <br>
> trialtitle.*layout*.bg.facing = *facing* (int) <br>
> trialtitle.*layout*.bg.displaytime = *time* (int)<br>
>> Trial title background options support all of the usual background options - offset (from `trialtitle.layout.pos`), animation or sprite, scaling, facing, and displaytime.
> The trial title background element is displayed behind the text.

### trialtitle.*layout*.front Options
> trialtitle.*layout*.front.offset = *offset_x, offset_y* (int, int) <br>
> trialtitle.*layout*.front.anim = *anim_no* (int)<br>
> trialtitle.*layout*.front.spr = *spr_no* (int) <br>
> trialtitle.*layout*.front.scale = *scale_x, scale_y* (int, int) <br>
> trialtitle.*layout*.front.facing = *facing* (int) <br>
> trialtitle.*layout*.front.displaytime = *time* (int)<br>
>> Trial title front background options support all of the usual background options - offset (from `trialtitle.layout.pos`), animation, sprite, scaling, and displaytime.
> The `front` element is displayed in front of the `bg` element.

Example:
```ini
; TRIALTITLE VERTICAL
trialtitle.vertical.pos = 140,140
trialtitle.vertical.text.offset = 0,-17
trialtitle.vertical.text.font = 2,0,1, 255, 200, 100
; trialtitle.vertical.text.text = "Trial: %s"
; trialtitle.vertical.text.scale = 
; trialtitle.vertical.text.font.height =
; trialtitle.vertical.bg.offset = 
; trialtitle.vertical.bg.spr = 
; trialtitle.vertical.bg.anim = 
; trialtitle.vertical.bg.scale = 
; trialtitle.vertical.bg.facing = 
; trialtitle.vertical.bg.displaytime = 
; trialtitle.vertical.front.offset = 
; trialtitle.vertical.front.spr = 
; trialtitle.vertical.front.anim = 
; trialtitle.vertical.front.scale = 
; trialtitle.vertical.front.facing = 
; trialtitle.vertical.front.displaytime = 

; TRIALTITLE HORIZONTAL
trialtitle.horizontal.pos = 140,140
trialtitle.horizontal.text.offset = 0,-17
trialtitle.horizontal.text.font = 2,0,1, 255, 200, 100
; trialtitle.horizontal.text.text = "Trial: %s"
; trialtitle.horizontal.text.scale = 
; trialtitle.horizontal.text.font.height =
; trialtitle.horizontal.bg.offset =
; trialtitle.horizontal.bg.spr = 
; trialtitle.horizontal.bg.anim =
; trialtitle.horizontal.bg.scale = 
; trialtitle.horizontal.bg.facing = 
; trialtitle.horizontal.bg.displaytime = 
; trialtitle.horizontal.front.offset = 
; trialtitle.horizontal.front.spr = 
; trialtitle.horizontal.front.anim = 
; trialtitle.horizontal.front.scale = 
; trialtitle.horizontal.front.facing = 
; trialtitle.horizontal.front.displaytime = 
```

## trialsteps Options

> [!NOTE]
> These options are set universally for all trialsteps. 
> They are set for both vertical and horizontal layouts, and affect placement, spacing, and scrolling of all trial steps as described in the next section.
> In all following trialsteps options, *layout* is either *vertical* or *horizontal*

> [!TIP]
> The use of `trialsteps.layout.bg.*` is optional.

### trialsteps.*layout*.pos
> trialsteps.*layout*.pos = *pos_x, pos_y* (int, int) <br>
>> Specifies the origin from which all trial streps are drawn. 
> *pos_x* and *pos_y* are referenced from the top left corner of the window. 
> Defaults to `0,0` when unspecified.

### trialsteps.*layout*.spacing
> trialsteps.*layout*.spacing = *space_x, space_y* (int, int) <br>
>> Specifies the spacing between trial steps. 
> For `vertical` layouts, *space_y* is the vertical spacing between trial steps (setting a non-zero *space_x* will result in a staircase, not recommended). 
> For `horizontal` layouts, *space_x* is the spacing between the steps horizontally, while *space_y* is the spacing between rows of steps.
> The spacing dictates the absolute position of that trial step's displayed information (name, background elements, glyphs, etc.). 
> Keep this in mind if you are troubleshooting display errors.
> Defaults to `0,0` when unspecified.

### trialsteps.*layout*.window
> trialsteps.*layout*.pos = *x1, y1, x2, y2* (int, int, int, int) <br>
>> Specifies a window in which trial steps can be drawn, reference from top left corner of the window.
> This display window will be used to create automated scrolling or line returns, depending on the trial layout of choice. 
> For vertical layouts, based the size of each trial step is based on *pos_y*. 
> If the number of steps times *pos_y* exceeds the extent of the window, the scrolling logic will be enabled. 
> For horizontal layouts, the width of each step (tail and head elements, glyphs width, padding, etc.) is accumulated until the value would exceed the extent of the window, at which point a new row is created.
> Defaults to `0,0,0,0` when unspecified.

### trialsteps.horizontal.padding
> trialsteps.horizontal.padding = *pad* (int) <br>
>> This value is used in horizontal layouts to create padding between the glyphs for the trial step and the edges of the background elements.
> Used in `horizontal` layouts only. Sets the padding between glyphs and edges of the background element along the x (horizontal) axis. 
> Can be set to a negative value without resulting in glitches depending on the type of tail and head background element used.
> Defaults to `0` when unspecified.

### trialsteps.*layout*.bg Options
> trialsteps.*layout*.bg.offset = *offset_x, offset_y* (int, int) <br>
> trialsteps.*layout*.bg.spr = *spr_no* (int) <br>
> trialsteps.*layout*.bg.anim = *anim_no* (int)<br>
> trialsteps.*layout*.bg.scale = *scale_x, scale_y* (int, int) <br>
> trialsteps.*layout*.bg.facing = *facing* (int) <br>
> trialsteps.*layout*.bg.displaytime = *time* (int)<br>
>> `trialsteps` background options support all of the usual background options - offsets from `trialstep.layout.pos`, animation, sprite, scaling, facing, and displaytime. 
> This optional background element is displayed behind all other elements - `trialtitle` elements and all other trial steps elements (text and background).

Example:
```ini
; TRIALSTEPS VERTICAL 
trialsteps.vertical.pos = 140,150
trialsteps.vertical.spacing = 0,25
trialsteps.vertical.window = 100,175, 1180,550
; trialsteps.vertical.bg.offset = 
; trialsteps.vertical.bg.spr = 
; trialsteps.vertical.bg.anim = 
; trialsteps.vertical.bg.scale = 
; trialsteps.vertical.bg.facing = 
; trialsteps.vertical.bg.displaytime =   

; TRIALSTEPS HORIZONTAL 
trialsteps.horizontal.pos = 140,175
trialsteps.horizontal.spacing = 10,10
trialsteps.horizontal.window = 100,175, 1180,550
trialsteps.horizontal.padding = 10
; trialsteps.horizontal.bg.offset = 
; trialsteps.horizontal.bg.spr = 
; trialsteps.horizontal.bg.anim = 
; trialsteps.horizontal.bg.scale = 
; trialsteps.horizontal.bg.facing = 
; trialsteps.horizontal.bg.displaytime =  
```

## upcomingstep, currentstep, and completedstep Options

> [!NOTE]
> Text elements, various background elements, and palfx modifications for those background elements can be specified on a per-step type basis (whether the step is an upcoming step, a current step, or a completed step), and all of those can be defined individually for both vertical and horizontal trial layouts.

> [!NOTE]
> In all following trialsteps options, *layout* is either *vertical* or *horizontal*.
> *steptype* is either *upcomingstep*, *currentstep*, or *completedstep*.

### *steptype*.vertical.text Options
> *steptype*.vertical.text.offset = *pos_x*, *pos_y* (int, int) <br>
> *steptype*.vertical.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
> *steptype*.vertical.text.font.height = *font_height* (int)<br>
> *steptype*.vertical.text.scale = *scale_x, scale_y* (int, int)
>> `upcomingstep`, `currentstep` and `completedstep` text options support specifying an offset, a font, a text string to replace the trial name (should it not be provided in the trials definition file), a scale for the font, and a font height. 
> They are only displayed for vertical trial layouts.

### *steptype*.*layout*.bg Options
> *steptype*.*layout*.bg.offset = *offset_x, offset_y* (int, int) <br>
> *steptype*.*layout*.bg.spr = *spr_no* (int) <br>
> *steptype*.*layout*.bg.anim = *anim_no* (int)<br>
> *steptype*.*layout*.bg.scale = *scale_x, scale_y* (int, int) <br>
> *steptype*.*layout*.bg.facing = *facing* (int) <br>
> *steptype*.*layout*.bg.displaytime = *time* (int)<br>
>> `upcomingstep`, `currentstep` and `completedstep` background options support all of the usual background options - offsets from `trialstep.layout.pos`, animation, sprite, scaling, facing, and displaytime. 
> In `vertical` trial layouts, text and glyphs are displayed on top of this background element. 
> For `horizontal` trial layouts, the `bg` element is scaled to match the width of the glyphs for that step, plus the paddin specified on either side of the glyphs per `trialsteps.horizontal.padding` - therefore, you should select a background element that looks good when stretched. 
> For `horizontal` trial layouts, the `bg` element can be bookended by `bg.tail` and `bg.head` elements, as described below.

### *steptype*.horizontal.bg.tail and *steptype*.horizontal.bg.head Options
> *steptype*.horizontal.bg.tail.offset = *offset_x, offset_y* (int, int) <br>
> *steptype*.horizontal.bg.tail.spr = *spr_no* (int) <br>
> *steptype*.horizontal.bg.tail.anim = *anim_no* (int)<br>
> *steptype*.horizontal.bg.tail.scale = *scale_x, scale_y* (int, int) <br>
> *steptype*.horizontal.bg.tail.facing = *facing* (int) <br>
> *steptype*.horizontal.bg.tail.displaytime = *time* (int)<br>
> *steptype*.horizontal.bg.head.offset = *offset_x, offset_y* (int, int) <br>
> *steptype*.horizontal.bg.head.spr = *spr_no* (int) <br>
> *steptype*.horizontal.bg.head.anim = *anim_no* (int)<br>
> *steptype*.horizontal.bg.head.scale = *scale_x, scale_y* (int, int) <br>
> *steptype*.horizontal.bg.head.facing = *facing* (int) <br>
> *steptype*.horizontal.bg.head.displaytime = *time* (int)<br>
>> `upcomingstep`, `currentstep` and `completedstep` horizontal trial layouts support `tail` and `head` background elements to augment the `bg` elements displayed under the glyphs. 
> The `tail` and `head` background elements do not need to be the same size, nor do they need to be be present for `horizontal` trial layouts to display properly, but they enable shapes like arrows that maintain the desired shape.
> A graphical depiction of the relationship between `bg`, `tail` and `head` is shown below.

INSERT GRAPHIC HERE

### *steptype*.*layout*.bg.palfx and *steptype*.*layout*.glyphs.palfx Options
> *steptype*.*layout*.bg.palfx.color = *color* (int) <br>
> *steptype*.*layout*.bg.palfx.invertall = *inv* (int)<br>
> *steptype*.*layout*.bg.palfx.sinadd = *ampl_r, ampl_g, ampl_b, period* (int, int, int, int)<br>
> *steptype*.*layout*.bg.palfx.mul = *add_r, add_g, add_b* (int, int, int)<br>
> *steptype*.*layout*.bg.palfx.add = *mul_r, mul_g, mul_b* (int, int, int)<br>
> *steptype*.*layout*.glyphs.palfx.color = *color* (int) <br>
> *steptype*.*layout*.glyphs.palfx.invertall = *inv* (int)<br>
> *steptype*.*layout*.glyphs.palfx.sinadd = *ampl_r, ampl_g, ampl_b, period* (int, int, int, int)<br>
> *steptype*.*layout*.glyphs.palfx.mul = *add_r, add_g, add_b* (int, int, int)<br>
> *steptype*.*layout*.glyphs.palfx.add = *mul_r, mul_g, mul_b* (int, int, int)<br>
>> Both `bg` and `glyphs` for each respective *steptype* (`upcomingstep`, `currentstep` and `completedstep`) can receive `palfx` modifications, allowing for using the same sprites or anims for each *steptype* and simply changing the palette effect. 
> Note that for `horizontal` layouts, `bg.palfx` affects `bg`, `tail` and `head` elements.
> For more detailed descriptions of each options, please refer to the `selscreenpalfx` section.

Example:
```ini
; UPCOMINGSTEP, CURRENTSTEP, COMPLETEDSTEP OPTIONS
; upcomingstep shown, all same options available for currentstep and completedstep
; UPCOMINGSTEP VERTICAL
upcomingstep.vertical.text.offset = 0,0 
upcomingstep.vertical.text.font = 2,0,1
upcomingstep.vertical.text.font.height = 10
upcomingstep.vertical.text.scale = 1,1
upcomingstep.vertical.bg.offset = -10, -6
upcomingstep.vertical.bg.anim = -1
upcomingstep.vertical.bg.spr = 701,1
upcomingstep.vertical.bg.scale = 1,1
upcomingstep.vertical.bg.facing = 1
upcomingstep.vertical.bg.displaytime = -1 
upcomingstep.vertical.bg.palfx.color = 100
upcomingstep.vertical.bg.palfx.invertall = 0
upcomingstep.vertical.bg.palfx.sinadd = 256, 256, 256, 256
upcomingstep.vertical.bg.palfx.mul = 150, 150, 150
upcomingstep.vertical.bg.palfx.add = 0, 0, 0
upcomingstep.vertical.glyphs.palfx.color = 100
upcomingstep.vertical.glyphs.palfx.invertall = 0 
upcomingstep.vertical.glyphs.palfx.sinadd = 256, 256, 256, 256
upcomingstep.vertical.glyphs.palfx.mul = 150, 150, 150
upcomingstep.vertical.glyphs.palfx.add = 0, 0, 0

; UPCOMINGSTEP HORIZONTAL
upcomingstep.horizontal.bg.offset = 0, -14
upcomingstep.horizontal.bg.anim = -1
upcomingstep.horizontal.bg.spr = 703,0
upcomingstep.horizontal.bg.scale = 1,1
upcomingstep.horizontal.bg.facing = 1
upcomingstep.horizontal.bg.displaytime = -1 
upcomingstep.horizontal.bg.tail.offset = 0, -14
upcomingstep.horizontal.bg.tail.anim = -1
upcomingstep.horizontal.bg.tail.spr = 703,2
upcomingstep.horizontal.bg.tail.scale = 1,1
upcomingstep.horizontal.bg.tail.facing = 1
upcomingstep.horizontal.bg.tail.displaytime = -1 
upcomingstep.horizontal.bg.head.offset = 0, -14
upcomingstep.horizontal.bg.head.anim = -1
upcomingstep.horizontal.bg.head.spr = 703,1
upcomingstep.horizontal.bg.head.scale = 1,1
upcomingstep.horizontal.bg.head.facing = 1
upcomingstep.horizontal.bg.head.displaytime = -1 
upcomingstep.horizontal.bg.palfx.color = 100
upcomingstep.horizontal.bg.palfx.invertall = 0 
upcomingstep.horizontal.bg.palfx.sinadd = 0, 0, 0, 0
upcomingstep.horizontal.bg.palfx.mul = 0, 0, 0
upcomingstep.horizontal.bg.palfx.add = 0, 0, 0
upcomingstep.horizontal.glyphs.palfx.color = 100
upcomingstep.horizontal.glyphs.palfx.invertall = 0
upcomingstep.horizontal.glyphs.palfx.sinadd = 0, 0, 0, 0
upcomingstep.horizontal.glyphs.palfx.mul = 0, 0, 0
upcomingstep.horizontal.glyphs.palfx.add = 0, 0, 0
```

## Glyphs

> [!NOTE]
> In all following glyphs options, *layout* is either *vertical* or *horizontal*.
> *steptype* is either *upcomingstep*, *currentstep*, or *completedstep*.

> [!CAUTION]
> Usage of glyphs in `horizontal` layouts is currently mandatory. Using trials definition files that do not have glyphs specified for each trial step will crash Ikemen if trials mode is initialized in `horizontal` mode.

### glyphs.*layout*.offset
> glyphs.*layout*.offset = *offset_x, offset_y* (int, int) <br>
>> The offset for the glyphs is in reference to the absolute position of the trial step, which is computed by adding the values of `trialsteps.layout.pos` and the step number times the appropriate `trialsteps.layout.spacing` value.
> Defaults to `0,0` if left unspecified.

### glyphs.*layout*.scale
> glyphs.*layout*.scale = *scale_x, scale_y* (int, int) <br>
>> Specifies scaling for the glyphs.
> Will be overridden for `vertical` layouts if `scalewithtext` is set to `true` (see below).
> Defaults to `1,1` if left unspecified.

### glyphs.*layout*.spacing
> glyphs.*layout*.spacing = *space_x, space_y* (int, int) <br>
>> The *space_x* and *space_y* values indicate the spacing between each glyph on a single trial step.
> Defaults to `0,0` if left unspecified.

### glyphs.vertical.align
> glyphs.vertical.align = *align_val* (int) <br>
>> Valid *align_val* values are `-1`, `0` and `1` for right, center, and left alignment, respectively.
> Defaults to `1` if left unspecified.
> Only specifiable for vertical layouts as glyphs are always centered on the background element in horizontal layouts.

### glyphs.vertical.scalewithtext
> glyphs.vertical.scalewithtext = *bool* (bool) <br>
>> The `scalewithtext` option is only available for vertical layouts and lets the trial mode scale the glyphs according to the selected font height. 
> Valid values are `true` or `false` - defaults to `false` when unspecified.
> Defaults to `false` if left unspecified.

Example:
```ini
; GLYPHS VERTICAL
glyphs.vertical.offset = 244,3
glyphs.vertical.scale = 0.3125,0.3125
glyphs.vertical.spacing = 0,0
glyphs.vertical.align = -1
glyphs.vertical.scalewithtext = false

; GLYPHS HORIZONTAL
glyphs.horizontal.offset = 0,-3
glyphs.horizontal.scale = 0.4, 0.4
glyphs.horizontal.spacing = 0,0
```

## Trial Counter and Timer

> [!NOTE]
> Trial mode provides a variety of counters and timers that can be displayed to augment the player's experience. 
> The `trialcounter` can be used to display which trial the player is on, and two timers are made available: `currenttrialtimer` and `totaltrialtimer`. 
> The purpose of `currenttrialtimer` is to track the time spent on a single trial and it therefore resets every time a new trial is attempted.
> The purpose of `totaltrialtimer` is to track the time elapsed in the trial mode so far. 
> Therefore, it is blanked for the remainder of the trial mode session if the currently attempted trial is changed by the player.

> [!TIP]
> The use of `trialcounter`, `currenttrialtimer` and `totaltrialtimer` is optional.

### trialcounter
> trialcounter.pos = *pos_x, pos_y* (int, int) <br>
>> Specifies the origin from which `trialcounter` is drawn. 
> *pos_x* and *pos_y* are referenced from the top left corner of the window. 
> Defaults to `0,0` when unspecified.

> trialcounter.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> Specifies font number, bank, alignment, and *r, g, b* values if the font supports it.

> trialcounter.scale = *scale_x, scale_y* (int, int) <br>
>> Sets the scale for the `trialcounter` font.
> Defaults to `1,1` when unspecified.

> trialcounter.font.height = *font_height* (int)<br>
>> Sets the font height, as desired.

> trialcounter.text = *tc_string* (string)<br>
>> Sets the string to be displayed by the trial counter.
> Accepts two modifiers, `%s` (current trial number) and `%t` (total number of trials).

> trialcounter.allclear.text = *tc_ac_string* (string)<br>
>> Sets the string to be displayed by the trial counter when all trials have been cleared.

> trialcounter.notrialsdata.text = *tc_nt_string* (string)<br>
>> Sets the string to be displayed by the trial counter when no trials data has been found.
> Only displayed when a character without a valid trials definition file has been loaded into trials mode.

### totaltrialtimer
> totaltrialtimer.pos = *pos_x, pos_y* (int, int) <br>
>> Specifies the origin from which `totaltrialtimer` is drawn. 
> *pos_x* and *pos_y* are referenced from the top left corner of the window. 
> Defaults to `0,0` when unspecified.

> totaltrialtimer.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> Specifies font number, bank, alignment, and *r, g, b* values if the font supports it.

> totaltrialtimer.scale = *scale_x, scale_y* (int, int) <br>
>> Sets the scale for the `totaltrialtimer` font.
> Defaults to `1,1` when unspecified.

> totaltrialtimer.font.height = *font_height* (int)<br>
>> Sets the font height, as desired.

> totaltrialtimer.text = *ttt_string* (string)<br>
>> Sets the string to be displayed by the total trial timer.
> Accepts one modifier, `%s`, which is the total trial time.

### currenttrialtimer
> currenttrialtimer.pos = *pos_x, pos_y* (int, int) <br>
>> Specifies the origin from which `currenttrialtimer` is drawn. 
> *pos_x* and *pos_y* are referenced from the top left corner of the window. 
> Defaults to `0,0` when unspecified.

> currenttrialtimer.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> Specifies font number, bank, alignment, and *r, g, b* values if the font supports it.

> currenttrialtimer.scale = *scale_x, scale_y* (int, int) <br>
>> Sets the scale for the `currenttrialtimer` font.
> Defaults to `1,1` when unspecified.

> currenttrialtimer.font.height = *font_height* (int)<br>
>> Sets the font height, as desired.

> currenttrialtimer.text = *ttt_string* (string)<br>
>> Sets the string to be displayed by the current trial timer.
> Accepts one modifier, `%s`, which is the current trial time.

Example:
```ini
; TRIALS COUNTER AND TIMERS
trialcounter.pos = 10,710
trialcounter.font = 1,0,1
trialcounter.scale = 2,2
; trialcounter.font.height	=
trialcounter.text = "Trial %s of %t"
trialcounter.allclear.text = "All Trials Clear"
trialcounter.notrialsdata.text = "No Trials Data Found"
totaltrialtimer.pos	= 1270,690
totaltrialtimer.font = 1,0,-1
totaltrialtimer.scale = 2,2
; totaltrialtimer.font.height =
totaltrialtimer.text = "Trial Timer: %s"
currenttrialtimer.pos = 1270,710
currenttrialtimer.font = 1,0,-1
currenttrialtimer.scale = 2,2
; currenttrialtimer.font.height	=
currenttrialtimer.text = "Current Trial: %s"
```