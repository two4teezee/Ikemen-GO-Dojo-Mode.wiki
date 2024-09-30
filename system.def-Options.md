Using this external module allows full customization of the trials mode in system.def, with sprites in `system.sff` or in `trials.sff`, if so desired. If you are using `trials.sff`, make sure you point to it in the system.def's [Files] section as `trialsbgdef = trials.sff`.

The universal trials mode supports **vertical** trials readouts, and **horizontal** readouts as seen in KOF XIV, among other games. The sample `system.def` included in this file can be configured to support either layouts, but as shown, it is configured to work exclusively with default assets (only uses fonts and stock glyphs, for instance). Below you'll find a brief summary of screenpack features supported by trials mode. For more detail, please consult the example `system.def` templates provided in this file for both vertical and horizontal layouts.

You can make the trials mode look as fancy or as basic as you want. The `system.def` trials mode example included in the readme only leverage "stock" Ikemen fonts and sprites in the most minimal way possible.

For a complete implementation, refer to [readme.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/README.md). This wiki page provides greater detail on each parameters in that example.

<details>
    <summary>Reference system.def entry for Trials Mode</summary>

    ```
    [Trials Mode]
    ; GENERAL TRIALS OPTIONS ---------------------------------------------------
    ; trialsresetonsuccess: set to "true" to reset character positions after each trial success (except the final one). Can optionally specify fadein and fadeout parameters - will default to shown values.
    ; trialslayout: "vertical" or "horizontal" are the only valid values. Defaults to "vertical" if not specified. Affects scrolling logic, as stated above, also enables dynamic step width. Can be changed via the pause menu if screenpack author leaves the option in.
    ; --------------------------------------------------------------------------
    trialsresetonsuccess = "false"
    trialslayout = "vertical"

    ; SELSCREENPALFX -----------------------------------------------------------
    ; Sets specified palfx color to character portraits WITHOUT trials files in the trials select screen. See definition for palfx for different fields and options.
    ; --------------------------------------------------------------------------
    selscreenpalfx.color = 0
    ; selscreenpalfx.invertall = 0
    ; selscreenpalfx.sinadd = 0, 0, 0, 0
    selscreenpalfx.mul = 100, 100, 100
    ; selscreenpalfx.add = 0, 0, 0

    ; RESETONSUCCESS FADES -----------------------------------------------------
    ; Used when "trialsresetonsuccess" is set to "true"
    ; --------------------------------------------------------------------------
    ; fadein.time = 40
    ; fadein.col = {0, 0, 0}
    ; fadein.anim = -1
    ; fadeout.time = 40
    ; fadeout.col = {0, 0, 0}
    ; fadeout.anim = -1


    ; TRIALSTEPS OPTIONS -------------------------------------------------------
    ; TRIALSTEPS options can be specified for both vertical and horizontal layouts simultaneously.
    ; trialsteps.<layout>.pos: local origin from which trial steps are drawn. Other elements have their own origin specifications.
    ; trialsteps.<layout>.spacing: spacing between trial steps. For horizontal layout, the second argument determines the spacing between rows.
    ; trialsteps.<layout>.window: X1,Y1,X2,Y2: display window for trials--will create automated scrolling or line returns, depending on the trial layout of choice
    ; trialsteps.horizontal.padding: horizontal layouts only - padding between glyphs and edges of the background element along the x (horizontal) axis.
    ; TRIALSTEPS VERTICAL ------------------------------------------------------
    trialsteps.vertical.pos = 140,150
    trialsteps.vertical.spacing = 0,25
    trialsteps.vertical.window = 100,175, 1180,550
    ; TRIALSTEPS HORIZONTAL ----------------------------------------------------
    trialsteps.horizontal.pos = 140,175
    trialsteps.horizontal.spacing = 1,40
    trialsteps.horizontal.window = 100,175, 1180,550
    trialsteps.horizontal.padding = 10

    ; TRIALTITLE OPTIONS -------------------------------------------------------
    ; TRAILTITLE options can be specified for both vertical and horizontal layouts simultaneously.
    ; TRIALTITLE VERTICAL ------------------------------------------------------
    trialtitle.vertical.pos = 140,140
    trialtitle.vertical.text.offset = 0,-17
    trialtitle.vertical.text.font = 2,0,1, 255, 200, 100
    ; trialtitle.vertical.text.text = "Trial: %s"
    ; trialtitle.vertical.text.scale = 
    ; trialtitle.vertical.text.font.height =
    ; trialtitle.vertical.bg.offset = 
    ; trialtitle.vertical.bg.anim = 
    ; trialtitle.vertical.bg.scale = 
    ; trialtitle.vertical.bg.spr = 
    ; trialtitle.vertical.bg.displaytime = 
    ; trialtitle.vertical.front.offset = 
    ; trialtitle.vertical.front.anim = 
    ; trialtitle.vertical.front.scale = 
    ; trialtitle.vertical.front.spr = 
    ; trialtitle.vertical.front.displaytime = 
    ; TRIALTITLE HORIZONTAL ----------------------------------------------------
    trialtitle.horizontal.pos = 140,140
    trialtitle.horizontal.text.offset = 0,-17
    trialtitle.horizontal.text.font = 2,0,1, 255, 200, 100
    ; trialtitle.horizontal.text.text = "Trial: %s"
    ; trialtitle.horizontal.text.scale = 
    ; trialtitle.horizontal.text.font.height =
    ; trialtitle.horizontal.bg.offset =
    ; trialtitle.horizontal.bg.anim =
    ; trialtitle.horizontal.bg.scale = 
    ; trialtitle.horizontal.bg.spr = 
    ; trialtitle.horizontal.bg.displaytime = 
    ; trialtitle.horizontal.front.offset = 
    ; trialtitle.horizontal.front.anim = 
    ; trialtitle.horizontal.front.scale = 
    ; trialtitle.horizontal.front.spr = 
    ; trialtitle.horizontal.front.displaytime = 

    ; UPCOMINGSTEP -------------------------------------------------------------
    ; UPCOMINGSTEP options can be specified for both vertical and horizontal layouts simultaneously.
    ; UPCOMINGSTEP VERTICAL ----------------------------------------------------
    upcomingstep.vertical.text.offset = 0,0
    upcomingstep.vertical.text.font = 2,0,1, 200, 200, 200
    ; upcomingstep.vertical.text.scale = 
    ; upcomingstep.vertical.bg.offset = 
    ; upcomingstep.vertical.bg.anim = 
    ; upcomingstep.vertical.bg.spr = 
    ; upcomingstep.vertical.bg.scale = 
    ; upcomingstep.vertical.bg.facing =
    ; upcomingstep.vertical.bg.displaytime = 
    upcomingstep.vertical.bg.palfx.color = 200
    ; upcomingstep.vertical.bg.palfx.invertall = 0
    ; upcomingstep.vertical.bg.palfx.sinadd = 0, 0, 0, 0
    upcomingstep.vertical.bg.palfx.mul = 200, 200, 200
    ; upcomingstep.vertical.bg.palfx.add = 0, 0, 0
    ; upcomingstep.vertical.glyphs.palfx.color = 256
    ; upcomingstep.vertical.glyphs.palfx.invertall = 0
    ; upcomingstep.vertical.glyphs.palfx.sinadd = 0, 0, 0, 0
    ; upcomingstep.vertical.glyphs.palfx.mul = 0, 0, 0
    ; upcomingstep.vertical.glyphs.palfx.add = 0, 0, 0
    ; UPCOMINGSTEP HORIZONTAL --------------------------------------------------
    ; upcomingstep.horizontal.bg.offset =
    ; upcomingstep.horizontal.bg.anim = 
    ; upcomingstep.horizontal.bg.spr =
    ; upcomingstep.horizontal.bg.scale = 
    ; upcomingstep.horizontal.bg.facing = 
    ; upcomingstep.horizontal.bg.displaytime = 
    upcomingstep.horizontal.bg.tail.offset = 0,-14
    ; upcomingstep.horizontal.bg.tail.anim = 
    upcomingstep.horizontal.bg.tail.spr = 402,0
    ; upcomingstep.horizontal.bg.tail.scale = 
    ; upcomingstep.horizontal.bg.tail.facing = 
    ; upcomingstep.horizontal.bg.tail.displaytime = 
    ; upcomingstep.horizontal.bg.head.offset = 
    ; upcomingstep.horizontal.bg.head.anim = 
    ; upcomingstep.horizontal.bg.head.spr = 
    ; upcomingstep.horizontal.bg.head.scale = 
    ; upcomingstep.horizontal.bg.head.facing = 
    ; upcomingstep.horizontal.bg.head.displaytime = 
    upcomingstep.horizontal.bg.palfx.color = 200
    ; upcomingstep.horizontal.bg.palfx.invertall = 
    ; upcomingstep.horizontal.bg.palfx.sinadd = 
    upcomingstep.horizontal.bg.palfx.mul = 200, 200, 200
    ; upcomingstep.horizontal.bg.palfx.add =
    upcomingstep.horizontal.glyphs.palfx.color = 200
    ; upcomingstep.horizontal.glyphs.palfx.invertall = 
    ; upcomingstep.horizontal.glyphs.palfx.sinadd =
    upcomingstep.horizontal.glyphs.palfx.mul = 200, 200, 200
    ; upcomingstep.horizontal.glyphs.palfx.add = 


    ; CURRENTSTEP --------------------------------------------------------------
    ; CURRENTSTEP options can be specified for both vertical and horizontal layouts simultaneously.
    ; CURRENTSTEP VERTICAL -----------------------------------------------------
    currentstep.vertical.text.offset = 0,0
    currentstep.vertical.text.font = 2,0,1
    ; currentstep.vertical.text.scale = 
    ; currentstep.vertical.text.font.height = 
    ; currentstep.vertical.bg.offset = 
    ; currentstep.vertical.bg.anim = 
    ; currentstep.vertical.bg.spr = 
    ; currentstep.vertical.bg.scale = 
    ; currentstep.vertical.bg.facing = 
    ; currentstep.vertical.bg.displaytime = 
    ; currentstep.vertical.bg.displaytime = 
    ; currentstep.vertical.bg.palfx.color = 
    ; currentstep.vertical.bg.palfx.invertall = 
    ; currentstep.vertical.bg.palfx.sinadd = 
    ; currentstep.vertical.bg.palfx.mul = 
    ; currentstep.vertical.bg.palfx.add = 
    ; currentstep.vertical.glyphs.palfx.color = 
    ; currentstep.vertical.glyphs.palfx.invertall = 
    ; currentstep.vertical.glyphs.palfx.sinadd = 
    ; currentstep.vertical.glyphs.palfx.mul = 
    ; currentstep.vertical.glyphs.palfx.add = 
    ; CURRENTSTEP HORIZONTAL ---------------------------------------------------
    ; currentstep.horizontal.bg.offset = 
    ; currentstep.horizontal.bg.anim = 
    ; currentstep.horizontal.bg.spr = 
    ; currentstep.horizontal.bg.scale = 
    ; currentstep.horizontal.bg.facing = 
    ; currentstep.horizontal.bg.displaytime = 
    currentstep.horizontal.bg.tail.offset = 0,-14
    ; currentstep.horizontal.bg.tail.anim = 
    currentstep.horizontal.bg.tail.spr = 402,0
    ; currentstep.horizontal.bg.tail.scale = 
    ; currentstep.horizontal.bg.tail.facing = 
    ; currentstep.horizontal.bg.tail.displaytime = 
    ; currentstep.horizontal.bg.head.offset = 
    ; currentstep.horizontal.bg.head.anim = 
    ; currentstep.horizontal.bg.head.spr = 
    ; currentstep.horizontal.bg.head.scale = 
    ; currentstep.horizontal.bg.head.facing = 
    ; currentstep.horizontal.bg.head.displaytime = 
    currentstep.horizontal.bg.palfx.color = 200
    ; currentstep.horizontal.bg.palfx.invertall = 
    ; currentstep.horizontal.bg.palfx.sinadd = 
    currentstep.horizontal.bg.palfx.mul = 255, 255, 50
    ; currentstep.horizontal.bg.palfx.add = 
    ; currentstep.horizontal.glyphs.palfx.color = 
    ; currentstep.horizontal.glyphs.palfx.invertall = 
    ; currentstep.horizontal.glyphs.palfx.sinadd = 
    ; currentstep.horizontal.glyphs.palfx.mul = 
    ; currentstep.horizontal.glyphs.palfx.add = 

    ; COMPLETEDSTEP -------------------------------------------------------------
    ; COMPLETEDSTEP options can be specified for both vertical and horizontal layouts simultaneously.
    ; COMPLETEDSTEP VERTICAL ----------------------------------------------------
    completedstep.vertical.text.offset = 0,0
    completedstep.vertical.text.font = 2,0,1, 100, 100, 100
    ; completedstep.vertical.text.scale = 
    ; completedstep.vertical.text.font.height = 
    ; completedstep.vertical.bg.offset = 
    ; completedstep.vertical.bg.anim = 
    ; completedstep.vertical.bg.spr = 
    ; completedstep.vertical.bg.scale = 
    ; completedstep.vertical.bg.facing =
    ; completedstep.vertical.bg.displaytime = 
    ; completedstep.vertical.bg.palfx.color = 
    ; completedstep.vertical.bg.palfx.invertall = 
    ; completedstep.vertical.bg.palfx.sinadd = 
    ; completedstep.vertical.bg.palfx.mul = 
    ; completedstep.vertical.bg.palfx.add = 
    completedstep.vertical.glyphs.palfx.color = 0
    ; completedstep.vertical.glyphs.palfx.invertall = 
    ; completedstep.vertical.glyphs.palfx.sinadd = 
    ; completedstep.vertical.glyphs.palfx.mul = 
    ; completedstep.vertical.glyphs.palfx.add = 
    ; COMPLETEDSTEP HORIZONTAL  --------------------------------------------------
    ; completedstep.horizontal.bg.offset =
    ; completedstep.horizontal.bg.anim = 
    ; completedstep.horizontal.bg.spr = 
    ; completedstep.horizontal.bg.scale = 
    ; completedstep.horizontal.bg.facing = 
    ; completedstep.horizontal.bg.displaytime = 
    completedstep.horizontal.bg.tail.offset = 0,-14
    ; completedstep.horizontal.bg.tail.anim = 
    completedstep.horizontal.bg.tail.spr = 402,0
    ; completedstep.horizontal.bg.tail.scale =
    ; completedstep.horizontal.bg.tail.facing = 
    ; completedstep.horizontal.bg.tail.displaytime = 
    ; completedstep.horizontal.bg.head.offset = 
    ; completedstep.horizontal.bg.head.anim = 
    ; completedstep.horizontal.bg.head.spr = 
    ; completedstep.horizontal.bg.head.scale = 
    ; completedstep.horizontal.bg.head.facing = 
    ; completedstep.horizontal.bg.head.displaytime = 
    completedstep.horizontal.bg.palfx.color = 0
    ; completedstep.horizontal.bg.palfx.invertall = 
    ; completedstep.horizontal.bg.palfx.sinadd = 
    completedstep.horizontal.bg.palfx.mul = 100, 100, 100
    ; completedstep.horizontal.bg.palfx.add = 
    completedstep.horizontal.glyphs.palfx.color = 0
    ; completedstep.horizontal.glyphs.palfx.invertall = 
    ; completedstep.horizontal.glyphs.palfx.sinadd =
    completedstep.horizontal.glyphs.palfx.mul = 100, 100, 100
    ; completedstep.horizontal.glyphs.palfx.add = 

    ; GLYPHS -------------------------------------------------------------------
    ; GLYPHS options can be specified for both vertical and horizontal layouts simultaneously.
    ; glyphs.<layout>.offset: x,y offset from current trialstep position
    ; glyphs.<layout>.scale: x,y scale for glyphs
    ; glyphs.<layout>.spacing: x,y spacing from one glyph element to another on the same trialstep
    ; glyphs.vertical.align: alignment for glyphs (vertical layout only)
    ; glyphs.vertical.scalewithtext: true or false; scales glyphs according to font height - ignores scale parameter when set to true.
    ; GLYPHS VERTICAL ----------------------------------------------------------
    glyphs.vertical.offset = 244,3
    glyphs.vertical.scale = 0.3125,0.3125
    glyphs.vertical.spacing = 0,0
    glyphs.vertical.align = -1
    glyphs.vertical.scalewithtext = false
    ; GLYPHS HORIZONTAL --------------------------------------------------------
    glyphs.horizontal.offset = 0,-3
    glyphs.horizontal.scale = 0.4, 0.4
    glyphs.horizontal.spacing = 0,0

    ; TRIAL BACKGROUND ---------------------------------------------------------
    ; BG options can be specified for both vertical and horizontal layouts simultaneously.
    ; BG VERTICAL --------------------------------------------------------------
    ; bg.vertical.layerno = 
    ; bg.vertical.offset = 
    ; bg.vertical.anim = 
    ; bg.vertical.scale = 
    ; bg.vertical.spr = 
    ; BG HORIZONTAL ------------------------------------------------------------
    ; bg.horizontal.layerno = 
    ; bg.horizontal.offset = 
    ; bg.horizontal.anim = 
    ; bg.horizontal.scale = 
    ; bg.horizontal.spr = 

    ; TRIALS COUNTER AND TIMERS ------------------------------------------------
    ; trialcounter shows the current trial number
    ; totaltrialtimer shows the total time for the trial. It is erased if the pause menu is used to skip or rewind.
    ; currenttrialtimer shows the time spent on the current trial attempt.
    ; --------------------------------------------------------------------------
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

    ; TRIAL SUCCESS BANNER -----------------------------------------------------
    ; --------------------------------------------------------------------------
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

    ; TRIALS ALL CLEAR BANNER --------------------------------------------------
    ; --------------------------------------------------------------------------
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

    [Trials Info]
    ; If not overridden, values used for [Menu Info] are shared with this group.
    ; Trials specific parameters:
    menu.valuename.trialslist = ""
    menu.valuename.trialdvancement.autoadvance = "Auto-Advance"
    menu.valuename.trialadvancement.repeat = "Repeat"
    menu.valuename.trialresetonsuccess.yes = "Yes"
    menu.valuename.trialresetonsuccess.no = "No"
    menu.valuename.trialslayout.vertical = "Vertical"
    menu.valuename.trialslayout.horizontal = "Horizontal"

    ; https://github.com/ikemen-engine/Ikemen-GO/wiki/Screenpack-features#submenus
    ; If custom menu is not declared, following menu is loaded by default:
    ; menu.itemname.back = "Continue"
    ; menu.itemname.nexttrial = "Next Trial"
    ; menu.itemname.previoustrial = "Previous Trial"
    ; menu.itemname.menutrials = "Trials Menu"
    ; menu.itemname.menutrials.trialslist = "Trials List"
    ; menu.itemname.menutrials.trialadvancement = "Trials Advancement"
    ; menu.itemname.menutrials.trialresetonsuccess = "Reset to Center on Success"
    ; menu.itemname.menutrials.trialslayout = "Trials Layout"
    ; menu.itemname.menutrials.back = "Back"
    ; menu.itemname.menuinput = "Button Config"
    ; menu.itemname.menuinput.keyboard = "Key Config"
    ; menu.itemname.menuinput.gamepad = "Joystick Config"
    ; menu.itemname.menuinput.empty = ""
    ; menu.itemname.menuinput.inputdefault = "Default"
    ; menu.itemname.menuinput.back = "Back"
    ; menu.itemname.commandlist = "Command List"
    ; menu.itemname.characterchange = "Character Change"
    ; menu.itemname.exit = "Exit"

    [TrialsBgDef]
    spr 			= ""
    bgclearcolor 	= 0, 0, 0
    ```
