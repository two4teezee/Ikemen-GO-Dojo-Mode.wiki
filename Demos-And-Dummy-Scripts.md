The Dojo can drive a character from a script of inputs, which are included in the trials or tutorials definition file.
This is especially useful to demonstrate trials or tutorials to the player, but it can also be used to drive a complex set of inputs for the dummy.
The same notation powers three features:

- **Demos** (`demoscript`) - the CPU performs a trial or lesson for the player, from the pause menu's **Watch Demo**.
- **Dummy scripts** (`dummyscript`) - the dummy performs a routine the [simple dummy options](Writing-Trials-And-Lessons.md#dummy-behaviour) can't express, such as mixups, specials, throws or pressure strings.
- **Demonstrations-only tutorials** - a whole tutorial mode the player watches rather than plays.

Importantly, you don't have to write scripts by hand: the Dojo can **record** both demos and dummy scripts in the Trials or Tutorials modes when recording is enabled in `config.ini`.

## Contents
- [Contents](#contents)
- [Input Scripts](#input-scripts)
  - [Dummy Script Options](#dummy-script-options)
- [Watch Demo](#watch-demo)
- [Recording a Demo](#recording-a-demo)
- [Recording a Dummy Script](#recording-a-dummy-script)
- [Demonstrations Only](#demonstrations-only)

## Input Scripts

`demoscript` and `dummyscript` use the same notation: a comma-separated list of `frames:inputs`.

```ini
demoscript = 6:D, 3:D+F, 3:F+x, 40:_    ; quarter circle forward + x, then wait
dummyscript = 50:_, 1:x, 50:_, 6:D, 1:D+a, 6:D
```

> Each entry holds a set of inputs for a number of frames.
>> *frames*:*inputs*, *frames*:*inputs*, ... (string)<br>
>
> - **Frames** is how long the inputs are held. Leave it off (`D+F`) for a single frame.
> - **Inputs** are the directions `U`, `D`, `F`, `B` and the buttons `a`, `b`, `c`, `x`, `y`, `z`, `s`, `d`, `w`, joined with `+`. `_` means nothing held.
> - **Case matters.** Directions are uppercase and buttons are lowercase, so `D` is down and `d` is the d button.
> - **`F` and `B`** are relative to the way the character faces, exactly as in a command. For a `dummyscript`, that is the way the **dummy** faces.
> - **Limits.** A script can be at most 3600 frames (one minute).
> - A script that can't be read is reported in the console when the file loads (naming the bad token), and ignored.

The scripted inputs go through the character's command buffer like real button presses.
A motion written out frame by frame therefore comes out as the special.
Allow a frame or two more than the command's minimum, the same slack a player needs.

> [!TIP]
> To get a feel for the timings, record a take (see below) and read the line it prints. It's often quicker to record and then trim than to write from scratch.

### Dummy Script Options

`dummyscript` is set per trial or lesson, alongside `dummyscriptloop` and `dummyscriptdelay`.
See [Dummy Behaviour](Writing-Trials-And-Lessons.md#dummyscript) for the full reference; in short:

- While a dummy script plays, `dummymode`, `dummybuttonjam` and the distance keeping of `dummypos` are off. `guardmode` still works.
- `dummyscriptloop = true` starts the script over each time it ends, after `dummyscriptdelay` frames. With `dummypos` set to `close`, `medium` or `far`, the dummy walks back to that distance during the script's idle frames.
- A reset (the reset key, or Reset on Success) starts the script over from the top.

## Watch Demo

Any trial or lesson with a `demoscript` offers **Watch Demo** in the pause menu (unless a [Speedrun](Pause-Menu-Options.md#speedrun) is running).

- Watch Demo restarts the entry, switches the player's controller off, and plays `demoscript` under a **DEMO** banner.
- The steps light up as the CPU performs them, but nothing is recorded: a demo never earns a clear.
- When the script ends and the character is back in neutral (standing idle with control), or the player presses the menu's done or cancel key, the controller comes back on and the attempt restarts for the player.
- If the dummy has a `dummyscript`, it starts on the same frame as the demo, so the two always line up.

With [`demoafter`](Writing-Trials-And-Lessons.md#demoscript-and-demoafter) set, a prompt points the player at Watch Demo after that many failures.
The banner and the prompt are styled with the [`demo` and `demoprompt`](dojo.def-Options.md#demonstration-elements) blocks of `dojo.def`.

## Recording a Demo

Writing a demo by hand is fiddly, so the Dojo can record one for you, in any mode:

1. Set [`RecordDemo = true`](Configuration.md#recorddemo) in `config.ini`. **Record Demo** and **Record Dummy** appear in the pause menu.
2. Pick **Record Demo** and perform the trial or lesson. Recording starts with your first input, so you don't need to time the pause, and the press that closed the menu isn't included. A **REC** banner shows while you record.
3. The take ends by itself on a clear, or pause to end it early.
4. The console prints a ready-made line, which is also written to `save/dojo_demo.txt`:

```ini
demoscript = 3:D, 2:D+F, 2:F+x, 1:_
```

Paste it into the entry in your definition file.

> [!IMPORTANT]
> Set `RecordDemo` back to `false` before you ship.

## Recording a Dummy Script

**Record Dummy** records a `dummyscript` the same way:

- For the take, your controller drives the **dummy**. A second controller, if one is connected, drives P1.
- The dummy's own settings (`dummymode`, button jam, distance keeping) and its existing script are off while you record. Its `guardmode` stays.
- Pause to end the take. The controllers are handed back, and the attempt restarts with the dummy's settings in place.
- `F` and `B` are recorded relative to the way the dummy faces, which is how a dummy script plays them back.
- The console prints a `dummyscript = ...` line, also written to `save/dojo_demo.txt`.

## Demonstrations Only

A tutorial can be turned into a walkthrough the player **watches** rather than plays. This suits a game whose tutorial is meant to show off its systems, or a character guide that is a showcase of a character's tools.

| `config.ini` key | Effect |
|---|---|
| [`GameTutorialDemonstrationsOnly = true`](Configuration.md#gametutorialdemonstrationsonly) | The Game Tutorial only shows lessons. |
| [`CharacterGuidesDemonstrationsOnly = true`](Configuration.md#characterguidesdemonstrationsonly) | Character Guides only shows lessons. |
| Both `true` | The Combined Tutorial is demonstrations-only as well. It mixes both kinds of lesson, so it only follows suit when both are on. |

Trials is never affected.

In a demonstrations-only mode:

- Each lesson shows its instruction pages, then plays its `demoscript` on a loop under the DEMO banner. The player's controller stays off.
- On the pages, the menu's done key turns the page and the cancel key goes back one.
- During the demo, any button (`a` `b` `c` `x` `y` `z` `d` `w`) moves on to the next lesson. After the last lesson it opens the lesson list. The press never reaches the character playing the demo: P1's character stays cut off until the button is let go.
- The prompt under the demo is styled with [`demoonlyprompt`](dojo.def-Options.md#demonstration-elements) in `dojo.def`; `demoonlyprompt.text.last` replaces the usual text on the last lesson.
- **Progress.** In the Game Tutorial, moving on from a lesson's demo marks that lesson cleared (with no best time, since nothing was played). Character Guides record nothing.
- [Gating](Configuration.md#gating) is off, so every lesson is open. Speedrun, Watch Demo and the record rows are left out of the pause menu. Restart, Next / Previous and the lesson list still work.
- **Every lesson needs a `demoscript`.** A lesson without one, or with one that can't be read, is left out of the list, and the console names it.

> [!NOTE]
> The demo's character is cut off from P1's controller, so the "next" press is read through a spare controller that has no character on it.
> This needs `Players` set to 3 or more in Ikemen GO's `save/config.ini` (the default is 4).

The old single `TutorialDemonstrationsOnly` key from earlier Dojo builds is still read, for either key left out.
