# 🎛️ Driving it from the game console

**Change the music by typing into XCOM, without alt-tabbing and without the overlay.** This page is for you if you play in **exclusive fullscreen**, where the overlay can't draw at all — or if you just like having a console open.

Here's the shape of it: you type into XCOM's console, the mod writes one line into the game's log file, and the app reads that line off disk a moment later. None of that cares what display mode you're in.

---

## Contents

- [Turning the console on](#turning-the-console-on)
- [The only command you have to remember](#the-only-command-you-have-to-remember)
- [⚠️ Nothing answers you back](#-nothing-answers-you-back)
- [Play, pause, skip: the six that just do a thing](#play-pause-skip-the-six-that-just-do-a-thing)
- [Listing: what have I actually got](#listing-what-have-i-actually-got)
- [The dial: playing off one pack](#the-dial-playing-off-one-pack)
- [Settings: `XiPodSet` and `XiPodConfig`](#settings-xipodset-and-xipodconfig)
- [Presets](#presets)
- [When nothing happens](#when-nothing-happens)

---

## Turning the console on

The console is a box you can type commands into while the game is running. XCOM 2 keeps it switched off until you ask for it.

1. Add **`-allowconsole`** to the game's launch options — the same box `-forcelogflush` goes in. In Steam: right-click XCOM 2 → Properties → Launch Options. In a mod launcher: its own box of launch settings.
2. Start the game, and open the console with **`~`**, **`'`** or **`\`** — whichever your keyboard has.
3. Type `XiPod` and press enter.

> 🧯 If step 3 prints nothing, the mod isn't loaded — none of these commands exist without it. That's a Workshop subscription problem, not a console one.

---

## The only command you have to remember

```
XiPod
```

That prints the lot: every command, what it does, and one example each. `XiPodHelp` is the same thing under the name people actually type.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_v3_console.jpg" alt="XCOM's console open over the main menu, printing the XiPod command listing in three blocks with explanatory paragraphs underneath" width="760">
</p>

<p align="center"><em>What <code>XiPod</code> prints. Three blocks — the ones that just do a thing, the ones that list, and the ones that change a setting — then the paragraph that matters most: nothing comes back, and the desktop app has to be running for any of it to land.</em></p>

The rest of this page is that list with the reasoning attached.

---

## ⚠️ Nothing answers you back

**Read this before you start.** It explains every confusing moment you're going to have.

The commands come in two kinds, and they don't work the same way:

| | What it does |
|---|---|
| **Commands that do something** | Write one line into XCOM's log and stop. The desktop app is watching the log, and does the work. |
| **Commands that ask something** | Print an answer there and then, out of the track list the game already has a copy of. |

The first kind is **send it and hope**. The mod can't see whether the desktop app is even running, so it never pretends to confirm anything — and if the app *isn't* running, you type, nothing happens, and the console has no way to tell you. Nothing comes back.

**That's also where a rejected value goes.** Type `XiPodSet fx bitcrush banana` and the refusal is written into the app's **Comms Log** tab, not into the game. `XiPodOptions` exists so that being refused is the unusual case rather than the normal one.

---

## Play, pause, skip: the six that just do a thing

| Command | What it does |
|---|---|
| `XiPodPlay` | Resume the broadcast. |
| `XiPodPause` | Kill the transmitter. Fades out rather than cutting. |
| `XiPodNext` | Skip it. We won't be offended. |
| `XiPodPrev` | Back one. We'll pretend that didn't happen. |
| `XiPodRescan` | Re-read the music folders, without restarting anything. |
| `XiPodRelease` | Stop forcing a track, back to what the app would have played. |

`XiPodRelease` is the console's version of the little OVERRIDE flag on the overlay: if you've pinned one track or one station and want the app choosing again, that's the button. It's sent whether or not anything is pinned — the app knows, and does nothing if there's nothing to release.

The first four do exactly what your keyboard shortcuts do (`Ctrl+Alt+P` play/pause, `Ctrl+Alt+N` next, `Ctrl+Alt+B` previous), just arriving by a different road.

---

## Listing: what have I actually got

Two commands, one letter apart, answering **two different questions**. This catches everybody once.

| Command | The question it answers |
|---|---|
| `XiPodStates` | **WHERE IT PLAYS.** What is my music filed under? |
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

You only need **part of the name, and capital letters don't matter**, so `avenger` finds `state_avenger` and you never have to know the `state_` bit is there. Each row prints a number on the left and the track name on the right. Then:

```
XiPodTrack 42
```

...plays the one with that number.

> 📜 **The console only holds about a thousand lines, so a big library printed whole would bury the command you just typed.** `XiPodTracks` with nothing after it refuses above **200 tracks** and tells you to narrow it down. That's not a bug, and there's no way to override it.

---

## The dial: playing off one pack

`XiPodStations` has three forms, and it's the only command here that both prints *and* does something.

```
XiPodStations                     every pack, numbered, with track counts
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

**Use the number.** Names work — `XiPodStations Play Wilderness Radio` is fine — but XCOM's console chops your line up at every space before the mod ever sees it, so a pack called *GTA Hip Hop Radio Stations (XIPOD)* arrives as six separate pieces and has to be stitched back together on the other side. It handles up to eight words and it works whether or not your console honours quote marks, but the number never needs quoting and never gets misread.

Two more things worth knowing:

- **Station names have to match exactly** — unlike `XiPodTracks`, part of the name won't do. That's deliberate: two packs with "Radio" in the name, one of them silently chosen, and a track playing off the wrong one with nothing coming back to say which, is the one failure this command can't afford.
- **Your own music folders are not a station.** They're the "on no pack" line at the bottom of the list. `XiPodStates` and `XiPodTracks` reach those.

`XiPodStations Play` is the same thing the overlay's station list does, without the overlay.

---

## Settings: `XiPodSet` and `XiPodConfig`

Two commands cover the overlay's entire set of controls. You say which group and which setting **in the words after the command**, rather than needing a different command for each. So `XiPodSet fx bitcrush 8` and `XiPodSet toggle avenger off` are the same command reaching two different halves of the app.

Type this first:

```
XiPodOptions
```

...and it prints every group, setting and legal value in full. Here's what it says today.

### `XiPodSet <group> <key> <value>` — one part of the game at a time

| Group | Keys | Values |
|---|---|---|
| `master_volume` | `master` | `0.0` to `1.0` |
| `state_volume` | `shell_menu` `avenger` `geoscape` `battle` `squadselect` `victory` `defeat` | `0` to `100` |
| `toggle` | same seven | `on` / `off` |
| `radio` | `shell_menu` `avenger` `geoscape` `battle` `squadselect` | `on` / `off` |
| `reverb` | same five | `on` / `off` |
| `radio_fx` | same five | `on` / `off` |
| `fx_enabled` | same five | `on` / `off` — all of that one's effects at once. Off is the music exactly as recorded, and it leaves every slider where you left it |
| `loop` | those five plus `explore` `combat` | `on` / `off` |
| `random_start` | those five plus `explore` `combat` | `on` / `off` |
| `preset` | `shell_menu` `avenger` `geoscape` `battle` `squadselect` | a preset name, one each |
| `fx` | `radiohighpass` `radiolowpass` `reverbroomsize` `reverbwet` `bassboost` `chorusdepth` `chorusrate` `bitcrush` `echodelay` `echomix` `distortion` `mp3crush` `gsm` `convolution` | a whole number — if it's out of range the app pulls it back in and says so |

> 🎚️ **`radio` and `radio_fx` are one word apart and are two different settings.** `radio` decides *where the music comes from*; `radio_fx` is the crackly-radio *sound*. Getting them the wrong way round is the single easiest mistake on this page.

### `XiPodConfig <option> <value>` — the app's own

Eleven options, and there's a rule behind the list rather than someone's hand-picked choice: it's **every setting whose value is a number or an on/off switch**.

| Switches (`on` / `off`) | Numbers |
|---|---|
| `auto_close_with_game` · `debug_log_flush` · `overlay_edge_tab` · `override_switch_back` · `radio_switch_sfx` · `retune_cover` · `shuffle` · `show_all_stations` | `crossfade_ms` · `default_volume` · `ui_scale` |

```
XiPodConfig crossfade_ms 2500
```

**Folders, the game path and the keyboard shortcuts are deliberately missing**, and that's a safety decision rather than an oversight. `Launch.log` is a *shared* file — every mod you have installed writes to it — so a line reading `XIPOD: CONFIG game_exe C:\anything.exe` would be some other mod choosing what this app launches. Repointing your music folder is the same argument one step quieter. Those live in the app, where there's a file picker and you can see what landed.

---

## Presets

A preset is one saved sound, under a name you choose.

```
XiPodPresetSave Dusty AM
XiPodPresetDelete Dusty AM
```

**The rest of the line is the name, spaces and all** — up to five words. `XiPodPresetSave Dusty AM` is one preset called *Dusty AM*, not two separate words.

**Save** copies the sound of wherever you are in the game right now into a preset with that name. **Delete** forgets one of yours. The presets that ship with the app can't be deleted, and the app says so in the comms log.

There are no numbered slots any more. Name them whatever you like, have as many as you want.

---

## When nothing happens

**"No track list here."** The game reads your track list **once, when it launches**, and can't be made to read it again. Start the desktop app *first*, then XCOM. Either the app has never run, or it wrote the list after this session of XCOM had already started.

**"No stations on this list."** Same cause — or you genuinely have no add-on packs, only your own music folders. Both look identical from inside the game, so the message says both. `XiPodStates` and `XiPodTracks` reach your music either way.

**You typed something and nothing happened at all.** The most likely answer is that the desktop app isn't running. Check the app's **Comms Log** tab: every line the app receives lands there, and so does every refusal.

**A value was refused.** Also the comms log. The mod deliberately checks nothing except how many words you gave it. The lists of what's legal live in the app, on the other side of a gap where nothing gets checked automatically — and a help command holding an out-of-date copy of those lists is worse than no help at all.

---

> 🕰️ **`OpenXiPod`** also exists and will turn up when the console suggests commands. It opens the old in-game page this project retired in favour of the overlay. It still works; nothing here needs it.