</details>

## General Trials Mode Options

### trialsresetonsuccess 
> trialsresetonsuccess = *resetbool* (string) <br>
> Specifies whether a fade animation and a reset to center stage is triggered when a trial is completed successfully. Valid options are 'true' or 'false' (default: false).

When set to `true`, triggers the `fadeout` animation, resets character positions after each trial success (except the final one)., then triggers the `fadein` animation. Can be changed in the pause menu.

```ini
trialsresetonsuccess = true
```

### trialslayout
> trialslayout = *layout* (string) <br>
> Specifies trials layout, valid values for *layout* are 'vertical' or 'horizontal` (default: vertical).

This field affects scrolling logic (vertical or line returns conforming to a window parameter defined later) and the manner in which the trials are displayed. More information on the attributes of vertical and horizontal trial layouts can be found below in the section covering trialstep options.

```ini
trialslayout = vertical
```

### selscreenpalfx
selscreenpalfx affects the Trials Select Screen. Specifying values here will apply the specified palFX characteristics to character portraits for characters WITHOUT a trials definition file. Valid subfields of selscreenpalfx are as follows:

> selscreenpalfx.color = *color* (int) <br>
> This affects the color level of the palette (applied before invertall, add and mul) - if value is 0, the palette will be greyscale; if value is 256, there is no change in palette; values in between will have an intermediate effect (default: 256, range 0 to 256).

