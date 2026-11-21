## Overview

The Trials Mode module ships with its own UI definition file, `trialsmode.def`, located at `external/mods/trials/trialsmode.def`.
It is loaded directly by `trials.lua` - it is not part of the screenpack's `system.def`, and it is not the file that holds the pause menu (that lives in the screenpack's `system.def`, merged from the module's `+system.def` - see [Pause Menu Options](Pause-Menu-Options.md)).

Everything under the module `trialsmode.def`'s `[Trials Mode]` section is what this page documents: title text, layout, the Trial Select menu, glyph and anim wiring, textbox styling, banners, counters and timers.

### Layouts

The universal trials mode supports **vertical** trials readouts, and **horizontal** readouts as seen in KOF XIV, among other games. 
The `trialsmode.def` shipped with the module is configured to support both layouts "out of the box" with the [`ikemen1` screenpack](https://github.com/ikemen-engine/Ikemen_GO-Elecbyte-Screenpack) at 1280x720. 
Below you'll find a reference for each parameter; for a working starting point, consult the shipped `external/mods/trials/trialsmode.def`, or the [readme.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/README.md).

## `[Trials Mode]` Options


### trialslocalcoord
> Sets the localcoord (authoring canvas) for every Trials Mode element.
>> trialslocalcoord = *width, height* (int, int)<br>
>
> Every position, offset and window on in this `trialsmode.def` is authored in this coordinate space.
> Defaults to `320,240` when unspecified.

Example:
```ini
trialslocalcoord = 1280,720
```

### trialslistdisplay
> Decides when, if ever, the player is asked which trial to start from.
>> trialslistdisplay = *mode* (string)<br>
>
> Valid values are `select`, `start`, and `off` (default: `start`).
> - `select` shows the [Trial Select](#trial-select-menu-trialsmenu-options) menu between stage select and the fight loading. Pressing menu/cancel on this pre-fight list goes back one step: to stage select, or to P2's character pick when the stage is fixed by [`TrialsStage`](Installation.md#default-character-and-stage).
> - `start` shows it once the match is up, over the frozen pair.
> - `off` never asks and starts on the first trial.
>
> The pause menu's **Trials List** works the same regardless of this setting.

> [!NOTE]
> `select` falls back to the `start` menu for any character whose trials use [`trial.showforvarvalpairs`](Creating-A-Trials-Definition-File.md#trialshowforvarvalpairs). Those trials are chosen by the player's groove or mode, and the variables holding it do not exist until the match is up, so asking before the fight would list every groove's trials.

Example:
```ini
trialslistdisplay = select
```

### trialsresetonsuccess
> Specifies whether a fade animation and a reset to center stage is triggered when a trial is completed successfully. 
>> trialsresetonsuccess = *resetbool* (bool)<br>
>
> Valid options are `true` or `false` (default: `false`).
> When set to `true`, triggers the `fadeout` animation, resets character positions after each trial success (except the final one), then triggers the `fadein` animation. Can be changed in the pause menu.

Example:
```ini
trialsresetonsuccess = true
```

### selscreenpalfx
Affects portaits diplayed on the Trials Select Screen. 
Specifying values here will apply the specified palFX characteristics to character portraits for characters **without** a trials definition file.
> [!TIP]
> All `selscreenpalfx` settings are optional.

#### selscreenpalfx.color
>> selscreenpalfx.color = *color* (int)<br>
>
> *color* affects the color level of the palette (applied before invertall, add and mul) - if value is 0, the palette will be greyscale; if value is 256, there is no change in palette; values in between will have an intermediate effect (default: 256, range 0 to 256).
#### selscreenpalfx.invertall
>> selscreenpalfx.invertall = *inv* (int)<br>
>
> If *inv* is non-zero, then the colors in the palette will be inverted (applied before effects of add and mul), creating a "film negative" effect (default: 0, range 0 to 256).
#### selscreenpalfx.sinadd
>> selscreenpalfx.sinadd = *ampl_r, ampl_g, ampl_b, period* (int, int, int, int)<br>
>
> *ampl_r, ampl_g, ampl_b,* and *period* create an additional sine-wave palette addition effect (period specifies the period of the sine wave in game ticks, and the amplitude parameters control the amplitude of the sine wave for the respective components) (default: 0,0,0, range 0 to 256).
#### selscreenpalfx.mul
>> selscreenpalfx.mul = *mul_r, mul_g, mul_b* (int, int, int)<br>
>
> Each add component is added to the appropriate component of the palette, and the result is multiplied by the appropriate mul component divided by 256 (default: 256,256,256, range 0 to 256).
#### selscreenpalfx.add
>> selscreenpalfx.add = *add_r, add_g, add_b* (int, int, int)<br>
>
> See *mul* explanation below.

Example:
```ini
selscreenpalfx.color = 256
selscreenpalfx.invertall = 0
selscreenpalfx.sinadd = 0, 0, 0, 0
selscreenpalfx.mul = 100, 100, 100
selscreenpalfx.add = 0, 0, 0
```

### fadein / fadeout
The `fadein` and `fadeout` parameters set the fade when the characters are being repositioned to center stage; therefore, `fadein` and `fadeout` parameters are only used when `trialsresetonsuccess` is set to `true`. 
These parameters are consistent with all `fadein` and `fadeout` implementations.

#### fadein.time and fadeeout.time

> [!CAUTION]
> `fadein.time` and `fadeout.time` must be equal to or greater than 2.
> This issue may be resolved at a later date.

>> fadein.time = *duration* (int)<br>
>> fadeout.time = *duration* (int)<br>
>
> *duration* is the length of time (measured in ticks) to fade the screen in, at the start of the scene. 
> Note that fadein.time does not affect the ending time of the scene.
> Defaults to `40` when unspecified.
#### fadein.col and fadeeout.col
>> fadein.col = *r, g, b* (int, int, int)<br>
>> fadeout.col = *r, g, b* (int, int, int)<br>
>
> *r, g, b* represents the R,G and B values of the starting fade color. 
> Valid values for duration are from 0 (no fade) to the value of end.time. 
> Valid values for the *r, g, b* triplet are 0,0,0 (fade from black) and 255,255,255 (fade from white) only. 
> Other fade colors are currently not supported. 
> Defaults to `0,0,0` (fade from black) when unspecified.
#### fadein.anim and fadeeout.anim
>> fadein.anim = *animno* (int)<br>
>> fadeout.anim = *animno* (int)<br>
>
> *animno* optionally specifies an animation for the fade, instead of a color fade as specified by *fadein.col*.

Example:
```ini
fadein.time = 40
fadein.col = {0, 0, 0}
fadein.anim = -1
fadeout.time = 40
fadeout.col = {0, 0, 0}
fadeout.anim = -1
```
### textbox
Trials definition files can specify textbox content on a per-trial basis.
This feature can be used to share hints about the trial, or include commentary on the current trial.
These options set the characteristics of the textbox.
Note that the textbox characteristics are the same whether the `trialslayout` is set to `vertical` or `horizontal`, unlike many of the other options we will review later.

> [!TIP]
> All `textbox` options are optional - if left unspecified, the trial title will not be displayed.

#### textbox.visible
> Specifies whether textboxes default to visible or not. 
>> textbox.visible = *bool* (bool) <br>
>
> Valid arguments are `true` and `false`.
> Defaults to `false` when unspecified.

> [!NOTE]
> Whether textboxes are shown is also a player preference (`Trials.Textboxes` = `show` / `hide` in `config.ini`), toggled from the pause menu, and that choice wins over `textbox.visible` on the next launch.
> 
#### textbox.anchor
> Which screen edge the textbox keeps its distance from at non-canvas aspects.
>> textbox.anchor = *anchor* (string) <br>
>
> `left`, `center` or `right`. Pinning it to `right` is what keeps its authored relationship to the step window when the stage is not 16:9 - `trialsteps.horizontal.window.withtextbox` stops against it on that side. See [Element Anchors](#element-anchors).
#### textbox.pos
>Places origin for textbox elements. 
>> textbox.pos = *pos_x, pos_y* (int, int) <br>
>
> *pos_x* and *pos_y* are referenced from the top left corner of the window.
> Defaults to `0,0` when unspecified.
#### textbox.text
> Specifies all properties for the contents of the textbox.
>> textbox.text.window = *x1*, *y1*, *x2*,*y2* (int, int, int, int)<br>
>> textbox.text.offset = *offset_x, offset_y* (int, int) <br>
>> textbox.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> textbox.text.scale = *scale_x, scale_y* (int, int) <br>
>> textbox.text.font.height = *font_height* (int)<br>
>> textbox.text.drawspeed = *speed* (int)<br>
>
> The 'window' argument specifies a window in which the text is drawn; the coordinates are drawn from `textbox.pos`.
> Textbox text options support specifying an offset from the top left corner of `textbox.text.window`, a font, a scale for the font, and a font height. 
> The `textbox.text.drawspeed` option allows for the text to be drawn one character at a time, the *speed* frames between characters.
#### textbox.title
> Optional title for the textbox that is drawn independent of the textbox contents as specified through `textbox.text`.
>> textbox.title.offset = *offset_x, offset_y* (int, int) <br>
>> textbox.title.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> textbox.title.text = *string* (string)<br>
>> textbox.title.scale = *scale_x, scale_y* (int, int) <br>
>> textbox.title.font.height = *font_height* (int)<br>
>> textbox.title.drawspeed = *speed* (int)<br>
>
> Textbox title options support specifying an offset from `textbox.pos`, a font, a text string for the textbox title, a scale for the font, and a font height. 
> The `textbox.title.text` option supports `%s` and `%n` arguments to display the trial number and the trial name, respectively.
#### textbox.overlay
> Textbox overlay options support drawing a solid color overlay window with an alpha channel, with coordinates offset from `textbox.pos`.
>> textbox.overlay.visible = *bool* (bool)<br>
>> textbox.overlay.window = *x1*, *y1*, *x2*,*y2* (int, int, int, int)<br>
>> textbox.overlay.col = *r, g, b* (int) <br>
>> textbox.overlay.alpha = *source_alpha, dest_alpha* (int, int) <br>
>
> Valid arguments for `textbox.overlay.visible` are `true` and `false`.
> The overlay is drawn under all other elements (`bg`, `front`, `portrait`, and of course `text` and `title`).
#### textbox.bg
> Textbox background element drawn from a specified sprite or animation.
> Drawn behind the textbox contents.
>> textbox.bg.offset = *offset_x, offset_y* (int, int) <br>
>> textbox.bg.anim = *anim_no* (int)<br>
>> textbox.bg.spr = *spr_group, spr_no* (int, int) <br>
>> textbox.bg.scale = *scale_x, scale_y* (int, int) <br>
>> textbox.bg.facing = *facing* (int) <br>
>> textbox.bg.displaytime = *time* (int)<br>
>
> Textbox background options support all of the usual background options - offset (from `textbox.pos`), animation, sprite, scaling, and displaytime.
#### textbox.front
> Textbox background element drawn from a specified sprite or animation.
> Drawn in front of `textbox.bg` and textbox contents.
>> textbox.front.offset = *offset_x, offset_y* (int, int) <br>
>> textbox.front.anim = *anim_no* (int)<br>
>> textbox.front.spr = *spr_group, spr_no* (int, int)  <br>
>> textbox.front.scale = *scale_x, scale_y* (int, int) <br>
>> textbox.front.facing = *facing* (int) <br>
>> textbox.front.displaytime = *time* (int)<br>
>
> Textbox `front` background options support all of the usual background options - offset (from `textbox.pos`), animation, sprite, scaling, and displaytime.
> The `front` element is displayed in front of the `bg` element.
#### textbox.portrait
> The `textbox.portrait` allows drawing a portrait to accompany the textbox contents.
>The portrait can either be sourced from the active character, or from the screenpack.
>> textbox.portrait.source = *source* (string) <br>
>> textbox.portrait.offset = *offset_x, offset_y* (int, int) <br>
>> textbox.portrait.spr = *spr_group, spr_no* (int, int)  <br>
>> textbox.portrait.window = *x1*, *y1*, *x2*,*y2* (int, int, int, int)<br>
>> textbox.portrait.scale = *scale_x, scale_y* (int, int) <br>
>> textbox.portrait.facing = *facing* (int)<br>
>
> The `textbox.portrait.source` option accepts two arguments: `char` or `system`.
> If `char` is used, the sprite will be pulled from the P1 character.
> If `system` is used, any sprite from the screenpack can be used as the portrait data.
> The portrait is drawn with an offset from the `textbox.pos`, but note that the window is also drawn from that same offset - in other words, you can use the window to clip the portrait if desired.

Example: 

```ini
; TRIALS TEXT BOX ----------------------------------------------------------
textbox.visible = true
textbox.pos = 740,120
textbox.text.window = 50,0, 300,50
textbox.text.offset = 10,10
textbox.text.font = 1,0,1
textbox.text.drawspeed = 2
; textbox.text.font.height = -1
textbox.text.scale = 2,2
textbox.title.offset = 0,0
textbox.title.font = 2,0,1
textbox.title.text = ;%s is  trial number, %n is trial name
; textbox.title.font.height = -1
textbox.title.scale = 1,1
textbox.overlay.visible = true
textbox.overlay.window = 0,0, 350,50
textbox.overlay.col = 0, 0, 0
textbox.overlay.alpha = 0, 128
; textbox.bg.anim = -1
; textbox.bg.spr = 
; textbox.bg.offset = 0, 0
; textbox.bg.facing = 1
; textbox.bg.scale = 1.0, 1.0
; textbox.bg.displaytime = -1
; textbox.front.anim = -1
; textbox.front.spr = 
; textbox.front.offset = 0, 0
; textbox.front.facing = 1
; textbox.front.scale = 1.0, 1.0
; textbox.front.displaytime = -1
textbox.portrait.source = 'char' ; valid options are "system" or "char"
textbox.portrait.spr = 9000, 0
textbox.portrait.offset = 5,5
textbox.portrait.window = 5,5, 40, 40
textbox.portrait.facing = 1
textbox.portrait.scale = 0.5, 0.5
```

### trialtitle Options
The `trialtitle` option allows a title for the currently active title to be displayed.

> [!IMPORTANT]
> In all following trialtitle options, *layout* is either *vertical* or *horizontal*.
> Trial title options can be separately specified for vertical and horizontal layouts. 
> Options between vertical and horizontal layouts are identical.
> Consult the examples section if you find this nomenclature confusing.

> [!TIP]
> All `trialtitle` options are optional - if left unspecified, the trial title will not be displayed.

> [!TIP]
> `trialtitle.`*layout* accepts an [`anchor`](#element-anchors), and every `bg` / `front` element on this page accepts a [`layerno`](#background-element-layers). Both are shown in the examples throughout.

#### trialtitle.*layout*.anchor
> Which screen edge the trial title keeps its distance from at non-canvas aspects.
>> trialtitle.*layout*.anchor = *anchor* (string) <br>
>
> `left`, `center` or `right`. See [Element Anchors](#element-anchors). Inferred from `pos` when omitted.
#### trialtitle.*layout*.pos
> Places origin for trial title elements.
>> trialtitle.*layout*.pos = *pos_x, pos_y* (int, int) <br>
>
> *pos_x* and *pos_y* are referenced from the top left corner of the window.
> Defaults to `0,0` when unspecified.
#### trialtitle.*layout*.text
> Specifies characteristics of the text being drawn to spell out the trial's title.
>> trialtitle.*layout*.text.offset = *offset_x, offset_y* (int, int) <br>
>> trialtitle.*layout*.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> trialtitle.*layout*.text.text = *string* (string)<br>
>> trialtitle.*layout*.text.scale = *scale_x, scale_y* (int, int) <br>
>> trialtitle.*layout*.text.font.height = *font_height* (int)<br>
>
> Trial title text options support specifying an offset from `trialtitle.layout.pos`, a font, a text string to replace the trial name (should it not be provided in the trials definition file), a scale for the font, and a font height. 
> Notably, the `*.text.text` option allows the user to specify a default trial title string in case the trials definition file does not include a trial name where `%s` returns the trial number.
#### trialtitle.*layout*.bg
> Optional trial title background element drawn from a specified sprite or animation.
> Drawn behind the trial title contents.
>> trialtitle.*layout*.bg.offset = *offset_x, offset_y* (int, int) <br>
>> trialtitle.*layout*.bg.anim = *anim_no* (int)<br>
>> trialtitle.*layout*.bg.spr = *spr_group, spr_no* (int, int)  <br>
>> trialtitle.*layout*.bg.scale = *scale_x, scale_y* (int, int) <br>
>> trialtitle.*layout*.bg.facing = *facing* (int) <br>
>> trialtitle.*layout*.bg.displaytime = *time* (int)<br>
>
> Trial title background options support all of the usual background options - offset (from `trialtitle.layout.pos`), animation or sprite, scaling, facing, and displaytime.
> The trial title background element is displayed behind the text.
#### trialtitle.*layout*.front
> Optional trial title background element drawn from a specified sprite or animation.
> Drawn in front of `trialtitle.*layout*.bg` and trial title contents.
>> trialtitle.*layout*.front.offset = *offset_x, offset_y* (int, int) <br>
>> trialtitle.*layout*.front.anim = *anim_no* (int)<br>
>> trialtitle.*layout*.front.spr = *spr_group, spr_no* (int, int)  <br>
>> trialtitle.*layout*.front.scale = *scale_x, scale_y* (int, int) <br>
>> trialtitle.*layout*.front.facing = *facing* (int) <br>
>> trialtitle.*layout*.front.displaytime = *time* (int)<br>
>
> Trial title front background options support all of the usual background options - offset (from `trialtitle.layout.pos`), animation, sprite, scaling, and displaytime.
> The `front` element is displayed in front of the `bg` element.

Example:
```ini
; TRIALTITLE VERTICAL
trialtitle.vertical.anchor = left
trialtitle.vertical.pos = 140,140
trialtitle.vertical.text.offset = 0,-17
trialtitle.vertical.text.font = 2,0,1, 255, 200, 100
; trialtitle.vertical.text.text = "Trial: %s"
; trialtitle.vertical.bg.layerno = 0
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
trialtitle.horizontal.anchor = left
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

### trialsteps Options
These options are set universally for all trialsteps.
Think of it as a single place where positioning will be referenced to for trial steps being drawn on-screen.
They are set for both vertical and horizontal layouts, and affect placement, spacing, and scrolling of all trial steps as described in the next section.

> [!IMPORTANT]
> In all following trialsteps options, *layout* is either *vertical* or *horizontal*
> Consult the examples section if you find this nomenclature confusing.

> [!TIP]
> The use of `trialsteps.layout.bg` is optional.

#### trialsteps.*layout*.pos
> Specifies the origin from which all trial steps are drawn. 
>> trialsteps.*layout*.pos = *pos_x, pos_y* (int, int) <br>
>
> *pos_x* and *pos_y* are referenced from the top left corner of the window. 
> Defaults to `0,0` when unspecified.
#### trialsteps.*layout*.spacing
> Specifies the spacing between trial steps. 
>> trialsteps.*layout*.spacing = *space_x, space_y* (int, int) <br>
>
> For `vertical` layouts, *space_y* is the vertical spacing between trial steps (setting a non-zero *space_x* will result in a staircase, not recommended). 
> For `horizontal` layouts, *space_x* is the spacing between the steps horizontally, while *space_y* is the spacing between rows of steps.
> The spacing dictates the absolute position of that trial step's displayed information (name, background elements, glyphs, etc.). 
> Keep this in mind if you are troubleshooting display errors.
> Defaults to `0,0` when unspecified.
#### trialsteps.*layout*.window
> This display window will be used to create automated scrolling or line returns, depending on the trial layout of choice.
> Two windows can be specified - one used when no `textbox` is displayed, and one used with `textbox` displayed. 
>> trialsteps.*layout*.window.withouttextbox = *x1, y1, x2, y2* (int, int, int, int) <br>
>> trialsteps.*layout*.window.withtextbox = *x1, y1, x2, y2* (int, int, int, int) <br>
>
> Specifies a window in which trial steps can be drawn, referenced from top left corner of the window.
> These windows are authored in canvas space and are **not** anchored - each edge follows its own side of the screen (see [Element Anchors](#element-anchors)).
> For vertical layouts, the size of each trial step is based on *pos_y*. 
> If the number of steps times *pos_y* exceeds the extent of the window, the scrolling logic will be enabled. 
> For horizontal layouts, the width of each step (tail and head elements, glyphs width, padding, etc.) is accumulated until the value would exceed the extent of the window, at which point a new row is created.
> Defaults to `0,0,0,0` when unspecified.
#### trialsteps.horizontal.padding
> This value is used in horizontal layouts to create padding between the glyphs for the trial step and the edges of the background elements.
> Used in `horizontal` layouts only.
>> trialsteps.horizontal.padding = *pad* (int) <br>
>
> Can be set to a negative value without resulting in glitches depending on the type of tail and head background element used.
> Defaults to `0` when unspecified.
#### trialsteps.*layout*.bg
> Optional background element drawn from a specified sprite or animation behind all trial steps.
> Useful if you want to make it appear as through the trial steps are being drawn in a box, for instance.
>> trialsteps.*layout*.bg.offset = *offset_x, offset_y* (int, int) <br>
>> trialsteps.*layout*.bg.spr = *spr_group, spr_no* (int, int) <br>
>> trialsteps.*layout*.bg.anim = *anim_no* (int)<br>
>> trialsteps.*layout*.bg.scale = *scale_x, scale_y* (int, int) <br>
>> trialsteps.*layout*.bg.facing = *facing* (int) <br>
>> trialsteps.*layout*.bg.displaytime = *time* (int)<br>
>
> `trialsteps` background options support all of the usual background options - offsets from `trialstep.layout.pos`, animation, sprite, scaling, facing, and displaytime. 
> This optional background element is displayed behind all other elements - `trialtitle` elements and all other trial steps elements (text and background).

Example:
```ini
; TRIALSTEPS VERTICAL 
trialsteps.vertical.anchor = left
trialsteps.vertical.pos = 140,150
trialsteps.vertical.spacing = 0,25
trialsteps.vertical.window.withouttextbox = 100,175, 1180,550
trialsteps.vertical.window.withtextbox = 100,175, 1180,550
; trialsteps.vertical.bg.offset = 
; trialsteps.vertical.bg.layerno = 0
; trialsteps.vertical.bg.spr = 
; trialsteps.vertical.bg.anim = 
; trialsteps.vertical.bg.scale = 
; trialsteps.vertical.bg.facing = 
; trialsteps.vertical.bg.displaytime =   

; TRIALSTEPS HORIZONTAL 
trialsteps.horizontal.anchor = left
trialsteps.horizontal.pos = 140,175
trialsteps.horizontal.spacing = 10,10
trialsteps.horizontal.window.withouttextbox = 100,175, 1180,550
trialsteps.horizontal.window.withtextbox = 100,175, 780,550
trialsteps.horizontal.padding = 10
; trialsteps.horizontal.bg.offset = 
; trialsteps.horizontal.bg.spr = 
; trialsteps.horizontal.bg.anim = 
; trialsteps.horizontal.bg.scale = 
; trialsteps.horizontal.bg.facing = 
; trialsteps.horizontal.bg.displaytime =  
```

### upcomingstep, currentstep, and completedstep Options
Text elements, various background elements, and palfx modifications for those background elements can be specified on a per-step type basis (whether the step is an upcoming step, a current step, or a completed step), and all of those can be defined individually for both vertical and horizontal trial layouts.
Note that all offsets are computed from `trialsteps.*layout*.pos` and associated spacing + padding based on which trial step is being drawn.
This section gives you full configurability of how trials data is presented to the player.

> [!IMPORTANT]
> In all following trialsteps options, *steptype* is either *upcomingstep*, *currentstep*, or *completedstep*.
> Consult the examples section if you find this nomenclature confusing.

> [!IMPORTANT]
> In all following trialsteps options, *layout* is either *vertical* or *horizontal*.
> Consult the examples section if you find this nomenclature confusing.

#### *steptype*.vertical.text
> Responsible for drawing the per-step trial text specified in a trials definition file (`trialstep.X.text`). 
> Note that text is only drawn for vertical layouts.
>> *steptype*.vertical.text.offset = *pos_x*, *pos_y* (int, int) <br>
>> *steptype*.vertical.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> *steptype*.vertical.text.font.height = *font_height* (int)<br>
>> *steptype*.vertical.text.scale = *scale_x, scale_y* (int, int)
>
> `upcomingstep`, `currentstep` and `completedstep` text options support specifying an offset, a font, a text string to replace the trial name (should it not be provided in the trials definition file), a scale for the font, and a font height. 
#### *steptype*.*layout*.bg
> In `vertical` trial layouts, text and glyphs are displayed on top of this background element. 
> For `horizontal` trial layouts, the `bg` element is scaled to match the width of the glyphs for that step, plus the padding specified on either side of the glyphs per `trialsteps.horizontal.padding` - therefore, you should select a background element that looks good when stretched. 
> Additionally, for `horizontal` trial layouts, the `bg` element can be bookended by `bg.tail` and `bg.head` elements, as described in the next section.
> Finally, the `palfx` family of parameters can be specified for any `*steptype*.*layout*.bg`, allowing users to easily create highlights/lowlights using a single sprite or anim set.
>> *steptype*.*layout*.bg.offset = *offset_x, offset_y* (int, int) <br>
>> *steptype*.*layout*.bg.spr = *spr_group, spr_no* (int, int) <br>
>> *steptype*.*layout*.bg.anim = *anim_no* (int)<br>
>> *steptype*.*layout*.bg.scale = *scale_x, scale_y* (int, int) <br>
>> *steptype*.*layout*.bg.facing = *facing* (int) <br>
>> *steptype*.*layout*.bg.displaytime = *time* (int)<br>
>> *steptype*.*layout*.bg.palfx.color = *color* (int) <br>
>> *steptype*.*layout*.bg.palfx.invertall = *inv* (int)<br>
>> *steptype*.*layout*.bg.palfx.sinadd = *ampl_r, ampl_g, ampl_b, period* (int, int, int, int)<br>
>> *steptype*.*layout*.bg.palfx.mul = *add_r, add_g, add_b* (int, int, int)<br>
>> *steptype*.*layout*.bg.palfx.add = *mul_r, mul_g, mul_b* (int, int, int)<br>
>
> `upcomingstep`, `currentstep` and `completedstep` background options support all of the usual background options - offsets from `trialstep.layout.pos`, animation, sprite, scaling, facing, and displaytime. 
#### *steptype*.horizontal.bg.tail / > *steptype*.horizontal.bg.head
> These background elements are drawn left (tail) and right (head) of the `bg` element specified in the section above.
> These elements are optional but can be used to draw arrows, for instance, while allowing the main `bg` element to be specified in a way that it is easily stretchable.
>> *steptype*.horizontal.bg.tail.offset = *offset_x, offset_y* (int, int) <br>
>> *steptype*.horizontal.bg.tail.spr = *spr_group, spr_no* (int, int) <br>
>> *steptype*.horizontal.bg.tail.anim = *anim_no* (int)<br>
>> *steptype*.horizontal.bg.tail.scale = *scale_x, scale_y* (int, int) <br>
>> *steptype*.horizontal.bg.tail.facing = *facing* (int) <br>
>> *steptype*.horizontal.bg.tail.displaytime = *time* (int)<br>
>> *steptype*.horizontal.bg.head.offset = *offset_x, offset_y* (int, int) <br>
>> *steptype*.horizontal.bg.head.spr = *spr_group, spr_no* (int, int) <br>
>> *steptype*.horizontal.bg.head.anim = *anim_no* (int)<br>
>> *steptype*.horizontal.bg.head.scale = *scale_x, scale_y* (int, int) <br>
>> *steptype*.horizontal.bg.head.facing = *facing* (int) <br>
>> *steptype*.horizontal.bg.head.displaytime = *time* (int)<br>
>
> `upcomingstep`, `currentstep` and `completedstep` horizontal trial layouts support `tail` and `head` background elements to augment the `bg` elements displayed under the glyphs. 
> The `tail` and `head` background elements do not need to be the same size, nor do they need to be be present for `horizontal` trial layouts to display properly, but they enable shapes like arrows that maintain the desired shape.
#### *steptype*.*layout*.glyphs.palfx
> Allows the user to leverage the `palfx` family of parameters to highlight or lowlight the glyphs.
> Specifying glyphs will be addressed in the next section, but these options are introduced in this section since shading of the glyphs is likely completely correlated to the *steptype*.
>> *steptype*.*layout*.glyphs.palfx.color = *color* (int) <br>
>> *steptype*.*layout*.glyphs.palfx.invertall = *inv* (int)<br>
>> *steptype*.*layout*.glyphs.palfx.sinadd = *ampl_r, ampl_g, ampl_b, period* (int, int, int, int)<br>
>> *steptype*.*layout*.glyphs.palfx.mul = *add_r, add_g, add_b* (int, int, int)<br>
>> *steptype*.*layout*.glyphs.palfx.add = *mul_r, mul_g, mul_b* (int, int, int)<br>
>
> Both `bg` and `glyphs` for each respective *steptype* (`upcomingstep`, `currentstep` and `completedstep`) can receive `palfx` modifications, allowing for using the same sprites or anims for each *steptype* and simply changing the palette effect. 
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

### Glyphs
The glyphs displayed in Trials Mode are in accordance to the glyphs specified in the screenpack.
Each trial step has a glyph line associated with it, and these parameters dictate how the glyphs are displayed on a per-step basis.

> [!IMPORTANT]
> In all following glyphs options, *layout* is either *vertical* or *horizontal*.
> Consult the examples section if you find this nomenclature confusing.

> [!CAUTION]
> Usage of glyphs in `horizontal` layouts is currently mandatory. 
> Using trials definition files that do not have glyphs specified for each trial step will crash Ikemen if trials mode is initialized in `horizontal` mode.

#### glyphs.*layout*.offset
> The offset for the glyphs is in reference to the absolute position of the trial step, which is computed by adding the values of `trialsteps.layout.pos` and the step number times the appropriate `trialsteps.layout.spacing` value.
>> glyphs.*layout*.offset = *offset_x, offset_y* (int, int) <br>
>
> Defaults to `0,0` if left unspecified.
#### glyphs.*layout*.scale
> Specifies scaling for the glyphs.
>> glyphs.*layout*.scale = *scale_x, scale_y* (int, int) <br>
>
> Will be overridden for `vertical` layouts if `scalewithtext` is set to `true` (see below).
> Defaults to `1,1` if left unspecified.
#### glyphs.*layout*.spacing
> Specifies the spacing between the glyphs themselves.
>> glyphs.*layout*.spacing = *space_x, space_y* (int, int) <br>
>
> The *space_x* and *space_y* values indicate the spacing between each glyph on a single trial step.
> Defaults to `0,0` if left unspecified.
#### glyphs.*layout*.layerno
> Which trials layer the glyphs sit on.
>> glyphs.*layout*.layerno = *layer* (int) <br>
>
> Glyphs are the engine's own motif glyph anims, shared with the movelist, so the layer is set explicitly every frame rather than inherited from whatever last used them.
> Keep it **below** `trialsmenu.layerno`, or glyphs will draw over the Trial Select menu.
> See [Background Element Layers](#background-element-layers). Defaults to `0`.
#### glyphs.vertical.align / glyphs.horizontal.align
> Specifies alignment of the glyphs with respect to the offset position.
>> glyphs.*layout*.align = *align_val* (int) <br>
>
> Valid *align_val* values are `-1`, `0` and `1` for right, center, and left alignment, respectively.
> For `vertical` layouts, defaults to `1` (left) if left unspecified.
> For `horizontal` layouts, glyphs are laid against the background element; `0` (center) is the usual choice.
#### glyphs.vertical.scalewithtext
> When enabled, Trials Mode with automatically scale the glyphs according to the selected font height. 
> The `scalewithtext` option is only available for vertical layouts.
>> glyphs.vertical.scalewithtext = *bool* (bool) <br>
>
> Valid values are `true` or `false` - defaults to `false` when unspecified.
> Defaults to `false` if left unspecified.

Example:
```ini
; GLYPHS VERTICAL
glyphs.vertical.offset = 244,3
glyphs.vertical.scale = 0.3125,0.3125
glyphs.vertical.spacing = 0,0
glyphs.vertical.layerno = 1
glyphs.vertical.align = -1
glyphs.vertical.scalewithtext = false

; GLYPHS HORIZONTAL
glyphs.horizontal.offset = 0,25
glyphs.horizontal.scale = 0.3,0.3
glyphs.horizontal.spacing = 0,0
glyphs.horizontal.layerno = 1
glyphs.horizontal.align = 0
```

### Trial Counter and Trial Timers
Trial mode provides a variety of counters and timers that can be displayed to augment the player's experience. 
The `trialcounter` can be used to display which trial the player is on, and two timers are made available: `currenttrialtimer` and `totaltrialtimer`. 
The purpose of `currenttrialtimer` is to track the time spent on a single trial and it therefore resets every time a new trial is attempted.
The purpose of `totaltrialtimer` is to track the time elapsed in the trial mode so far. 
Therefore, it is blanked for the remainder of the trial mode session if the currently attempted trial is changed by the player.

> [!TIP]
> The use of `trialcounter`, `currenttrialtimer` and `totaltrialtimer` is optional.

> [!NOTE]
> Whether the two timers are drawn at all is also a player preference. `Trials.TotalTimer` and `Trials.TrialTimer` in `external/mods/trials/config.ini` (`true` / `false`) gate `totaltrialtimer` and `currenttrialtimer` respectively, and win over whatever is authored here. See [Pause Menu Options](Pause-Menu-Options.md#player-preferences-and-configini).

> [!TIP]
> `trialcounter`, `totaltrialtimer`, `currenttrialtimer` and `trialreset.text` each accept an [`anchor`](#element-anchors).

#### trialcounter.pos
> Specifies the origin coordinates for `trialcounter`.
>> trialcounter.pos = *pos_x, pos_y* (int, int) <br>
>
> *pos_x* and *pos_y* are referenced from the top left corner of the window. 
> Defaults to `0,0` when unspecified. 
#### trialcounter.font
> Sets the font used for `trialcounter`.
>> trialcounter.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> trialcounter.scale = *scale_x, scale_y* (int, int) <br>
>> trialcounter.font.height = *font_height* (int)<br>
>
> Set font selection and scale.
#### trialcounter.text
> Sets the string to be displayed by the trial counter.
>> trialcounter.text = *tc_string* (string)<br>
>
> Accepts two modifiers, `%s` (displays current trial number) and `%t` (displays total number of trials).
#### trialcounter.allclear.text
> Sets the string to be displayed by the trial counter when all trials have been cleared.
>> trialcounter.allclear.text = *tc_ac_string* (string)<br>
#### trialcounter.notrialsdata.text
> Sets the string to be displayed by the trial counter when no trials data has been found.
>> trialcounter.notrialsdata.text = *tc_nt_string* (string)<br>
> 
> Only displayed when a character without a valid trials definition file has been loaded into trials mode.
#### totaltrialtimer
> Sets the string to be displayed by the total trial timer.
>> totaltrialtimer.pos = *pos_x, pos_y* (int, int) <br>
>> totaltrialtimer.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> totaltrialtimer.scale = *scale_x, scale_y* (int, int) <br>
>> totaltrialtimer.font.height = *font_height* (int)<br>
>> totaltrialtimer.text = *ttt_string* (string)<br>
>
> `totaltrialtimer.text` accepts one modifier, `%s`, which displays the total trial time.
#### currenttrialtimer
> Sets the string to be displayed by the current trial timer.
>> currenttrialtimer.pos = *pos_x, pos_y* (int, int) <br>
>> currenttrialtimer.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> currenttrialtimer.scale = *scale_x, scale_y* (int, int) <br>
>> currenttrialtimer.font.height = *font_height* (int)<br>
>> currenttrialtimer.text = *ttt_string* (string)<br>
>
> `currenttrialtimer.text` accepts one modifier, `%s`, which displays the current trial time.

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
currenttrialtimer.anchor = right
currenttrialtimer.pos = 1270,710
currenttrialtimer.font = 1,0,-1
currenttrialtimer.scale = 2,2
; currenttrialtimer.font.height	=
currenttrialtimer.text = "Current Trial: %s"
```

### Trial Reset Enable and Trial Reset Reminder
Trials Mode allows the user to reset the position of the player and dummy at will with a configurable key combination, as long as this feature is enabled.
Additionally, trials definition files can specify player and/or dummy position, and resetting the trial position will place the player and dummy with respect to the trial's specification, if provided in the trials definition file.

> [!TIP]
> The player can reset the position of the player and the dummy with the reset key combination (`d + w` by default)!
> Additionally, if the trials definition file specifies positions for the player and/or dummy, the reset combination will move the player and dummy to the desired position as a way of easily resetting the trial.

#### trialreset.enabled
> Sets whether the user can reset the trial position.
>> trialreset.enabled = *reset_bool* (bool) <br>
>
> *reset_bool* is either `true` or `false`.
> Defaults to `true` when unspecified.
#### trialreset.buttonpress
> Sets the key combination that resets the trial position.
>> trialreset.buttonpress = *combo* (string) <br>
>
> Buttons are joined with `&` for a simultaneous press - e.g. `d&w`.
> Defaults to `d&w` when unspecified.
#### trialreset.text
> Sets the string to be displayed to remind the player they can reset trial position with the key input.
>> trialreset.text.anchor = *anchor* (string) <br>
>> trialreset.text.pos = *pos_x, pos_y* (int, int) <br>
>> trialreset.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> trialreset.text.scale = *scale_x, scale_y* (int, int) <br>
>> trialreset.text.font.height = *font_height* (int)<br>
>> trialreset.text.text = *trr_string* (string)<br>
>
> Only displayed when `trialreset.enabled` is set to `true`.
> Can be left unspecified if not needed.

Example:
```ini
trialreset.enabled = true
trialreset.buttonpress = d&w
trialreset.text.anchor = left
trialreset.text.pos = 10,710
trialreset.text.font = 1,0,1
trialreset.text.scale = 2,2
trialreset.text.font.height = -1
trialreset.text.text = "Hit d + w to reset position"
```

### Trial "Success" and "All Clear" Banner
Trials Mode allows the specification of animations and/or text when a trial is completed, and when all trials are cleared. 
The Success and All Clear banners are used for vertical and horizontal layouts.

#### success.pos / allclear.pos
> Sets the origin for all `success` and `allclear` elements.
>> success.pos = *pos_x, pos_y* (int, int) <br>
>> allclear.pos = *pos_x, pos_y* (int, int) <br>
>
> *pos_x* and *pos_y* are referenced from the top left corner of the window. 
> Defaults to `0,0` when unspecified. 
#### success.snd / allclear.snd
> Sets sound to be played when success or allclear is invoked.
>> success.snd = *snd_group, snd_no* (int, int)<br>
>> allclear.snd = *snd_group, snd_no* (int, int)  <br>
#### success.text / allclear.text
> Specify text element to be displayed when success or allclear is invoked. 
>> success.text.text = *string* (string) <br>
>> success.text.offset = *offset_x, offset_y* (int, int) <br>
>> success.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> success.text.displaytime = *disp_len* (int) <br>
>> success.text.scale = *scale_x, scale_y* (int, int) <br>
>> allclear.text.text = *string* (string) <br>
>> allclear.text.offset = *offset_x, offset_y* (int, int) <br>
>> allclear.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> allclear.text.displaytime = *disp_len* (int) <br>
>> allclear.text.scale = *scale_x, scale_y* (int, int) <br>
>
> Note the `displaytime` field, which will determine how long the text should be displayed for, independent of the animation time (if specified).
#### success.bg / allclear.bg
> Success or allclear background element drawn from a specified sprite or animation.
> Drawn behind `success.bg / allclear.bg` and text contents.
>> success.bg.offset = *offset_x, offset_y* (int, int) <br>
>> success.bg.anim = *anim_no* (int)<br>
>> success.bg.spr = *spr_group, spr_no* (int, int) <br>
>> success.bg.scale = *scale_x, scale_y* (int, int) <br>
>> success.bg.facing = *facing* (int) <br>
>> success.bg.displaytime = *time* (int)<br>
>> allclear.bg.offset = *offset_x, offset_y* (int, int) <br>
>> allclear.bg.anim = *anim_no* (int)<br>
>> allclear.bg.spr = *spr_group, spr_no* (int, int) <br>
>> allclear.bg.scale = *scale_x, scale_y* (int, int) <br>
>> allclear.bg.facing = *facing* (int) <br>
>> allclear.bg.displaytime = *time* (int)<br>
>
> Success and allclear options support all of the usual background options - offset (from `success.pos` or `allclear.pos`, respectively), animation or sprite, scaling, facing, and displaytime.
> The background element is displayed behind the text.
#### success.front / allclear.front
> Success or allclear background element drawn from a specified sprite or animation.
> Drawn in front of `success.bg / allclear.bg` and text contents.
>> success.front.offset = *offset_x, offset_y* (int, int) <br>
>> success.front.anim = *anim_no* (int)<br>
>> success.front.spr = *spr_group, spr_no* (int, int) <br>
>> success.front.scale = *scale_x, scale_y* (int, int) <br>
>> success.front.facing = *facing* (int) <br>
>> success.front.displaytime = *time* (int)<br>
>> allclear.front.offset = *offset_x, offset_y* (int, int) <br>
>> allclear.front.anim = *anim_no* (int)<br>
>> allclear.front.spr = *spr_group, spr_no* (int, int) <br>
>> allclear.front.scale = *scale_x, scale_y* (int, int) <br>
>> allclear.front.facing = *facing* (int) <br>
>> allclear.front.displaytime = *time* (int)<br>
>
> Success and allclear options support all of the usual background options - offset (from `success.pos` or `allclear.pos`, respectively), animation, sprite, scaling, and displaytime.
> The `front` element is displayed in front of the `bg` element.

> [!TIP]
> `success` and `allclear` each accept an [`anchor`](#element-anchors) (`center` is usual for a mid-screen banner), and every `bg` / `front` element accepts a [`layerno`](#background-element-layers).
> `success.snd` and `allclear.snd` resolve from `trials.snd` when the module ships one, otherwise from the screenpack's `system.snd` (see [Overview](#where-sprites-and-sounds-come-from)).

Example:
```ini
; TRIAL SUCCESS BANNER 
success.anchor = center
success.pos	= 640,360
success.snd	= 600,0 
success.text.text = "SUCCESS"
success.text.offset = 0,0
success.text.font = 4,0,0, 255, 100, 100
success.text.displaytime = 70
success.text.scale = 3,3
; success.text.font.height =
; success.bg.offset = 
; success.bg.anim = 
; success.bg.scale = 
; success.bg.spr = 
; success.bg.displaytime = 
; success.front.offset = 
; success.front.anim = 
; success.front.scale = 
; success.front.spr = 
; success.front.displaytime	= 

; TRIALS ALL CLEAR BANNER
allclear.anchor = center
allclear.pos = 640,360
allclear.snd = 900,0
allclear.text.text = "ALL CLEAR"
allclear.text.offset = 0,0
allclear.text.font = 4,0,0, 255, 100, 100
allclear.text.displaytime	= 70
allclear.text.scale	= 3,3
; allclear.text.font.height	=
; allclear.bg.offset = 
; allclear.bg.anim = 
; allclear.bg.scale = 
; allclear.bg.spr = 
; allclear.bg.displaytime = 
; allclear.front.offset = 
; allclear.front.anim = 
; allclear.front.scale = 
; allclear.front.spr = 
; allclear.front.displaytime = 
```


### Element Anchors
Every element on this page is authored on the [`trialslocalcoord`](#trialslocalcoord) canvas, but the screen it lands on is whatever aspect the match is running at (with the aspect ratio option set to `stage`, every stage can bring its own). The module keeps the authored scale - text and sprites are the same size at every aspect - and moves each element to the edge it was authored against.

> [!IMPORTANT]
> The `anchor` key sets which edge an element keeps its distance from.

>> *element*.anchor = *anchor* (string)<br>
>
> Valid values are:
> - `left` - keeps its distance from the left edge (the default for anything authored on the left).
> - `center` - stays the same fraction across.
> - `right` - keeps its distance from the right edge.
>
> The elements that take `anchor` are `trialtitle.`*layout*, `trialsteps.`*layout*, `trialcounter`, `totaltrialtimer`, `currenttrialtimer`, `trialreset.text`, `textbox`, `success`, `allclear`, and `trialsmenu`.
> Leave it out and the module infers one from where the element sits on the canvas - correct for the usual corner-pinned HUD, but only a guess, so state it outright if the element matters.
>
> The two windows authored in canvas space - `trialsteps.`*layout*`.window.*` and `trialsmenu.overlay.window` - are **not** anchored: each edge follows its own side of the screen, so they keep their authored margins and stretch or narrow with the aspect.
>
> None of this does anything when the stage's aspect matches the canvas - every number is then used exactly as authored.

Example:
```ini
trialcounter.anchor = left
totaltrialtimer.anchor = right
success.anchor = center
```

### Background Element Layers
Every `bg` and `front` element on this page (including the horizontal layout's `bg.tail` and `bg.head`) accepts a `layerno` parameter, as does `glyphs.`*layout*`.layerno` and every element of the [Trial Select menu](#trial-select-menu-trialsmenu-options).

>> *element*.layerno = *layer* (int)<br>
>
> Valid values are `-1`, `0`, `1` and `2`; anything higher is clamped to `2`. Defaults to `0`, which is where every trials element used to be drawn.
> All of these layers are drawn **on top of** the stage and the characters - `layerno` only orders trials elements against each other.
> Elements sharing a layer keep their usual draw order (`trialsteps` bg, trial title, textbox, then the individual steps and their glyphs), so raising an element's `layerno` is how you pull it in front of something that would normally be drawn after it.

### Trial Select Menu (`trialsmenu` options)
The Trial Select menu is the character's list of trials, drawn by the module. It is shown when the match loads (per [`trialslistdisplay`](#trialslistdisplay)) and again whenever the player picks **Trials List** from the pause menu. Because the module draws it, everything about it is configured here rather than in the screenpack's `[Trials Pause Menu]` section.

Rows are laid out from `trialsmenu.pos`, `trialsmenu.spacing` apart, `trialsmenu.visibleitems` at a time. A row is one of three kinds, each with its own text and background:
- **header** - the difficulty filter, shown only when the character has more than one to cycle
- **item** - a trial. Uses `.active` when the cursor is on it, `.selected` for the trial in play
- the section's own tail items (**Back** among them) are drawn as plain items

Every `bg` / `front` / `cursor` / `status` element takes the usual `spr`, `anim`, `offset`, `scale`, `facing`, `displaytime` and `layerno` parameters. Leave `spr` empty and `anim` at `-1` to draw nothing.

> [!TIP]
> When no trial in the character's `trials.def` declares a [`trial.difficulty`](Creating-A-Trials-Definition-File.md#trialdifficulty), there is nothing to filter by - the header is hidden and the list is flat and in def order.

#### trialsmenu.layerno / trialsmenu.anchor
>> trialsmenu.layerno = *layer* (int)<br>
>> trialsmenu.anchor = *anchor* (string)<br>
>
> `trialsmenu.layerno` is the layer every element in this block sits on unless it names its own. The menu covers a live match, so it defaults to `2` rather than sharing layer `0` with the HUD.
> `trialsmenu.anchor` moves the whole menu as one unit (see [Element Anchors](#element-anchors)); `center` is usual for a centred block.
#### trialsmenu.pos / trialsmenu.spacing / trialsmenu.visibleitems / trialsmenu.window
>> trialsmenu.pos = *pos_x, pos_y* (int, int)<br>
>> trialsmenu.spacing = *space_x, space_y* (int, int)<br>
>> trialsmenu.visibleitems = *count* (int)<br>
>> trialsmenu.window = *x1, y1, x2, y2* (int, int, int, int)<br>
>
> `trialsmenu.window` clips every row's text to this rectangle. Leave it unset for no clipping.
#### trialsmenu.bg / trialsmenu.front / trialsmenu.overlay
>> trialsmenu.bg.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> trialsmenu.front.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> trialsmenu.overlay.visible = *bool* (bool)<br>
>> trialsmenu.overlay.window = *x1, y1, x2, y2* (int, int, int, int)<br>
>> trialsmenu.overlay.col = *r, g, b* (int, int, int)<br>
>> trialsmenu.overlay.alpha = *source_alpha, dest_alpha* (int, int)<br>
>> trialsmenu.overlay.layerno = *layer* (int)<br>
>
> `trialsmenu.overlay` dims whatever is behind the menu. Set `visible` to `false` to leave the match visible. `alpha` is source,destination, as with every other overlay in the engine: `0,128` halves what is behind it; raising the first number adds `col` to the picture rather than dimming it.
> The overlay `window` is authored in canvas space and is **not** anchored (see [Element Anchors](#element-anchors)).
#### trialsmenu.title
>> trialsmenu.title.offset = *offset_x, offset_y* (int, int)<br>
>> trialsmenu.title.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> trialsmenu.title.scale = *scale_x, scale_y* (int, int)<br>
>> trialsmenu.title.font.height = *font_height* (int)<br>
>> trialsmenu.title.text = *string* (string)<br>
#### trialsmenu.headerdisplay
> Picks the shape of the difficulty filter header.
>> trialsmenu.headerdisplay = *shape* (string)<br>
>
> - `default` - one banner, naming the filter on show. Arrows mark that there are others.
> - `sidebyside` - every filter laid out `trialsmenu.header.spacing` apart, the one on show wearing the `trialsmenu.header.active` elements.
>
> Defaults to `default`.
#### trialsmenu.header
> The difficulty filter the player cycles with left and right, and how many of it are cleared. It is pinned: `trialsmenu.header.offset` places it relative to `trialsmenu.pos` and it stays there while the rows scroll underneath.
>> trialsmenu.header.offset = *offset_x, offset_y* (int, int)<br>
>> trialsmenu.header.spacing = *space_x, space_y* (int, int)<br>
>> trialsmenu.header.text.offset / .font / .scale / .font.height<br>
>> trialsmenu.header.value.offset / .font / .scale / .font.height<br>
>> trialsmenu.header.value.text = *string* (string)<br>
>> trialsmenu.header.active.text.* / .value.*<br>
>> trialsmenu.header.bg.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>
> `trialsmenu.header.value.text` formats the cleared tally; `""` leaves it off (which `sidebyside` often wants once six filters are on one line).
> `trialsmenu.header.active.*` styles the filter on show; it inherits from the plain header elements, so declare only what should differ.
#### trialsmenu.item
>> trialsmenu.item.text.offset / .font / .scale / .font.height<br>
>> trialsmenu.item.bg.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> trialsmenu.item.active.text.* / .active.bg.*<br>
>> trialsmenu.item.selected.text.*<br>
>> trialsmenu.item.active.overlay.visible / .window / .col / .alpha / .layerno<br>
>
> `.active` is the row the cursor is on; `.selected` is the trial currently in play, whether or not the cursor is on it.
> `trialsmenu.item.active.overlay` is a rect drawn under the row the cursor is on - the highlight bar that follows it down the list. It works like `trialsmenu.overlay`, except its `window` is `x1,y1,x2,y2` taken from that row's origin rather than from the screen, so it travels with the cursor: `y1` is how far above the row's baseline the bar starts, `y2` how far below it ends. Give the window no area, or set `visible` to `false`, to highlight the row by text colour alone.
#### Per-category overrides
> Any of the row and banner elements above can be respecified for a single difficulty category by putting the category name straight after `item` or `header`:
>
>> trialsmenu.item.*category*.text.* - a trial of that difficulty, at rest<br>
>> trialsmenu.item.*category*.active.text.* - ...under the cursor<br>
>> trialsmenu.item.*category*.selected.text.* - ...when it is the trial in play<br>
>> trialsmenu.item.*category*.bg.* / .active.bg.* / .active.overlay.*<br>
>> trialsmenu.header.*category*.text.* / .value.* / .bg.*<br>
>
> Categories for a row are `beginner`, `intermediate`, `advanced`, `expert` and `other` (`other` being the trials whose def declares no `trial.difficulty`). The banner adds `all`, the unfiltered view.
> Declare only what differs: anything a category leaves out is inherited from the shared element it overrides. Offsets are relative to the row, so a category can sit somewhere else on the line.

Example:
```ini
; Make Expert trials red, shift them right, give the Expert banner its own sprite:
trialsmenu.item.expert.text.font = 1,0,1, 255, 90, 90
trialsmenu.item.expert.text.offset = 12,0
trialsmenu.item.expert.active.text.font = 1,0,1, 255, 160, 160
trialsmenu.header.expert.bg.spr = 6550,0
```
#### trialsmenu.cursor
> Drawn on the active row, under its text.
>> trialsmenu.cursor.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
#### trialsmenu.status (clear marker)
> Whether a trial has been cleared, shown at `trialsmenu.status.offset` from the row's origin.
>> trialsmenu.status.offset = *offset_x, offset_y* (int, int)<br>
>> trialsmenu.status.cleared.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> trialsmenu.status.cleared.text = *string* (string)<br>
>> trialsmenu.status.cleared.font / .font.height<br>
>> trialsmenu.status.uncleared.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> trialsmenu.status.uncleared.text = *string* (string)<br>
>> trialsmenu.status.uncleared.font / .font.height<br>
>
> Name a sprite or an anim and it is drawn there; leave both unset and the `.text` label is drawn instead. That is the swap: point `status.cleared.spr` at your own sprite and it replaces the `"CLEAR"` text. Set a state's `text` to `""` and leave its art unset to show nothing for that state. Only one of the two is ever drawn, so `.scale` applies to whichever it is.
#### trialsmenu.besttime
> The best clear time for a cleared trial.
>> trialsmenu.besttime.offset / .font / .scale / .font.height<br>
>> trialsmenu.besttime.text = *string* (string)<br>
>
> `%s` is the best clear time. Set `text` to `""` to leave times off the menu entirely.
#### trialsmenu.arrow.up / trialsmenu.arrow.down
> Shown when the list runs past `trialsmenu.visibleitems` in that direction. Offsets are relative to `trialsmenu.pos`.
>> trialsmenu.arrow.*dir*.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> trialsmenu.arrow.*dir*.text = *string* (string)<br>
>> trialsmenu.arrow.*dir*.font / .font.height<br>
>
> Like the clear marker, each arrow takes either art or a label: name a sprite or an anim and it is drawn, leave both unset and `.text` is drawn instead. Set `.text` to `""` with no art to hide an arrow.

Example:
```ini
; TRIAL SELECT MENU
trialsmenu.layerno = 2
trialsmenu.anchor = center
trialsmenu.pos = 320,240
trialsmenu.spacing = 0,26
trialsmenu.visibleitems = 9
trialsmenu.window = 
trialsmenu.overlay.visible = true
trialsmenu.overlay.window = 0,0,1280,720
trialsmenu.overlay.col = 0,0,0
trialsmenu.overlay.alpha = 0,64
trialsmenu.overlay.layerno = 0

trialsmenu.title.offset = 320,-52
trialsmenu.title.font = 1,0,0, 255, 255, 255
trialsmenu.title.scale = 2,2
trialsmenu.title.font.height = -1
trialsmenu.title.text = "Trial Selection"

trialsmenu.headerdisplay = default
trialsmenu.header.offset = 0, -26
trialsmenu.header.spacing = 150,0
trialsmenu.header.text.offset = 0,0
trialsmenu.header.text.font = 1,0,1, 255, 220, 120
trialsmenu.header.text.scale = 2,2
trialsmenu.header.value.offset = 640,0
trialsmenu.header.value.font = 1,0,-1, 255, 220, 120
trialsmenu.header.value.scale = 2,2
trialsmenu.header.value.text = "%s"
trialsmenu.header.active.text.font = 1,0,1, 255, 255, 255
trialsmenu.header.active.value.font = 1,0,-1, 255, 255, 255

trialsmenu.item.text.offset = 0,0
trialsmenu.item.text.font = 1,0,1, 190, 190, 190
trialsmenu.item.text.scale = 2,2
trialsmenu.item.active.overlay.visible = true
trialsmenu.item.active.overlay.window = -12,-15, 652,10
trialsmenu.item.active.overlay.col = 255,255,255
trialsmenu.item.active.overlay.alpha = 48,255
trialsmenu.item.active.overlay.layerno = 2
trialsmenu.item.selected.text.font = 1,0,1, 120, 255, 160
trialsmenu.item.active.text.font = 1,0,1, 255, 255, 255

trialsmenu.status.offset = 500,0
trialsmenu.status.cleared.text = "CLEAR"
trialsmenu.status.cleared.font = 1,0,1, 120, 255, 160
trialsmenu.status.cleared.scale = 2,2
trialsmenu.status.uncleared.text = "----"
trialsmenu.status.uncleared.font = 1,0,1, 130, 130, 130
trialsmenu.status.uncleared.scale = 2,2

trialsmenu.besttime.offset = 640,0
trialsmenu.besttime.font = 1,0,-1, 190, 190, 190
trialsmenu.besttime.scale = 2,2
trialsmenu.besttime.text = "%s"

trialsmenu.arrow.up.offset = 660, 0
trialsmenu.arrow.up.anim = 65510
trialsmenu.arrow.down.offset = 660,210
trialsmenu.arrow.down.anim = 65511
```