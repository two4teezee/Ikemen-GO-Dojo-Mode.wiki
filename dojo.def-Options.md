## Overview

The Dojo ships with its own UI definition file, `dojo.def`, located at `external/mods/dojo/dojo.def`.
It is loaded directly by `dojo.lua` - it is not part of the screenpack's `system.def`, and it is not the file that holds the pause menus (those live in the screenpack's `system.def`, merged from the module's `+system.def` - see [Pause Menu Options](Pause-Menu-Options.md)).

Everything under `dojo.def`'s `[Dojo]` section is what this page documents: the title, the steps and their glyphs, the counter and timers, the textbox, the instruction pages, hints, demo banners, repetition counter, the SUCCESS and ALL CLEAR banners, and the list menu.
One section styles **every** mode - Trials, the Game Tutorial, Character Guides and the Combined Tutorial - so you restyle everything once.

### Layouts

The Dojo supports **vertical** step readouts (step text plus input glyphs), and **horizontal** readouts as seen in KOF XIV, among other games.
The `dojo.def` shipped with the module is configured to support both layouts "out of the box" with the [`ikemen1` screenpack](https://github.com/ikemen-engine/Ikemen_GO-Elecbyte-Screenpack) at 1280x720.
Below you'll find a reference for each parameter; for a working starting point, consult the shipped `external/mods/dojo/dojo.def`, which documents each block in its comments.

### Per-Mode Keys

Append `.trials` or `.tutorial` to **any** key to give one [mode family](The-Dojo-Modes.md#mode-families) its own value.
Trials reads the `.trials` variant, the Game Tutorial, Character Guides and Combined Tutorial read the `.tutorial` variant, and a mode with no variant of a key uses the plain key.

```ini
counter.text = "%s of %t"                 ; used by any mode without its own variant
counter.text.trials = "Trial %s of %t"    ; Trials
counter.text.tutorial = "Lesson %s of %t" ; Game Tutorial, Character Guides, Combined Tutorial
counter.pos.tutorial = 10,650             ; works on any key, not just text
```

The shipped file uses this only for the labels - titles, the counter, the timers and the list title - so that Trials says "Trial" and the tutorials say "Lesson".

### Legacy Key Names

Key names are mode-neutral (`title`, `steps`, `counter`, `menu`, ...). The older spellings are still read, in any section, so a file or section copied from an earlier version works unchanged:

| Trials Mode 1.x key | Standalone Tutorial Mode key | Dojo key |
|---|---|---|
| `trialslocalcoord` | `tutoriallocalcoord` | `localcoord` |
| `trialslistdisplay` | `tutoriallistdisplay` | `listdisplay` |
| `trialtitle.*` | `lessontitle.*` | `title.*` |
| `trialsteps.*` | `lessonsteps.*` | `steps.*` |
| `trialcounter.*` | `lessoncounter.*` | `counter.*` |
| `trialcounter.notrialsdata.*` | `lessoncounter.notutorialdata.*` | `counter.nodata.*` |
| `totaltrialtimer.*` | `totallessontimer.*` | `totaltimer.*` |
| `currenttrialtimer.*` | `currentlessontimer.*` | `currenttimer.*` |
| `trialreset.*` | `lessonreset.*` | `reset.*` |
| `trialsmenu.*` | `tutorialmenu.*` | `menu.*` |

If both spellings of the same setting appear in one section, the new name wins.

- A def with no `[Dojo]` section, such as a Trials Mode 1.x `trialsmode.def` renamed `dojo.def`, uses its `[Trials Mode]` section as the shared look instead. `.trials` and `.tutorial` keys work there too.
- Separate `[Trials Mode]` and `[Tutorial Mode]` sections, from earlier Dojo builds, are still read and laid over `[Dojo]` for their family. New files should use per-mode keys instead.

See [Migrating From Trials Mode](Migrating-From-Trials-Mode.md#carry-over-a-customised-look) for moving an old file across.

### Conventions

A few conventions apply throughout this page:

- **Fonts** are `font = font_no, bank, align[, r, g, b]`, with align `1` left, `0` centre, `-1` right.
- **Art elements** (`bg`, `front`, `cursor`, markers, arrows) take `spr` or `anim`, `offset`, `scale`, `facing`, `displaytime` and [`layerno`](#background-element-layers). Leave `spr` empty and `anim` at `-1` to draw nothing.
- **Sprites** come from `dojo.sff` when it's present, and from the screenpack's `system.sff` otherwise. **Sounds** come from `dojo.snd` when present, and from `system.snd` otherwise. See [Where sprites and sounds come from](Installation.md#where-sprites-and-sounds-come-from).
- **Anchors**: most top-level elements accept an [`anchor`](#element-anchors).

## `[Dojo]` Options

### localcoord
> Sets the localcoord (authoring canvas) for every Dojo element.
>> localcoord = *width, height* (int, int)<br>
>
> Every position, offset and window in `dojo.def` is authored in this coordinate space.
> Defaults to `320,240` when unspecified.

Example:
```ini
localcoord = 1280,720
```

### listdisplay
> Decides when, if ever, the player is asked which trial or lesson to start from.
>> listdisplay = *mode* (string)<br>
>
> Valid values are `select`, `start`, and `off` (default: `start`).
> - `select` shows the [list menu](#list-menu-menu-options) between stage select and the fight loading. Pressing cancel on this pre-fight list goes back one step: to stage select, or to P2's character pick when the stage is fixed by [`TrialsStage`](Configuration.md#trialsstage) / [`TutorialStage`](Configuration.md#tutorialstage).
> - `start` shows it once the match is up, over the frozen pair.
> - `off` never asks and starts on the first entry.
>
> Use `listdisplay.trials` / `listdisplay.tutorial` to differ per family.
> The pause menu's **Trials List** / **Lesson List** works the same regardless of this setting.

> [!NOTE]
> `select` falls back to the `start` menu for any character whose entries use [`showforvarvalpairs`](Writing-Trials-And-Lessons.md#showforvarvalpairs). Those entries are chosen by the player's groove or mode, and the variables holding it do not exist until the match is up, so asking before the fight would list every groove's entries.

Example:
```ini
listdisplay = select
```

> [!NOTE]
> The `trialsresetonsuccess` key of Trials Mode 1.x's def is gone: Reset on Success is a player preference, with its default set in [`config.ini`](Configuration.md#options).

### selscreenpalfx
Affects portraits displayed on the select screen.
Specifying values here will apply the specified palFX characteristics to the portraits of characters with **nothing to play** in the selected mode - no `trials =` file in Trials, no lessons in Character Guides or the Combined Tutorial.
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
> See *mul* explanation above.

Example:
```ini
selscreenpalfx.color = 0
selscreenpalfx.invertall = ; 0
selscreenpalfx.sinadd = ; 0, 0, 0, 0
selscreenpalfx.mul = 100, 100, 100
selscreenpalfx.add = ; 0, 0, 0
```

### fadein / fadeout
The `fadein` and `fadeout` parameters set the fade when the characters are being repositioned after a clear; therefore, they are only used when the player's **Reset on Success** preference is on (`Trials.ResetOnSuccess` / `Tutorial.ResetOnSuccess` in [`config.ini`](Configuration.md#options)).
These parameters are consistent with all `fadein` and `fadeout` implementations.

#### fadein.time and fadeout.time

> [!CAUTION]
> `fadein.time` and `fadeout.time` must be equal to or greater than 2.

>> fadein.time = *duration* (int)<br>
>> fadeout.time = *duration* (int)<br>
>
> *duration* is the length of time (measured in ticks) of the fade.
> Defaults to `40` when unspecified.
#### fadein.col and fadeout.col
>> fadein.col = *r, g, b* (int, int, int)<br>
>> fadeout.col = *r, g, b* (int, int, int)<br>
>
> *r, g, b* represents the R, G and B values of the fade color.
> Valid values for the *r, g, b* triplet are 0,0,0 (fade from black) and 255,255,255 (fade from white) only.
> Other fade colors are currently not supported.
> Defaults to `0,0,0` (fade from black) when unspecified.
#### fadein.anim and fadeout.anim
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
Definition files can specify [textbox](Writing-Trials-And-Lessons.md#textbox) content on a per-trial or per-lesson basis.
This feature can be used to share notes about the entry, or include commentary on it.
These options set the characteristics of the textbox.
Note that the textbox characteristics are the same whether the layout is `vertical` or `horizontal`, unlike many of the other options we will review later.
The textbox is not the [instruction pages](#instructions), which have their own block.

> [!TIP]
> All `textbox` options are optional.

#### textbox.visible
> Specifies whether textboxes default to visible or not.
>> textbox.visible = *bool* (bool) <br>
>
> Valid arguments are `true` and `false`.

> [!NOTE]
> Whether textboxes are shown is also a player preference (`Trials.Textboxes` / `Tutorial.Textboxes` = `show` / `hide` in `config.ini`), toggled from the pause menu, and that preference wins over `textbox.visible`.

#### textbox.anchor
> Which screen edge the textbox keeps its distance from at non-canvas aspects.
>> textbox.anchor = *anchor* (string) <br>
>
> `left`, `center` or `right`. Pinning it to `right` is what keeps its authored relationship to the step window when the stage is not 16:9 - `steps.horizontal.window.withtextbox` stops against it on that side. See [Element Anchors](#element-anchors).
#### textbox.pos
> Places origin for textbox elements.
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
> The `textbox.text.drawspeed` option allows for the text to be drawn one character at a time, *speed* frames between characters.
#### textbox.title
> Optional title for the textbox that is drawn independent of the textbox contents as specified through `textbox.text`.
>> textbox.title.offset = *offset_x, offset_y* (int, int) <br>
>> textbox.title.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> textbox.title.text = *string* (string)<br>
>> textbox.title.scale = *scale_x, scale_y* (int, int) <br>
>> textbox.title.font.height = *font_height* (int)<br>
>
> Textbox title options support specifying an offset from `textbox.pos`, a font, a text string for the textbox title, a scale for the font, and a font height.
> The `textbox.title.text` option supports `%s` and `%n` arguments to display the entry's number and name, respectively.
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
>> textbox.bg.layerno = *layer* (int)<br>
>
> Textbox background options support all of the usual background options - offset (from `textbox.pos`), animation, sprite, scaling, displaytime and layer.
#### textbox.front
> Textbox foreground element drawn from a specified sprite or animation.
> Drawn in front of `textbox.bg` and textbox contents.
>> textbox.front.offset = *offset_x, offset_y* (int, int) <br>
>> textbox.front.anim = *anim_no* (int)<br>
>> textbox.front.spr = *spr_group, spr_no* (int, int)  <br>
>> textbox.front.scale = *scale_x, scale_y* (int, int) <br>
>> textbox.front.facing = *facing* (int) <br>
>> textbox.front.displaytime = *time* (int)<br>
>> textbox.front.layerno = *layer* (int)<br>
>
> Textbox `front` options support all of the usual background options.
> The `front` element is displayed in front of the `bg` element.
#### textbox.portrait
> The `textbox.portrait` allows drawing a portrait to accompany the textbox contents.
> The portrait can either be sourced from the active character, or from the module's or screenpack's sprites.
>> textbox.portrait.source = *source* (string) <br>
>> textbox.portrait.offset = *offset_x, offset_y* (int, int) <br>
>> textbox.portrait.spr = *spr_group, spr_no* (int, int)  <br>
>> textbox.portrait.window = *x1*, *y1*, *x2*,*y2* (int, int, int, int)<br>
>> textbox.portrait.scale = *scale_x, scale_y* (int, int) <br>
>> textbox.portrait.facing = *facing* (int)<br>
>
> The `textbox.portrait.source` option accepts two arguments: `char` or `system` (default: `char`).
> If `char` is used, the sprite will be pulled from the P1 character.
> If `system` is used, the sprite comes from `dojo.sff` or the screenpack's `system.sff`.
> The portrait is drawn with an offset from the `textbox.pos`, but note that the window is also drawn from that same offset - in other words, you can use the window to clip the portrait if desired.

Example:

```ini
; TEXT BOX ----------------------------------------------------------
textbox.visible = true
textbox.anchor = right
textbox.pos = 740,120

textbox.text.window = 50,0, 300,50
textbox.text.offset = 10,10
textbox.text.font = 1,0,1
textbox.text.drawspeed = 2
textbox.text.font.height = -1
textbox.text.scale = 2,2

textbox.title.offset = 0,0
textbox.title.font = 6,0,1
textbox.title.text = ;%s is trial number, %n is trial name
textbox.title.font.height = -1
textbox.title.scale = 1,1

textbox.overlay.visible = true
textbox.overlay.window = 0,0, 350,50
textbox.overlay.col = 0, 0, 0
textbox.overlay.alpha = 0, 128

textbox.portrait.source = "char"
textbox.portrait.spr = 9000, 0
textbox.portrait.offset = 5,5
textbox.portrait.window = 0,0, 40, 40
textbox.portrait.facing = 1
textbox.portrait.scale = 1.5, 1.5
```

### title Options
The `title` option allows the name of the current trial or lesson to be displayed.

> [!IMPORTANT]
> In all following title options, *layout* is either *vertical* or *horizontal*.
> Title options can be separately specified for vertical and horizontal layouts.
> Options between vertical and horizontal layouts are identical.
> Consult the examples section if you find this nomenclature confusing.

> [!TIP]
> All `title` options are optional - if left unspecified, the title will not be displayed.

> [!TIP]
> `title.`*layout* accepts an [`anchor`](#element-anchors), and every `bg` / `front` element on this page accepts a [`layerno`](#background-element-layers). Both are shown in the examples throughout.

#### title.*layout*.anchor
> Which screen edge the title keeps its distance from at non-canvas aspects.
>> title.*layout*.anchor = *anchor* (string) <br>
>
> `left`, `center` or `right`. See [Element Anchors](#element-anchors). Inferred from `pos` when omitted.
#### title.*layout*.pos
> Places origin for title elements.
>> title.*layout*.pos = *pos_x, pos_y* (int, int) <br>
>
> *pos_x* and *pos_y* are referenced from the top left corner of the window.
> Defaults to `0,0` when unspecified.
#### title.*layout*.text
> Specifies characteristics of the text being drawn to spell out the entry's title.
>> title.*layout*.text.offset = *offset_x, offset_y* (int, int) <br>
>> title.*layout*.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> title.*layout*.text.text = *string* (string)<br>
>> title.*layout*.text.scale = *scale_x, scale_y* (int, int) <br>
>> title.*layout*.text.font.height = *font_height* (int)<br>
>
> Title text options support specifying an offset from `title.layout.pos`, a font, a format string, a scale for the font, and a font height.
> In `*.text.text`, `%s` is replaced by the entry's name. The shipped file uses [per-mode keys](#per-mode-keys) here: `"Trial: %s"` for Trials, `"Lesson: %s"` for the tutorials.
#### title.*layout*.bg
> Optional title background element drawn from a specified sprite or animation.
> Drawn behind the title contents.
>> title.*layout*.bg.offset = *offset_x, offset_y* (int, int) <br>
>> title.*layout*.bg.anim = *anim_no* (int)<br>
>> title.*layout*.bg.spr = *spr_group, spr_no* (int, int)  <br>
>> title.*layout*.bg.scale = *scale_x, scale_y* (int, int) <br>
>> title.*layout*.bg.facing = *facing* (int) <br>
>> title.*layout*.bg.displaytime = *time* (int)<br>
>> title.*layout*.bg.layerno = *layer* (int)<br>
>
> Title background options support all of the usual background options - offset (from `title.layout.pos`), animation or sprite, scaling, facing, displaytime and layer.
#### title.*layout*.front
> Optional title foreground element drawn from a specified sprite or animation.
> Drawn in front of `title.*layout*.bg` and title contents.
>> title.*layout*.front.offset = *offset_x, offset_y* (int, int) <br>
>> title.*layout*.front.anim = *anim_no* (int)<br>
>> title.*layout*.front.spr = *spr_group, spr_no* (int, int)  <br>
>> title.*layout*.front.scale = *scale_x, scale_y* (int, int) <br>
>> title.*layout*.front.facing = *facing* (int) <br>
>> title.*layout*.front.displaytime = *time* (int)<br>
>> title.*layout*.front.layerno = *layer* (int)<br>
>
> The `front` element is displayed in front of the `bg` element.

Example:
```ini
; TITLE VERTICAL
title.vertical.anchor = left
title.vertical.pos = 140,190

title.vertical.text.offset = 0,-25
title.vertical.text.font = 1,0,1, 255, 200, 100
title.vertical.text.scale = 2,2
title.vertical.text.font.height = -1
title.vertical.text.text.trials = "Trial: %s"
title.vertical.text.text.tutorial = "Lesson: %s"

title.vertical.bg.offset = 0, 0
title.vertical.bg.spr =
title.vertical.bg.anim = -1
title.vertical.bg.scale = 1.0, 1.0
title.vertical.bg.facing = 1
title.vertical.bg.displaytime = -1
title.vertical.bg.layerno = 0

; TITLE HORIZONTAL
title.horizontal.anchor = left
title.horizontal.pos = 140,190
title.horizontal.text.offset = 0,-25
title.horizontal.text.font = 1,0,1, 255, 200, 100
title.horizontal.text.scale = 2,2
title.horizontal.text.text.trials = "Trial: %s"
title.horizontal.text.text.tutorial = "Lesson: %s"
```

### steps Options
These options are set universally for all steps.
Think of it as a single place where positioning will be referenced to for steps being drawn on-screen.
They are set for both vertical and horizontal layouts, and affect placement, spacing, and scrolling of all steps as described in the next section.

> [!IMPORTANT]
> In all following steps options, *layout* is either *vertical* or *horizontal*.
> Consult the examples section if you find this nomenclature confusing.

> [!TIP]
> The use of `steps.layout.bg` is optional.

#### steps.*layout*.anchor
> Which screen edge the step readout keeps its distance from. See [Element Anchors](#element-anchors).
>> steps.*layout*.anchor = *anchor* (string) <br>
#### steps.*layout*.pos
> Specifies the origin from which all steps are drawn.
>> steps.*layout*.pos = *pos_x, pos_y* (int, int) <br>
>
> *pos_x* and *pos_y* are referenced from the top left corner of the window.
> Defaults to `0,0` when unspecified.
#### steps.*layout*.spacing
> Specifies the spacing between steps.
>> steps.*layout*.spacing = *space_x, space_y* (int, int) <br>
>
> For `vertical` layouts, *space_y* is the vertical spacing between steps (setting a non-zero *space_x* will result in a staircase, not recommended).
> For `horizontal` layouts, *space_x* is the spacing between the steps horizontally, while *space_y* is the spacing between rows of steps.
> The spacing dictates the absolute position of that step's displayed information (name, background elements, glyphs, etc.).
> Keep this in mind if you are troubleshooting display errors.
> Defaults to `0,0` when unspecified.
#### steps.*layout*.window
> This display window will be used to create automated scrolling or line returns, depending on the layout of choice.
> Two windows can be specified - one used when no `textbox` is displayed, and one used with `textbox` displayed.
>> steps.*layout*.window.withouttextbox = *x1, y1, x2, y2* (int, int, int, int) <br>
>> steps.*layout*.window.withtextbox = *x1, y1, x2, y2* (int, int, int, int) <br>
>
> Specifies a window in which steps can be drawn, referenced from top left corner of the window.
> These windows are authored in canvas space and are **not** anchored - each edge follows its own side of the screen (see [Element Anchors](#element-anchors)).
> For vertical layouts, if the number of steps times the vertical spacing exceeds the extent of the window, the scrolling logic will be enabled.
> For horizontal layouts, the width of each step (tail and head elements, glyphs width, padding, etc.) is accumulated until the value would exceed the extent of the window, at which point a new row is created.
> Defaults to `0,0,0,0` when unspecified.
#### steps.horizontal.padding
> This value is used in horizontal layouts to create padding between the glyphs for the step and the edges of the background elements.
> Used in `horizontal` layouts only.
>> steps.horizontal.padding = *pad* (int) <br>
>
> Can be set to a negative value without resulting in glitches depending on the type of tail and head background element used.
> Defaults to `0` when unspecified.
#### steps.*layout*.bg
> Optional background element drawn from a specified sprite or animation behind all steps.
> Useful if you want to make it appear as though the steps are being drawn in a box, for instance.
>> steps.*layout*.bg.offset = *offset_x, offset_y* (int, int) <br>
>> steps.*layout*.bg.spr = *spr_group, spr_no* (int, int) <br>
>> steps.*layout*.bg.anim = *anim_no* (int)<br>
>> steps.*layout*.bg.scale = *scale_x, scale_y* (int, int) <br>
>> steps.*layout*.bg.facing = *facing* (int) <br>
>> steps.*layout*.bg.displaytime = *time* (int)<br>
>> steps.*layout*.bg.layerno = *layer* (int)<br>
>
> `steps` background options support all of the usual background options - offsets from `steps.layout.pos`, animation, sprite, scaling, facing, displaytime and layer.
> This optional background element is displayed behind all other elements - `title` elements and all other step elements (text and background).

Example:
```ini
; STEPS VERTICAL
steps.vertical.anchor = left
steps.vertical.pos = 140,190
steps.vertical.spacing = 0,25
steps.vertical.window.withouttextbox = 100,175, 1180,550
steps.vertical.window.withtextbox = 100,175, 1180,550

; STEPS HORIZONTAL
steps.horizontal.anchor = left
steps.horizontal.pos = 140,180
steps.horizontal.spacing = 0,40
steps.horizontal.window.withouttextbox = 100,175, 1180,550
steps.horizontal.window.withtextbox = 100,175, 780,550
steps.horizontal.padding = 10
```

### upcomingstep, currentstep, and completedstep Options
Text elements, various background elements, and palfx modifications for those background elements can be specified on a per-step type basis (whether the step is an upcoming step, the current step, or a completed step), and all of those can be defined individually for both vertical and horizontal layouts.
Note that all offsets are computed from `steps.*layout*.pos` and associated spacing + padding based on which step is being drawn.
This section gives you full configurability of how steps are presented to the player.

> [!IMPORTANT]
> In all following options, *steptype* is either *upcomingstep*, *currentstep*, or *completedstep*.
> Consult the examples section if you find this nomenclature confusing.

> [!IMPORTANT]
> In all following options, *layout* is either *vertical* or *horizontal*.
> Consult the examples section if you find this nomenclature confusing.

#### *steptype*.vertical.text
> Responsible for drawing the per-step text specified in a definition file (`step.X.text`).
> Note that text is only drawn for vertical layouts.
>> *steptype*.vertical.text.offset = *pos_x*, *pos_y* (int, int) <br>
>> *steptype*.vertical.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> *steptype*.vertical.text.font.height = *font_height* (int)<br>
>> *steptype*.vertical.text.scale = *scale_x, scale_y* (int, int)
>
> `upcomingstep`, `currentstep` and `completedstep` text options support specifying an offset, a font, a scale for the font, and a font height.
#### *steptype*.*layout*.bg
> In `vertical` layouts, text and glyphs are displayed on top of this background element.
> For `horizontal` layouts, the `bg` element is scaled to match the width of the glyphs for that step, plus the padding specified on either side of the glyphs per `steps.horizontal.padding` - therefore, you should select a background element that looks good when stretched.
> Additionally, for `horizontal` layouts, the `bg` element can be bookended by `bg.tail` and `bg.head` elements, as described in the next section.
> Finally, the `palfx` family of parameters can be specified for any `*steptype*.*layout*.bg`, allowing users to easily create highlights/lowlights using a single sprite or anim set.
>> *steptype*.*layout*.bg.offset = *offset_x, offset_y* (int, int) <br>
>> *steptype*.*layout*.bg.spr = *spr_group, spr_no* (int, int) <br>
>> *steptype*.*layout*.bg.anim = *anim_no* (int)<br>
>> *steptype*.*layout*.bg.scale = *scale_x, scale_y* (int, int) <br>
>> *steptype*.*layout*.bg.facing = *facing* (int) <br>
>> *steptype*.*layout*.bg.displaytime = *time* (int)<br>
>> *steptype*.*layout*.bg.layerno = *layer* (int)<br>
>> *steptype*.*layout*.bg.palfx.color = *color* (int) <br>
>> *steptype*.*layout*.bg.palfx.invertall = *inv* (int)<br>
>> *steptype*.*layout*.bg.palfx.sinadd = *ampl_r, ampl_g, ampl_b, period* (int, int, int, int)<br>
>> *steptype*.*layout*.bg.palfx.mul = *mul_r, mul_g, mul_b* (int, int, int)<br>
>> *steptype*.*layout*.bg.palfx.add = *add_r, add_g, add_b* (int, int, int)<br>
>
> `upcomingstep`, `currentstep` and `completedstep` background options support all of the usual background options - offsets from `steps.layout.pos`, animation, sprite, scaling, facing, displaytime and layer.
#### *steptype*.horizontal.bg.tail / *steptype*.horizontal.bg.head
> These background elements are drawn left (tail) and right (head) of the `bg` element specified in the section above.
> These elements are optional but can be used to draw arrows, for instance, while allowing the main `bg` element to be specified in a way that it is easily stretchable.
>> *steptype*.horizontal.bg.tail.offset = *offset_x, offset_y* (int, int) <br>
>> *steptype*.horizontal.bg.tail.spr = *spr_group, spr_no* (int, int) <br>
>> *steptype*.horizontal.bg.tail.anim = *anim_no* (int)<br>
>> *steptype*.horizontal.bg.tail.scale = *scale_x, scale_y* (int, int) <br>
>> *steptype*.horizontal.bg.tail.facing = *facing* (int) <br>
>> *steptype*.horizontal.bg.tail.displaytime = *time* (int)<br>
>> *steptype*.horizontal.bg.tail.layerno = *layer* (int)<br>
>> *steptype*.horizontal.bg.head.offset = *offset_x, offset_y* (int, int) <br>
>> *steptype*.horizontal.bg.head.spr = *spr_group, spr_no* (int, int) <br>
>> *steptype*.horizontal.bg.head.anim = *anim_no* (int)<br>
>> *steptype*.horizontal.bg.head.scale = *scale_x, scale_y* (int, int) <br>
>> *steptype*.horizontal.bg.head.facing = *facing* (int) <br>
>> *steptype*.horizontal.bg.head.displaytime = *time* (int)<br>
>> *steptype*.horizontal.bg.head.layerno = *layer* (int)<br>
>
> The `tail` and `head` background elements do not need to be the same size, nor do they need to be present for `horizontal` layouts to display properly, but they enable shapes like arrows that maintain the desired shape.
#### *steptype*.*layout*.glyphs.palfx
> Allows the user to leverage the `palfx` family of parameters to highlight or lowlight the glyphs.
> Specifying glyphs will be addressed in the next section, but these options are introduced in this section since shading of the glyphs is likely completely correlated to the *steptype*.
>> *steptype*.*layout*.glyphs.palfx.color = *color* (int) <br>
>> *steptype*.*layout*.glyphs.palfx.invertall = *inv* (int)<br>
>> *steptype*.*layout*.glyphs.palfx.sinadd = *ampl_r, ampl_g, ampl_b, period* (int, int, int, int)<br>
>> *steptype*.*layout*.glyphs.palfx.mul = *mul_r, mul_g, mul_b* (int, int, int)<br>
>> *steptype*.*layout*.glyphs.palfx.add = *add_r, add_g, add_b* (int, int, int)<br>
>
> Both `bg` and `glyphs` for each respective *steptype* can receive `palfx` modifications, allowing for using the same sprites or anims for each *steptype* and simply changing the palette effect.
> Note that for `horizontal` layouts, `bg.palfx` affects `bg`, `tail` and `head` elements.
> For more detailed descriptions of each option, please refer to the [`selscreenpalfx`](#selscreenpalfx) section.

Example:
```ini
; upcomingstep shown, all same options available for currentstep and completedstep
; UPCOMINGSTEP VERTICAL
upcomingstep.vertical.text.offset = 0,0
upcomingstep.vertical.text.font = 1,0,1, 200, 200, 200
upcomingstep.vertical.text.scale = 2,2
upcomingstep.vertical.bg.offset = -20, -9
upcomingstep.vertical.bg.anim = -1
upcomingstep.vertical.bg.spr = 6551,0
upcomingstep.vertical.bg.scale = 1,1
upcomingstep.vertical.bg.facing = 1
upcomingstep.vertical.bg.displaytime = -1
upcomingstep.vertical.bg.layerno = 0
upcomingstep.vertical.bg.palfx.color = 100
upcomingstep.vertical.bg.palfx.mul = 150, 150, 150

; UPCOMINGSTEP HORIZONTAL
upcomingstep.horizontal.bg.offset = 0, 0
upcomingstep.horizontal.bg.anim = -1
upcomingstep.horizontal.bg.spr = 6552,0
upcomingstep.horizontal.bg.scale = 2.0, 2.0
upcomingstep.horizontal.bg.layerno = 0
upcomingstep.horizontal.bg.tail.offset = 0,0
upcomingstep.horizontal.bg.tail.spr = 6552,2
upcomingstep.horizontal.bg.tail.scale = 2.0, 2.0
upcomingstep.horizontal.bg.head.offset = 0, 0
upcomingstep.horizontal.bg.head.spr = 6552,1
upcomingstep.horizontal.bg.head.scale = 2.0, 2.0
upcomingstep.horizontal.bg.palfx.color = 100
upcomingstep.horizontal.bg.palfx.mul = 150, 150, 150

; COMPLETEDSTEP: greyed out
completedstep.vertical.bg.palfx.color = 0
completedstep.vertical.bg.palfx.mul = 100, 100, 100
completedstep.vertical.glyphs.palfx.color = 0
```

### Glyphs
The glyphs displayed by the Dojo are the glyphs specified in the screenpack.
Each step has a glyph line associated with it, and these parameters dictate how the glyphs are displayed on a per-step basis.

> [!IMPORTANT]
> In all following glyphs options, *layout* is either *vertical* or *horizontal*.
> Consult the examples section if you find this nomenclature confusing.

> [!CAUTION]
> In `horizontal` layouts, glyphs are the only thing drawn for a step. Make sure every step in your definition files has [`glyphs`](Writing-Trials-And-Lessons.md#stepxglyphs) if players can switch to the horizontal layout.

#### glyphs.*layout*.offset
> The offset for the glyphs is in reference to the absolute position of the step, which is computed by adding the values of `steps.layout.pos` and the step number times the appropriate `steps.layout.spacing` value.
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
> The *space_x* and *space_y* values indicate the spacing between each glyph on a single step.
> Defaults to `0,0` if left unspecified.
#### glyphs.*layout*.layerno
> Which Dojo layer the glyphs sit on.
>> glyphs.*layout*.layerno = *layer* (int) <br>
>
> Glyphs are the engine's own motif glyph anims, shared with the movelist, so the layer is set explicitly every frame rather than inherited from whatever last used them.
> Keep it **below** `menu.layerno`, or glyphs will draw over the list menu.
> See [Background Element Layers](#background-element-layers). Defaults to `0`.
#### glyphs.vertical.align / glyphs.horizontal.align
> Specifies alignment of the glyphs with respect to the offset position.
>> glyphs.*layout*.align = *align_val* (int) <br>
>
> Valid *align_val* values are `-1`, `0` and `1` for right, center, and left alignment, respectively.
> For `vertical` layouts, defaults to `1` (left) if left unspecified.
> For `horizontal` layouts, glyphs are laid against the background element; `0` (center) is the usual choice.
#### glyphs.vertical.scalewithtext
> When enabled, the Dojo will automatically scale the glyphs according to the selected font height.
> The `scalewithtext` option is only available for vertical layouts.
>> glyphs.vertical.scalewithtext = *bool* (bool) <br>
>
> Valid values are `true` or `false` - defaults to `false` when unspecified.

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

### Counter and Timers
The Dojo provides a counter and two timers that can be displayed to augment the player's experience.
The `counter` can be used to display which entry the player is on, and two timers are made available: `currenttimer` and `totaltimer`.
The purpose of `currenttimer` is to track the time spent on a single entry and it therefore resets every time a new entry is attempted.
The purpose of `totaltimer` is to track the time elapsed in the session so far.
It is blanked for the remainder of the session if the player skips or rewinds with the pause menu.

> [!TIP]
> The use of `counter`, `currenttimer` and `totaltimer` is optional.

> [!NOTE]
> Whether the two timers are drawn at all is also a player preference. `TotalTimer` and `TrialTimer` / `LessonTimer` in [`config.ini`](Configuration.md#options) (`true` / `false`) gate `totaltimer` and `currenttimer` respectively, and win over whatever is authored here.

> [!TIP]
> `counter`, `totaltimer`, `currenttimer` and `reset.text` each accept an [`anchor`](#element-anchors).

#### counter.pos
> Specifies the origin coordinates for `counter`.
>> counter.pos = *pos_x, pos_y* (int, int) <br>
>
> *pos_x* and *pos_y* are referenced from the top left corner of the window.
> Defaults to `0,0` when unspecified.
#### counter.font
> Sets the font used for `counter`.
>> counter.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> counter.scale = *scale_x, scale_y* (int, int) <br>
>> counter.font.height = *font_height* (int)<br>
>
> Set font selection and scale.
#### counter.text
> Sets the string to be displayed by the counter.
>> counter.text = *tc_string* (string)<br>
>
> Accepts two modifiers, `%s` (displays current entry number) and `%t` (displays total number of entries).
#### counter.allclear.text
> Sets the string to be displayed by the counter when all entries have been cleared.
>> counter.allclear.text = *tc_ac_string* (string)<br>
#### counter.nodata.text
> Sets the string to be displayed by the counter when there is nothing to play.
>> counter.nodata.text = *tc_nd_string* (string)<br>
>
> Only displayed when a character without a valid definition file has been loaded into the mode.
#### totaltimer
> Sets the string to be displayed by the total timer.
>> totaltimer.anchor = *anchor* (string) <br>
>> totaltimer.pos = *pos_x, pos_y* (int, int) <br>
>> totaltimer.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> totaltimer.scale = *scale_x, scale_y* (int, int) <br>
>> totaltimer.font.height = *font_height* (int)<br>
>> totaltimer.text = *ttt_string* (string)<br>
>
> `totaltimer.text` accepts one modifier, `%s`, which displays the total time.
#### currenttimer
> Sets the string to be displayed by the current entry's timer.
>> currenttimer.anchor = *anchor* (string) <br>
>> currenttimer.pos = *pos_x, pos_y* (int, int) <br>
>> currenttimer.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> currenttimer.scale = *scale_x, scale_y* (int, int) <br>
>> currenttimer.font.height = *font_height* (int)<br>
>> currenttimer.text = *ctt_string* (string)<br>
>
> `currenttimer.text` accepts one modifier, `%s`, which displays the current entry's time.

Example:
```ini
; COUNTER AND TIMERS
counter.anchor = left
counter.pos = 10,690
counter.font = 1,0,1
counter.scale = 2,2
counter.font.height = -1
counter.text.trials = "Trial %s of %t"
counter.text.tutorial = "Lesson %s of %t"
counter.allclear.text.trials = "All Trials Clear"
counter.allclear.text.tutorial = "All Lessons Clear"
counter.nodata.text.trials = "No Trials Data Found"
counter.nodata.text.tutorial = "No lessons for this character"

totaltimer.anchor = right
totaltimer.pos = 1270,690
totaltimer.font = 1,0,-1
totaltimer.scale = 2,2
totaltimer.font.height = -1
totaltimer.text.trials = "Trial Timer: %s"
totaltimer.text.tutorial = "Total Time: %s"

currenttimer.anchor = right
currenttimer.pos = 1270,710
currenttimer.font = 1,0,-1
currenttimer.scale = 2,2
currenttimer.font.height = -1
currenttimer.text.trials = "Current Trial: %s"
currenttimer.text.tutorial = "Lesson Time: %s"
```

### Reset Enable and Reset Reminder
The Dojo allows the player to reset the position of the player and dummy at will with a configurable key combination, as long as this feature is enabled.
Definition files can specify [player and/or dummy positions](Writing-Trials-And-Lessons.md#playerpos-and-dummypos), and resetting will place the player and dummy according to them; otherwise both return to centre stage.
A reset also restarts the dummy's [`dummyscript`](Writing-Trials-And-Lessons.md#dummyscript) from the top.

#### reset.enabled
> Sets whether the player can reset positions.
>> reset.enabled = *reset_bool* (bool) <br>
>
> *reset_bool* is either `true` or `false`.
> Defaults to `true` when unspecified.
#### reset.buttonpress
> Sets the key combination that resets positions.
>> reset.buttonpress = *combo* (string) <br>
>
> Buttons are joined with `&` for a simultaneous press - e.g. `d&w`.
> Defaults to `d&w` when unspecified.
#### reset.text
> Sets the string to be displayed to remind the player they can reset positions with the key input.
>> reset.text.anchor = *anchor* (string) <br>
>> reset.text.pos = *pos_x, pos_y* (int, int) <br>
>> reset.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> reset.text.scale = *scale_x, scale_y* (int, int) <br>
>> reset.text.font.height = *font_height* (int)<br>
>> reset.text.text = *rs_string* (string)<br>
>
> Only displayed when `reset.enabled` is set to `true`.
> Can be left unspecified if not needed.

Example:
```ini
reset.enabled = true
reset.buttonpress = d&w
reset.text.anchor = left
reset.text.pos = 10,710
reset.text.font = 1,0,1
reset.text.scale = 2,2
reset.text.font.height = -1
reset.text.text = "Hit d + w to reset position"
```

### "Success" and "All Clear" Banners
The Dojo allows the specification of animations and/or text when an entry is cleared, and when all entries are cleared.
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
> Drawn behind the text contents.
>> success.bg.offset = *offset_x, offset_y* (int, int) <br>
>> success.bg.anim = *anim_no* (int)<br>
>> success.bg.spr = *spr_group, spr_no* (int, int) <br>
>> success.bg.scale = *scale_x, scale_y* (int, int) <br>
>> success.bg.facing = *facing* (int) <br>
>> success.bg.displaytime = *time* (int)<br>
>> success.bg.layerno = *layer* (int)<br>
>
> The same options exist for `allclear.bg`.
> Success and allclear options support all of the usual background options - offset (from `success.pos` or `allclear.pos`, respectively), animation or sprite, scaling, facing, displaytime and layer.
#### success.front / allclear.front
> Success or allclear foreground element drawn from a specified sprite or animation.
> Drawn in front of `success.bg / allclear.bg` and text contents.
>> success.front.offset = *offset_x, offset_y* (int, int) <br>
>> success.front.anim = *anim_no* (int)<br>
>> success.front.spr = *spr_group, spr_no* (int, int) <br>
>> success.front.scale = *scale_x, scale_y* (int, int) <br>
>> success.front.facing = *facing* (int) <br>
>> success.front.displaytime = *time* (int)<br>
>> success.front.layerno = *layer* (int)<br>
>
> The same options exist for `allclear.front`.
> The `front` element is displayed in front of the `bg` element.

> [!TIP]
> `success` and `allclear` each accept an [`anchor`](#element-anchors) (`center` is usual for a mid-screen banner), and every `bg` / `front` element accepts a [`layerno`](#background-element-layers).

Example:
```ini
; SUCCESS BANNER
success.anchor = center
success.pos = 640,360
success.snd = 600,0
success.text.text = "SUCCESS"
success.text.offset = 0,0
success.text.font = 4,0,0, 255, 100, 100
success.text.displaytime = 70
success.text.scale = 3,3
success.text.font.height = -1

; ALL CLEAR BANNER
allclear.anchor = center
allclear.pos = 640,360
allclear.snd = 900,0
allclear.text.text = "ALL CLEAR"
allclear.text.offset = 0,0
allclear.text.font = 4,0,0, 255, 100, 100
allclear.text.displaytime = 70
allclear.text.scale = 3,3
allclear.text.font.height = -1
```

### instructions
The instruction pages are shown when an entry with [`page.N.*`](Writing-Trials-And-Lessons.md#pagentitle-and-pagentext) keys starts, and again from the pause menu's **Show Instructions**.
Play is held while they are up, and nothing of the entry is drawn until they are cleared. The menu's done key turns the page (or finishes the typing), and its cancel key goes back one.

Every element is placed relative to `instructions.pos`. Everything in this block sits on layer `2` unless it names its own.

> [!TIP]
> Without an `instructions` block, the pages fall back to built-in defaults (a centred overlay with the title, body and page number) the first time an entry uses them.

#### instructions.pos / instructions.snd
>> instructions.pos = *pos_x, pos_y* (int, int)<br>
>> instructions.snd = *snd_group, snd_no* (int, int)<br>
>
> `instructions.pos` is the origin for every element below.
> `instructions.snd` is played when the pages open; `-1,0` plays nothing.
#### instructions.overlay
> A solid colour window drawn behind the pages, dimming the match.
>> instructions.overlay.visible = *bool* (bool)<br>
>> instructions.overlay.window = *x1, y1, x2, y2* (int, int, int, int)<br>
>> instructions.overlay.col = *r, g, b* (int, int, int)<br>
>> instructions.overlay.alpha = *source_alpha, dest_alpha* (int, int)<br>
>> instructions.overlay.layerno = *layer* (int)<br>
>
> The `window` is relative to `instructions.pos`.
#### instructions.bg / instructions.front
> Art drawn behind (`bg`, over the overlay) and in front of (`front`) the page contents.
>> instructions.bg.offset / .spr / .anim / .scale / .layerno<br>
>> instructions.front.offset / .spr / .anim / .layerno<br>
#### instructions.title
> The page's title: `page.N.title`, or the entry's name.
>> instructions.title.offset = *offset_x, offset_y* (int, int)<br>
>> instructions.title.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> instructions.title.scale = *scale_x, scale_y* (int, int)<br>
>> instructions.title.font.height = *font_height* (int)<br>
>> instructions.title.text = *string* (string)<br>
>> instructions.title.layerno = *layer* (int)<br>
>
> In `instructions.title.text`, `%s` is the title.
#### instructions.text
> The page's body: `page.N.text`, wrapped inside its window and typed out.
>> instructions.text.offset = *offset_x, offset_y* (int, int)<br>
>> instructions.text.window = *x1, y1, x2, y2* (int, int, int, int)<br>
>> instructions.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> instructions.text.scale = *scale_x, scale_y* (int, int)<br>
>> instructions.text.font.height = *font_height* (int)<br>
>> instructions.text.drawspeed = *speed* (int)<br>
>> instructions.text.layerno = *layer* (int)<br>
>
> The text wraps at the window's edges; `\n` in the definition file forces a line break.
> `drawspeed` is frames per character as the text types out; `0` shows it at once.
#### instructions.page
> The page number.
>> instructions.page.offset / .font / .scale / .font.height / .layerno<br>
>> instructions.page.text = *string* (string)<br>
>> instructions.page.snd = *snd_group, snd_no* (int, int)<br>
>
> In `instructions.page.text`, `%s` is the page number and `%t` the number of pages.
> `instructions.page.snd` is played each time a page is shown, the first one included. A page can play its own instead with [`page.N.snd`](Writing-Trials-And-Lessons.md#pagensnd).
#### instructions.prompt
> A prompt telling the player how to continue.
>> instructions.prompt.offset / .font / .scale / .font.height / .layerno<br>
>> instructions.prompt.text = *string* (string)<br>
#### instructions.portrait
> A portrait drawn with the pages, the way `textbox.portrait` is drawn with the textbox.
>> instructions.portrait.source = *source* (string)<br>
>> instructions.portrait.spr = *spr_group, spr_no* (int, int)<br>
>> instructions.portrait.anim = *anim_no* (int)<br>
>> instructions.portrait.offset = *offset_x, offset_y* (int, int)<br>
>> instructions.portrait.window = *x1, y1, x2, y2* (int, int, int, int)<br>
>> instructions.portrait.facing = *facing* (int)<br>
>> instructions.portrait.scale = *scale_x, scale_y* (int, int)<br>
>> instructions.portrait.layerno = *layer* (int)<br>
>
> *source* is `system` (spr and anim from the module's own sprites and actions) or `char` (from P1's own `.sff` and `.air`).
> `window` clips the portrait; `0,0, 0,0` leaves it unclipped.
> A page can show its own with [`page.N.portrait.spr` / `.anim` / `.source`](Writing-Trials-And-Lessons.md#pagenportraitspr-pagenportraitanim-and-pagenportraitsource), which replace the `spr` and `anim` given here.

Example:
```ini
; INSTRUCTION PAGES
instructions.pos = 640,360
instructions.snd = -1,0

instructions.overlay.visible = true
instructions.overlay.window = -640,-360, 640,360
instructions.overlay.col = 0, 0, 0
instructions.overlay.alpha = 0, 160
instructions.overlay.layerno = 2

instructions.title.offset = 0,-150
instructions.title.font = 4,0,0, 255, 220, 120
instructions.title.scale = 1,1
instructions.title.font.height = -1
instructions.title.text = "%s"

instructions.text.offset = -380,-100
instructions.text.window = -390,-110, 390,130
instructions.text.font = 1,0,1
instructions.text.scale = 2,2
instructions.text.font.height = -1
instructions.text.drawspeed = 1

instructions.page.offset = 380,170
instructions.page.font = 1,0,-1, 190, 190, 190
instructions.page.scale = 2,2
instructions.page.text = "%s/%t"
instructions.page.snd = -1,0

instructions.portrait.source = "char"
instructions.portrait.spr = 9000,1
instructions.portrait.anim = -1
instructions.portrait.offset = -620,-110
instructions.portrait.window = 0,0, 0,0
instructions.portrait.facing = 1
instructions.portrait.scale = 1.5,1.5

instructions.prompt.offset = 0,170
instructions.prompt.font = 1,0,0, 255, 255, 255
instructions.prompt.scale = 2,2
instructions.prompt.text = "Press to continue"
```

### hint
Shown once the player has failed an entry [`hintafter`](Writing-Trials-And-Lessons.md#hint-and-hintafter) times, while the player's **Hints** preference is on.

>> hint.pos = *pos_x, pos_y* (int, int)<br>
>> hint.text.offset / .font / .scale / .font.height<br>
>> hint.text.text = *string* (string)<br>
>> hint.text.window = *x1, y1, x2, y2* (int, int, int, int)<br>
>> hint.bg.offset / .spr / .anim / .layerno<br>
>
> In `hint.text.text`, `%s` is the entry's `hint`.
> `hint.text.window` is the window the hint is drawn in, relative to `hint.pos`; `0,0, 0,0` sets none.

Example:
```ini
hint.pos = 640,640
hint.text.offset = 0,0
hint.text.font = 1,0,0, 255, 230, 140
hint.text.scale = 2,2
hint.text.font.height = -1
hint.text.text = "Hint: %s"
hint.text.window = 0,0, 0,0
```

### Demonstration Elements
Three elements support [demos](Demos-And-Dummy-Scripts.md):

- **`demo`** - the banner shown while a demo plays. The same element shows **REC** (or **REC DUMMY**) with a frame count while you [record](Demos-And-Dummy-Scripts.md#recording-a-demo).
- **`demoprompt`** - the prompt pointing the player at Watch Demo, shown once they have failed [`demoafter`](Writing-Trials-And-Lessons.md#demoscript-and-demoafter) times.
- **`demoonlyprompt`** - the controls prompt under a [demonstrations-only](Demos-And-Dummy-Scripts.md#demonstrations-only) demo.

>> demo.pos = *pos_x, pos_y* (int, int)<br>
>> demo.text.offset / .font / .scale / .font.height<br>
>> demo.text.text = *string* (string)<br>
>> demo.bg.offset / .spr / .anim / .layerno<br>
>> demoprompt.pos = *pos_x, pos_y* (int, int)<br>
>> demoprompt.text.offset / .font / .scale / .font.height<br>
>> demoprompt.text.text = *string* (string)<br>
>> demoonlyprompt.pos = *pos_x, pos_y* (int, int)<br>
>> demoonlyprompt.text.offset / .font / .scale / .font.height<br>
>> demoonlyprompt.text.text = *string* (string)<br>
>> demoonlyprompt.text.last = *string* (string)<br>
>
> `demoonlyprompt.text.last` replaces `demoonlyprompt.text.text` on the last lesson, where a press opens the lesson list instead of moving on.

Example:
```ini
demo.pos = 640,90
demo.text.offset = 0,0
demo.text.font = 4,0,0, 120, 200, 255
demo.text.scale = 2,2
demo.text.font.height = -1
demo.text.text = "DEMO"

demoprompt.pos = 640,600
demoprompt.text.font = 1,0,0, 120, 200, 255
demoprompt.text.scale = 2,2
demoprompt.text.text = "Stuck? Pause and pick Watch Demo."

demoonlyprompt.pos = 640,600
demoonlyprompt.text.font = 1,0,0, 120, 200, 255
demoonlyprompt.text.scale = 2,2
demoonlyprompt.text.text = "Press any button: next lesson"
demoonlyprompt.text.last = "Press any button: lesson list"
```

### Repetition Counter
Shown for entries with [`repeat`](Writing-Trials-And-Lessons.md#repeat) above 1: the clears made so far, out of the number required.

>> repcounter.pos = *pos_x, pos_y* (int, int)<br>
>> repcounter.snd = *snd_group, snd_no* (int, int)<br>
>> repcounter.text.offset / .font / .scale / .font.height<br>
>> repcounter.text.text = *string* (string)<br>
>> repcounter.bg.offset / .spr / .anim / .layerno<br>
>
> In `repcounter.text.text`, `%s` is the clears made and `%t` the clears required (e.g. "2 / 5").
> `repcounter.snd` is played each time the count goes up; `-1,0` plays nothing.

Example:
```ini
repcounter.pos = 640,120
repcounter.snd = -1,0
repcounter.text.font = 4,0,0, 255, 255, 255
repcounter.text.scale = 2,2
repcounter.text.text = "%s / %t"
```

### Element Anchors
Every element on this page is authored on the [`localcoord`](#localcoord) canvas, but the screen it lands on is whatever aspect the match is running at (with the aspect ratio option set to `stage`, every stage can bring its own). The module keeps the authored scale - text and sprites are the same size at every aspect - and moves each element to the edge it was authored against.

> [!IMPORTANT]
> The `anchor` key sets which edge an element keeps its distance from.

>> *element*.anchor = *anchor* (string)<br>
>
> Valid values are:
> - `left` - keeps its distance from the left edge (the default for anything authored on the left).
> - `center` - stays the same fraction across.
> - `right` - keeps its distance from the right edge.
>
> The elements that take `anchor` are `title.`*layout*, `steps.`*layout*, `counter`, `totaltimer`, `currenttimer`, `reset.text`, `textbox`, `success`, `allclear`, and `menu`.
> Leave it out and the module infers one from where the element sits on the canvas - correct for the usual corner-pinned HUD, but only a guess, so state it outright if the element matters.
>
> The two windows authored in canvas space - `steps.`*layout*`.window.*` and `menu.overlay.window` - are **not** anchored: each edge follows its own side of the screen, so they keep their authored margins and stretch or narrow with the aspect.
>
> None of this does anything when the stage's aspect matches the canvas - every number is then used exactly as authored.

Example:
```ini
counter.anchor = left
totaltimer.anchor = right
success.anchor = center
```

### Background Element Layers
Every `bg` and `front` element on this page (including the horizontal layout's `bg.tail` and `bg.head`) accepts a `layerno` parameter, as does `glyphs.`*layout*`.layerno`, every element of the [instruction pages](#instructions), and every element of the [list menu](#list-menu-menu-options).

>> *element*.layerno = *layer* (int)<br>
>
> Valid values are `-1`, `0`, `1` and `2`; anything higher is clamped to `2`. Defaults to `0` for the HUD, and `2` for the instruction pages and the list menu.
> All of these layers are drawn **on top of** the stage and the characters - `layerno` only orders Dojo elements against each other.
> Elements sharing a layer keep their usual draw order (`steps` bg, title, textbox, then the individual steps and their glyphs), so raising an element's `layerno` is how you pull it in front of something that would normally be drawn after it.

### List Menu (`menu` options)
The list menu is the list of trials or lessons, drawn by the module. It is shown when the match loads (per [`listdisplay`](#listdisplay)) and again whenever the player picks **Trials List** / **Lesson List** from the pause menu. Because the module draws it, everything about it is configured here rather than in the screenpack's pause menu sections.

Rows are laid out from `menu.pos`, `menu.spacing` apart, `menu.visibleitems` at a time. A row is one of three kinds, each with its own text and background:
- **header** - the chapter filter, shown only when there is more than one to cycle
- **item** - a trial or lesson. Uses `.active` when the cursor is on it, `.selected` for the entry in play, and `.locked` for an entry a [gated](The-Dojo-Modes.md#gating) file has not opened yet
- the section's own tail items (**Back** among them) are drawn as plain items

Every `bg` / `front` / `cursor` / `status` element takes the usual `spr`, `anim`, `offset`, `scale`, `facing`, `displaytime` and `layerno` parameters. Leave `spr` empty and `anim` at `-1` to draw nothing.

> [!TIP]
> When no entry for the character declares a [`chapter`](Writing-Trials-And-Lessons.md#chapter), there is nothing to filter by - the header is hidden and the list is flat and in file order.

#### menu.layerno / menu.anchor
>> menu.layerno = *layer* (int)<br>
>> menu.anchor = *anchor* (string)<br>
>
> `menu.layerno` is the layer every element in this block sits on unless it names its own. The menu covers a live match, so it defaults to `2` rather than sharing layer `0` with the HUD.
> `menu.anchor` moves the whole menu as one unit (see [Element Anchors](#element-anchors)); `center` is usual for a centred block.
#### menu.pos / menu.spacing / menu.visibleitems / menu.window
>> menu.pos = *pos_x, pos_y* (int, int)<br>
>> menu.spacing = *space_x, space_y* (int, int)<br>
>> menu.visibleitems = *count* (int)<br>
>> menu.window = *x1, y1, x2, y2* (int, int, int, int)<br>
>
> `menu.window` clips every row's text to this rectangle. Leave it unset for no clipping.
#### menu.bg / menu.front / menu.overlay
>> menu.bg.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> menu.front.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> menu.overlay.visible = *bool* (bool)<br>
>> menu.overlay.window = *x1, y1, x2, y2* (int, int, int, int)<br>
>> menu.overlay.col = *r, g, b* (int, int, int)<br>
>> menu.overlay.alpha = *source_alpha, dest_alpha* (int, int)<br>
>> menu.overlay.layerno = *layer* (int)<br>
>
> `menu.overlay` dims whatever is behind the menu. Set `visible` to `false` to leave the match visible. `alpha` is source,destination, as with every other overlay in the engine: `0,128` halves what is behind it; raising the first number adds `col` to the picture rather than dimming it.
> The overlay `window` is authored in canvas space and is **not** anchored (see [Element Anchors](#element-anchors)).
#### menu.title
>> menu.title.offset = *offset_x, offset_y* (int, int)<br>
>> menu.title.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
>> menu.title.scale = *scale_x, scale_y* (int, int)<br>
>> menu.title.font.height = *font_height* (int)<br>
>> menu.title.text = *string* (string)<br>
>
> The shipped file sets `menu.title.text.trials = "Trial Selection"` and `menu.title.text.tutorial = "Lessons"`.
#### menu.headerdisplay
> Picks the shape of the chapter filter header.
>> menu.headerdisplay = *shape* (string)<br>
>
> - `default` - one banner, naming the filter on show. Arrows mark that there are others.
> - `sidebyside` - every filter laid out `menu.header.spacing` apart, the one on show wearing the `menu.header.active` elements.
>
> Defaults to `default`.
#### menu.header
> The chapter filter the player cycles with left and right, and how many of it are cleared. It is pinned: `menu.header.offset` places it relative to `menu.pos` and it stays there while the rows scroll underneath.
>> menu.header.offset = *offset_x, offset_y* (int, int)<br>
>> menu.header.spacing = *space_x, space_y* (int, int)<br>
>> menu.header.text.offset / .font / .scale / .font.height<br>
>> menu.header.value.offset / .font / .scale / .font.height<br>
>> menu.header.value.text = *string* (string)<br>
>> menu.header.active.text.* / .value.*<br>
>> menu.header.bg.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>
> `menu.header.value.text` formats the cleared tally; `""` leaves it off (which `sidebyside` often wants once several filters are on one line).
> `menu.header.active.*` styles the filter on show; it inherits from the plain header elements, so declare only what should differ.
> The filter names come from the pause menu sections - see [Chapter Labels](Pause-Menu-Options.md#chapter-labels).
#### menu.item
>> menu.item.text.offset / .font / .scale / .font.height<br>
>> menu.item.bg.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> menu.item.active.text.* / .active.bg.*<br>
>> menu.item.selected.text.*<br>
>> menu.item.locked.text.*<br>
>> menu.item.active.overlay.visible / .window / .col / .alpha / .layerno<br>
>
> `.active` is the row the cursor is on; `.selected` is the entry currently in play, whether or not the cursor is on it; `.locked` is an entry a gated file has not opened yet.
> `menu.item.active.overlay` is a rect drawn under the row the cursor is on - the highlight bar that follows it down the list. It works like `menu.overlay`, except its `window` is `x1,y1,x2,y2` taken from that row's origin rather than from the screen, so it travels with the cursor: `y1` is how far above the row's baseline the bar starts, `y2` how far below it ends. Give the window no area, or set `visible` to `false`, to highlight the row by text colour alone.
#### Per-Chapter Overrides
> Any of the row and banner elements above can be respecified for a single chapter by putting the chapter's id straight after `item` or `header`:
>
>> menu.item.*chapter*.text.* - an entry in that chapter, at rest<br>
>> menu.item.*chapter*.active.text.* - ...under the cursor<br>
>> menu.item.*chapter*.selected.text.* - ...when it is the entry in play<br>
>> menu.item.*chapter*.bg.* / .active.bg.* / .active.overlay.*<br>
>> menu.header.*chapter*.text.* / .value.* / .bg.*<br>
>
> A chapter's id is its name in lowercase, with anything other than letters and digits turned into `_` (`Advanced Movement` becomes `advanced_movement`). `other` is the entries that declare no chapter, and the banner adds `all`, the unfiltered view.
> A chapter whose id would clash with a structural key (`text`, `bg`, `active`, `selected`, `overlay`, `locked`, `value`, `spacing`, `offset`) gets a trailing underscore: a chapter named "Locked" is `locked_`.
> Declare only what differs: anything a chapter leaves out is inherited from the shared element it overrides, so a colour change is one line. Offsets are relative to the row, so a chapter can sit somewhere else on the line.

Example:
```ini
; Make Combos entries red, shift them right, give the Combos banner its own sprite:
menu.item.combos.text.font = 1,0,1, 255, 90, 90
menu.item.combos.text.offset = 12,0
menu.item.combos.active.text.font = 1,0,1, 255, 160, 160
menu.header.combos.bg.spr = 6550,0
```
#### menu.cursor
> Drawn on the active row, under its text.
>> menu.cursor.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
#### menu.status (clear marker)
> Whether an entry has been cleared, is still to clear, or is locked, shown at `menu.status.offset` from the row's origin.
>> menu.status.offset = *offset_x, offset_y* (int, int)<br>
>> menu.status.cleared.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> menu.status.cleared.text = *string* (string)<br>
>> menu.status.cleared.font / .font.height<br>
>> menu.status.uncleared.* (same keys)<br>
>> menu.status.locked.* (same keys)<br>
>
> Name a sprite or an anim and it is drawn there; leave both unset and the `.text` label is drawn instead. That is the swap: point `status.cleared.spr` at your own sprite and it replaces the `"CLEAR"` text. Set a state's `text` to `""` and leave its art unset to show nothing for that state. Only one of the two is ever drawn, so `.scale` applies to whichever it is.
#### menu.besttime
> The best clear time for a cleared entry.
>> menu.besttime.offset / .font / .scale / .font.height<br>
>> menu.besttime.text = *string* (string)<br>
>
> `%s` is the best clear time. Set `text` to `""` to leave times off the menu entirely.
#### menu.arrow.up / menu.arrow.down
> Shown when the list runs past `menu.visibleitems` in that direction. Offsets are relative to `menu.pos`.
>> menu.arrow.*dir*.offset / .spr / .anim / .scale / .facing / .displaytime / .layerno<br>
>> menu.arrow.*dir*.text = *string* (string)<br>
>> menu.arrow.*dir*.font / .font.height<br>
>
> Like the clear marker, each arrow takes either art or a label: name a sprite or an anim and it is drawn, leave both unset and `.text` is drawn instead. Set `.text` to `""` with no art to hide an arrow.

Example:
```ini
; LIST MENU
menu.anchor = center
menu.pos = 320,240
menu.layerno = 2
menu.spacing = 0,26
menu.visibleitems = 9
menu.window =

menu.overlay.visible = true
menu.overlay.window = 0,0,1280,720
menu.overlay.col = 0,0,0
menu.overlay.alpha = 0,64
menu.overlay.layerno = 0

menu.title.offset = 320,-52
menu.title.font = 1,0,0, 255, 255, 255
menu.title.scale = 2,2
menu.title.font.height = -1
menu.title.text.trials = "Trial Selection"
menu.title.text.tutorial = "Lessons"

menu.headerdisplay = default
menu.header.offset = 0, -26
menu.header.spacing = 150,0
menu.header.text.font = 1,0,1, 255, 220, 120
menu.header.text.scale = 2,2
menu.header.value.offset = 640,0
menu.header.value.font = 1,0,-1, 255, 220, 120
menu.header.value.scale = 2,2
menu.header.value.text = "%s"
menu.header.active.text.font = 1,0,1, 255, 255, 255
menu.header.active.value.font = 1,0,-1, 255, 255, 255

menu.item.text.font = 1,0,1, 190, 190, 190
menu.item.text.scale = 2,2
menu.item.locked.text.font = 1,0,1, 110, 110, 110
menu.item.active.overlay.visible = true
menu.item.active.overlay.window = -12,-15, 652,10
menu.item.active.overlay.col = 255,255,255
menu.item.active.overlay.alpha = 48,255
menu.item.active.overlay.layerno = 2
menu.item.selected.text.font = 1,0,1, 120, 255, 160
menu.item.active.text.font = 1,0,1, 255, 255, 255

menu.status.offset = 500,0
menu.status.cleared.text = "CLEAR"
menu.status.cleared.font = 1,0,1, 120, 255, 160
menu.status.uncleared.text = "----"
menu.status.uncleared.font = 1,0,1, 130, 130, 130
menu.status.locked.text = "LOCKED"
menu.status.locked.font = 1,0,1, 110, 110, 110

menu.besttime.offset = 640,0
menu.besttime.font = 1,0,-1, 190, 190, 190
menu.besttime.scale = 2,2
menu.besttime.text = "%s"

menu.arrow.up.offset = 660, 0
menu.arrow.up.anim = 65510
menu.arrow.down.offset = 660,210
menu.arrow.down.anim = 65511
```

### Animations
Actions for any `anim` parameter can be declared at the bottom of `dojo.def` (or in an optional `dojo.air` beside `dojo.lua`). Sprite numbers refer to `dojo.sff`, or the screenpack's `system.sff` when there is none.
The shipped file declares the list menu's scroll arrows:

```ini
[Begin Action 65510] ; Up arrow for the list menu
6551,0, 0,0, 20,,AS0D256, 1,1, 90
Interpolate Blend
6551,0, 0,0, 60,,AS128D128, 1,1, 90
Interpolate Blend
6551,0, 0,0, 20,,AS0D256, 1,1, 90

[Begin Action 65511] ; Down arrow for the list menu
6551,0, 16,0, 20,,AS0D256, 1,1, 270
Interpolate Blend
6551,0, 16,0, 60,,AS128D128, 1,1, 270
Interpolate Blend
6551,0, 16,0, 20,,AS0D256, 1,1, 270
```