> selscreenpalfx.invertall = *inv* (int)<br>
> If non-zero, then the colors in the palette will be inverted (applied before effects of add and mul), creating a "film negative" effect (default: 0, range 0 to 256).

> selscreenpalfx.sinadd = *ampl_r, ampl_g, ampl_b, period* (int, int, int, int)<br>
> Creates an additional sine-wave palette addition effect (period specifies the period of the sine wave in game ticks, and the amplitude parameters control the amplitude of the sine wave for the respective components) (default: 0,0,0, range 0 to 256).

> selscreenpalfx.add = *add_r, add_g, add_b* (int, int, int)<br>
> See *mul* explanation below.

> selscreenpalfx.mul = *mul_r, mul_g, mul_b* (int, int, int)<br>
> Each add component is added to the appropriate component of the palette, and the result is multiplied by the appropriate mul component divided by 256 (default: 256,256,256, range 0 to 256).

```ini
selscreenpalfx.color = 0
selscreenpalfx.invertall = 0
selscreenpalfx.sinadd = 0, 0, 0, 0
selscreenpalfx.mul = 100, 100, 100
selscreenpalfx.add = 0, 0, 0
```

### fadein and fadeout
The `fadein` and `fadeout` parameters set the fade when the characters are being repositioned to center stage; therefore, `fadein` and `fadeout` parameters are only used when `trialsresetonsuccess` is set to `true`. These parameters are consistent with all `fadein` and `fadeout` implementations.

