# 🎛️ Driving it from the game console

The overlay needs a window. **These don't.**

Everything here travels the same way the mod does: you type into XCOM's own
developer console, the mod scribbles one line into `Launch.log`, and the desktop
app reads it off disk a moment later. Nothing in that round trip has an opinion
about your display mode — which makes the console the answer for anyone playing
in **exclusive fullscreen**, where the game paints over the overlay and there is
nothing to be done about it.

It is also just quicker, if you are the sort of person who already has the
console open.

---

## Contents

- [Turning the console on](#turning-the-console-on)
- [The only command you have to remember](#the-only-command-you-have-to-remember)
- [⚠️ Nothing answers you back](#-nothing-answers-you-back)
- [Transport: the six that just do a thing](#transport-the-six-that-just-do-a-thing)
- [Listing: what have I actually got](#listing-what-have-i-actually-got)
- [The dial: playing off one pack](#the-dial-playing-off-one-pack)
- [Settings: `XiPodSet` and `XiPodConfig`](#settings-xipodset-and-xipodconfig)
- [Presets](#presets)
- [When nothing happens](#when-nothing-happens)

---

## Turning the console on

XCOM 2 keeps its developer console switched off until you ask for it.

1. Add **`-allowconsole`** to the game's launch options — the same place
   `-forcelogflush` goes. Steam: right-click XCOM 2 → Properties → Launch
   Options. A mod launcher: its own arguments box.
2. In game, open it with **`~`**, **`'`** or **`\`** depending on your keyboard.
3. Type `XiPod` and press enter.

> 🧯 If step 3 prints nothing, the mod isn't loaded — none of these commands
> exist without it. That is a Workshop subscription problem, not a console one.

---

## The only command you have to remember

```
XiPod
```

That prints the lot: every command, what it does, and one example each.
`XiPodHelp` is the same thing under the name people actually type.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_v3_console.jpg" alt="XCOM's console open over the main menu, printing the XiPod command listing in three blocks with explanatory paragraphs underneath" width="760">
</p>

<p align="center"><em>What <code>XiPod</code> prints. Three blocks — the ones that just do a thing, the ones that list, and the ones that change a setting — then the paragraph that matters most: nothing comes back, and the desktop app has to be running for any of it to land.</em></p>

The rest of this page is that listing with the reasoning attached.

---

## ⚠️ Nothing answers you back

This is the one thing worth understanding before you start, because it explains
every confusing moment you will have.

The commands split into two kinds, and they are not the same shape:

| | What it does |
|---|---|
| **Commands that act** | Write one line into XCOM's log and stop. The desktop app tails the log and does the work. |
| **Commands that ask** | Print, then and there, out of the copy of your track list the game already holds. |

The acting half is **fire and forget**. The mod cannot see whether the desktop
app is even running, so it never pretends to confirm anything — and if the app
*isn't* running, you type, nothing happens, and the console has no way to tell
you. There is no line coming back.

That is also where a **rejected value** goes. Type `XiPodSet fx bitcrush banana`
and the refusal is written into the app's **Comms Log** tab, not into the game.
`XiPodOptions` exists so that being refused is the unusual case rather than the
normal one.

---

## Transport: the six that just do a thing

| Command | What it does |
|---|---|
| `XiPodPlay` | Resume the broadcast. |
| `XiPodPause` | Kill the transmitter. Fades out rather than cutting. |
| `XiPodNext` | Skip it. We won't be offended. |
| `XiPodPrev` | Back one. We'll pretend that didn't happen. |
| `XiPodRescan` | Re-read the music folders, without restarting anything. |
| `XiPodRelease` | Stop overriding, back to the programme. |

`XiPodRelease` is the console's version of the overlay's little override
indicator: if you've forced one track or one station and want the schedule back,
that's the button. It's sent unconditionally — the app knows whether anything is
actually holding, and stands down nothing if not.

The first four reach exactly what your global hotkeys reach
(`Ctrl+Alt+P` play/pause, `Ctrl+Alt+N` next, `Ctrl+Alt+B` previous) —
same commands on the bus, arriving by a different road.

---

## Listing: what have I actually got

Two commands, one letter apart, answering **two different questions**. This
catches everybody once.

| Command | The question it answers |
|---|---|
| `XiPodStates` | **SCREENS.** What is my music filed under? |
| `XiPodStations` | **PACKS.** Which add-on did each track come from? |

```
XiPodStates
```

```
--- ON THE DECK: 428 tracks ---

  state_avenger   (96)
  state_geoscape  (88)
  state_mission_combat   (140)
  ...
```

Then pull one apart:

```
XiPodTracks avenger
```

The filter is a **substring and case doesn't matter**, so `avenger` finds
`state_avenger` and you never have to know the `state_` prefix is there. Each
row prints an id on the left and the track name on the right, and:

```
XiPodTrack 42
```

...plays the one with that id.

> 📜 **The console holds about a thousand lines, so a big library printed whole
> would bury the command you just typed.** `XiPodTracks` with no filter refuses
> above **200 tracks** and tells you to narrow it. That is not a bug and there is
> no flag to override it.

---

## The dial: playing off one pack

`XiPodStations` has three forms and is the only command here that both prints
*and* acts.

```
XiPodStations                     the dial: every pack, numbered, with track counts
XiPodStations 3                   what's on number 3
XiPodStations Play 3              play something off number 3, at random
```

```
--- ON THE DIAL: 4 stations ---

  1. Wilderness Radio   (60)
  2. GTA Hip Hop Radio Stations (XIPOD)   (212)
  3. The Sundown Frequency 89.3   (48)
  4. Roy Hollis   (12)

96 tracks are on no pack -- your own
folders. XiPodStates and XiPodTracks reach those.
```

**Use the number.** Names work — `XiPodStations Play Wilderness Radio` is fine — but
XCOM's console splits your line on spaces before the mod ever sees it, so a pack
called *GTA Hip Hop Radio Stations (XIPOD)* arrives as six separate arguments and
gets stitched back together on the other side. It handles up to eight words and
it works whether or not your console honours quotes, but the number never needs
quoting and never gets misread.

Two more things worth knowing:

- **Station names match exactly** — unlike `XiPodTracks`, there is no substring
  matching here. Deliberate: two packs with "Radio" in the name, one of them
  silently chosen, and a track playing off the wrong one with nothing coming back
  to say which, is the one failure this command can't afford.
- **Your own music folders are not a station.** They're the "on no pack" line at
  the bottom of the listing. `XiPodStates` and `XiPodTracks` reach those.

`XiPodStations Play` is the same thing the overlay's station list does, without
the overlay.

---

## Settings: `XiPodSet` and `XiPodConfig`

Two commands cover the overlay's entire control surface, because the group and
the key travel as **arguments** rather than as spelling. `XiPodSet fx bitcrush 8`
and `XiPodSet toggle avenger off` are the same command reaching two different
halves of the app.

```
XiPodOptions
```

...prints every group, key and legal value in full. Here is what it says today:

### `XiPodSet <group> <key> <value>` — per-screen

| Group | Keys | Values |
|---|---|---|
| `master_volume` | `master` | `0.0` to `1.0` |
| `state_volume` | `shell_menu` `avenger` `geoscape` `battle` `squadselect` `victory` `defeat` | `0` to `100` |
| `toggle` | same seven | `on` / `off` |
| `radio` | `shell_menu` `avenger` `geoscape` `battle` `squadselect` | `on` / `off` |
| `reverb` | same five | `on` / `off` |
| `radio_fx` | same five | `on` / `off` |
| `fx_enabled` | same five | `on` / `off` — the screen's whole effects chain. Off is the music exactly as recorded, and it leaves every slider where you left it |
| `loop` | those five plus `explore` `combat` | `on` / `off` |
| `random_start` | those five plus `explore` `combat` | `on` / `off` |
| `preset` | `shell_menu` `avenger` `geoscape` `battle` `squadselect` | a preset name, one per screen |
| `fx` | `radiohighpass` `radiolowpass` `reverbroomsize` `reverbwet` `bassboost` `chorusdepth` `chorusrate` `bitcrush` `echodelay` `echomix` `distortion` `mp3crush` `gsm` `convolution` | a whole number — the app clamps it and says so |

> 🎚️ **`radio` and `radio_fx` are one word apart and are two different
> settings.** `radio` is the *source* switch for that screen; `radio_fx` is the
> lo-fi radio *filter*. Getting them the wrong way round is the single easiest
> mistake on this page.

### `XiPodConfig <option> <value>` — the app's own

Thirteen options, and the list is a rule rather than a hand-written table: it is
**every setting whose value is a number or a switch**.

| Switches (`on` / `off`) | Numbers |
|---|---|
| `auto_close_with_game` · `debug_log_flush` · `overlay_edge_tab` · `override_switch_back` · `radio_switch_sfx` · `retune_cover` · `shuffle` · `show_all_stations` · `vinyl_bed` | `crossfade_ms` · `default_volume` · `ui_scale` · `vinyl_bed_volume` |

```
XiPodConfig crossfade_ms 2500
```

**Folders, the game path and the hotkeys are deliberately missing**, and that is
a security decision rather than an oversight. `Launch.log` is a *shared* file —
every mod you have installed writes to it — so a line reading
`XIPOD: CONFIG game_exe C:\anything.exe` would be some other mod choosing what
this app launches. Repointing your music folder is the same argument one step
quieter. Those live in the app, where there is a file picker and you can see what
landed.

---

## Presets

```
XiPodPresetSave Dusty AM
XiPodPresetDelete Dusty AM
```

**The rest of the line is the name, spaces and all** — up to five words.
`XiPodPresetSave Dusty AM` is one preset called *Dusty AM*, not two arguments.

Save copies the sound of the screen you are currently on into a preset with that
name. Delete forgets one of yours; the presets that ship with the app can't be
deleted and the app will say so in the comms log.

There are no numbered slots any more. Name them whatever you like, have as many
as you want.

---

## When nothing happens

**"No track list here."** The game reads your track list **once, when it
launches**, and cannot be made to re-read it. Start the desktop app *first*, then
XCOM. Either the app has never run, or it wrote the list after this session of
XCOM had already started.

**"No stations on this list."** Same cause, or you genuinely have no add-on packs
— only your own music folders. Both look identical from inside the game, so the
message says both. `XiPodStates` and `XiPodTracks` reach your music either way.

**You typed something and nothing happened at all.** The most likely answer is
that the desktop app isn't running. Check the app's **Comms Log** tab: every line
the app reads off the wire lands there, and so does every refusal.

**A value was refused.** Also the comms log. The mod deliberately validates
nothing except how many arguments you gave it — the tables that own the
vocabulary live in the app, on the other side of a boundary nothing compiles, and
a stale copy inside a help command is worse than no help at all.

---

> 🕰️ **`OpenXiPod`** also exists and will turn up in the console's completion. It
> opens the old in-game screen this project retired in favour of the overlay. It
> still works; nothing here needs it.