> fadein.time = *duration* (int)<br>
> *duration* is the length of time (measured in ticks) to fade the screen in, at the start of the scene. Note that fadein.time does not affect the ending time of the scene.

> fadein.col = *r, g, b* (int, int, int)<br>
> This parameter is paired with fadein.time. *r, g, b* represents the R,G and B values of the starting fade color. Valid values for duration are from 0 (no fade) to the value of end.time. Valid values for the *r, g, b* triplet are 0,0,0 (fade from black) and 255,255,255 (fade from white) only. Other fade colors are currently not supported. If omitted, duration defaults to 40 and *r,g,b* to 0,0,0 (fade from black).

>fadein.anim = *animno* (int)<br>
> Optionally specify an animation for the fade, instead of a color fade as specified by *fadein.col*.

> fadeout.time = *duration* (int)<br>
> Similar to the fadein parameters, except this fades the scene out.

> fadeout.col = *r, g, b* (int, int, int) <br>
> Similar to the fadein parameters, except this fades the scene out.

>fadeout.anim = *animno* (int)<br>
> Similar to the fadein parameters, except this fades the scene out.

```ini
fadein.time = 40
fadein.col = {0, 0, 0}
fadein.anim = -1
fadeout.time = 40
fadeout.col = {0, 0, 0}
fadeout.anim = -1
```

## trialtitle Options

Trial title options can be separately specified for vertical and horizontal layouts. Options between vertical and horizontal layouts are identical.

```ini
; TRIALTITLE VERTICAL
trialtitle.vertical.pos = 140,140
trialtitle.vertical.text.offset = 0,-17
trialtitle.vertical.text.font = 2,0,1, 255, 200, 100
trialtitle.vertical.text.text = "Trial: %s"
trialtitle.vertical.text.scale = 1, 1
; trialtitle.vertical.text.font.height =
trialtitle.vertical.bg.offset = 0, 0
trialtitle.vertical.bg.spr = 120, 0
trialtitle.vertical.bg.anim = -1
trialtitle.vertical.bg.scale = 1, 1
trialtitle.vertical.bg.facing = 1
; trialtitle.vertical.bg.displaytime = 
trialtitle.vertical.front.offset = 0, 0
trialtitle.vertical.front.spr = -1
trialtitle.vertical.front.anim = 1220
trialtitle.vertical.front.scale = 1, 1
trialtitle.vertical.front.facing = 1
; trialtitle.vertical.front.displaytime = 

; TRIALTITLE HORIZONTAL
trialtitle.horizontal.pos = 
trialtitle.horizontal.text.offset = 
trialtitle.horizontal.text.font = 
; trialtitle.horizontal.text.text = "Trial: %s"
trialtitle.horizontal.text.scale = 
trialtitle.horizontal.text.font.height =
trialtitle.horizontal.bg.offset = 
trialtitle.horizontal.bg.anim = 
trialtitle.horizontal.bg.scale = 
trialtitle.horizontal.bg.spr = 
trialtitle.horizontal.bg.displaytime = 
trialtitle.horizontal.front.offset = 
trialtitle.horizontal.front.anim = 
trialtitle.horizontal.front.scale = 
trialtitle.horizontal.front.spr = 
trialtitle.horizontal.front.displaytime = 
```

### trialtitle.*(layout)*.pos
> trialtitle.*(layout)*.pos = *pos_x, pos_y* (int, int) <br>
> Places origin for trial title elements. *pos_x* and *pos_y* are referefenced from the top left corner of the window.

### trialtitle.*(layout)*.text Options
> trialtitle.*(layout)*.text.offset = *offset_x, offset_y* (int, int) <br>
> trialtitle.*(layout)*.text.font = *font_no, bank, align, r, g, b* (int, int, int, int, int, int)<br>
> trialtitle.*(layout)*.text.text = "Trial: %s"
> trialtitle.*(layout)*.text.scale = *scale_x, scale_y* (int, int) <br>
> trialtitle.*(layout)*.text.font.height = *font_height* (int)<br>

Trial title text options support specifying an offset, a font, a text string to replace the trial name (should it not be provided in the trials definition file), a scale for the font, and a font height. Notably, the `*.text.text` option allows the user to specify a default trial title string in case the trials definition file does not include a trial name.

### trialtitle.*(layout)*.bg Options
> trialtitle.*(layout)*.bg.offset = *offset_x, offset_y* (int, int) <br>
> trialtitle.*(layout)*.bg.anim = *anim_no* (int)<br>
> trialtitle.*(layout)*.bg.spr = *spr_no* (int) <br>
> trialtitle.*(layout)*.bg.scale = *scale_x, scale_y* (int, int) <br>
> trialtitle.*(layout)*.bg.facing = *facing* (int) <br>
> trialtitle.*(layout)*.bg.displaytime = *time* (int)<br>

Trial title background options support all of the usual background options - offsets, animation, sprite, scaling, facing, and displaytime.

### trialtitle.*(layout)*.front Options
> trialtitle.*(layout)*.front.offset = *offset_x, offset_y* (int, int) <br>
> trialtitle.*(layout)*.front.anim = *anim_no* (int)<br>
> trialtitle.*(layout)*.front.spr = *spr_no* (int) <br>
> trialtitle.*(layout)*.front.scale = *scale_x, scale_y* (int, int) <br>
> trialtitle.*(layout)*.front.facing = *facing* (int) <br>
> trialtitle.*(layout)*.front.displaytime = *time* (int)<br>

Trial title front background options support all of the usual background options - offsets, animation, sprite, scaling, and displaytime. Front elements are displayed in front of the background elements.

## trialsteps Options
These options are set universally for all trialsteps. They are set for both vertical and horizontal layouts, and affect placement, spacing, and scrolling of all trial steps as described in the next section.

```ini
; TRIALSTEPS VERTICAL 
trialsteps.vertical.pos = 140,150
trialsteps.vertical.spacing = 0,25
trialsteps.vertical.window = 100,175, 1180,550
; TRIALSTEPS HORIZONTAL 
trialsteps.horizontal.pos = 140,175
trialsteps.horizontal.spacing = 1,40
trialsteps.horizontal.window = 100,175, 1180,550
trialsteps.horizontal.padding = 10
```

### trialsteps.(layout).pos
> trialsteps.vertical.pos = *pos_x, pos_y* (int, int) <br>
> trialsteps.horizontal.pos = *pos_x, pos_y* (int, int) <br>
> Specifies the origin from which all trial streps are drawn. *pos_x* and *pos_y* are referefenced from the top left corner of the window.

### trialsteps.(layout).spacing
> trialsteps.vertical.spacing = *space_x, space_y* (int, int) <br>
> trialsteps.horizontal.spacing = *space_x, space_y* (int, int) <br>
> Specifies the spacing between trial steps. 

For vertical layouts, *space_y* is the vertical spacing between trial steps (setting a non-zero *space_x* will result in a staircase, not recommended). For horizontal layouts, *space_x* is the spacing between the steps horizontally, while *space_y* is the spacing between rows of steps.

### trialsteps.(layout).window
> trialsteps.vertical.pos = *x1, y1, x2, y2* (int, int, int, int) <br>
> trialsteps.horizontal.pos = *x1, y1, x2, y2* (int, int, int, int) <br>
> Specifies a window in which trial steps can be drawn, reference from top left corner of the window.

This display window will be used to create automated scrolling or line returns, depending on the trial layout of choice. For vertical layouts, based the size of each trial step is based on *pos_y*. If the number of steps times *pos_y* exceeds the extent of the window, the scrolling logic will be enabled. For horizontal layouts, the width of each step (tail and head elements, glyphs width, padding, etc.) is accumulated until the value would exceed the extent of the window, at which point a new row is created.

### trialsteps.horizontal.padding
> trialsteps.horizontal.padding = *pad* (int) <br>
> This value is used in horizontal layouts to create padding between the glyphs for the trial step and the edges of the background elements.

Used in `horizontal` layouts only. Sets the padding between glyphs and edges of the background element along the x (horizontal) axis. Can be set to a negative value without resulting in glitches depending on the type of tail and head background element used.

## upcomingstep, currentstep, and completedstep Options

Text elements, various background elements, and palfx modifications for those background elements can be specified on a per-step type basis (whether the step is an upcoming step, a current step, or a completed step), and all of those can be defined individually for both vertical and horizontal trial layouts.

```ini
; UPCOMINGSTEP, CURRENTSTEP, COMPLETEDSTEP OPTIONS
; (steptype) = upcomingstep, currentstep, or completedstep
; (layout) = vertical or horizontal
(steptype).vertical.text.offset = 
(steptype).vertical.text.font = 
(steptype).vertical.text.scale = 
(steptype).(layout).bg.offset =
(steptype).(layout).bg.anim = 
(steptype).(layout).bg.spr =
(steptype).(layout).bg.scale = 
(steptype).(layout).bg.facing = 
(steptype).(layout).bg.displaytime = 
(steptype).horizontal.bg.tail.offset = 
(steptype).horizontal.bg.tail.anim = 
(steptype).horizontal.bg.tail.spr = 
(steptype).horizontal.bg.tail.scale = 
(steptype).horizontal.bg.tail.facing = 
(steptype).horizontal.bg.tail.displaytime = 
(steptype).horizontal.bg.head.offset = 
(steptype).horizontal.bg.head.anim = 
(steptype).horizontal.bg.head.spr = 
(steptype).horizontal.bg.head.scale = 
(steptype).horizontal.bg.head.facing = 
(steptype).horizontal.bg.head.displaytime = 
(steptype).(layout).bg.palfx.color = 
(steptype).(layout).bg.palfx.invertall = 
(steptype).(layout).bg.palfx.sinadd = 
(steptype).(layout).bg.palfx.mul = 
(steptype).(layout).bg.palfx.add =
(steptype).(layout).glyphs.palfx.color = 
(steptype).(layout).glyphs.palfx.invertall = 
(steptype).(layout).glyphs.palfx.sinadd =
(steptype).(layout).glyphs.palfx.mul =
(steptype).(layout).glyphs.palfx.add = 
```
