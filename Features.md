# 🎛️ Everything this thing does

The full tour. Just want it working? [Home](Home) is four steps and you're done — this page is for everyone who wants to know what all the other buttons are for.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_main_menu.png" alt="The whole window: title bar across the top, a fixed left rail of controls, and the tabbed settings panel filling the rest — here showing the Local Files tab" width="720">
</p>

<p align="center"><em>Two halves and they never move. The <strong>left rail</strong> is the transport and the switches you reach for mid-game. The <strong>tabbed panel</strong> is everything else. Nothing here opens a second window.</em></p>

- [Adding your music](#-adding-your-music)
- [Radio Mode](#-radio-mode) ← **the good bit**
- [The window](#-the-window)
- [Did it find my music? — the Local Files tab](#-did-it-find-my-music)
- [Effects](#-effects)
- [The in-game overlay](#-the-in-game-overlay)
- [Music addons](#-music-addons)
- [Driving it without the window](#-driving-it-without-the-window)
- [Staying up to date](#-staying-up-to-date)

---

## 📂 Adding your music

Files. In folders. That's the whole mechanism — no clever bit hiding underneath.

| Folder | Plays during |
|--------|--------------|
| `STATE_SHELL_MENU/` | Main menu |
| `STATE_AVENGER/` | Wandering the ship |
| `STATE_GEOSCAPE/` | Hologlobe, watching the world get worse in real time |
| `STATE_SQUADSELECT/` | Deciding who dies today |
| `STATE_MISSION_EXPLORE/` | Sneaking around, nobody's noticed you yet |
| `STATE_MISSION_COMBAT/` | Everyone's noticed you |
| `STATE_VICTORY/` | Post-mission swagger |
| `STATE_DEFEAT/` | Post-mission "well, that could've gone better" |
| `STATE_RESISTANCE_RADIO/` | The station pool — random-start, Avenger only. **The fun one.** |

Takes `.mp3`, `.ogg`, `.wav`, `.flac`, `.m4a`, `.opus`, `.wma`. **No converting, no renaming, no ffmpeg, no `.upk` file the size of a small moon.**

**Six of those nine have a `_LOOP` twin** (`STATE_AVENGER_LOOP/` and so on) for a track you want repeating rather than shuffling: shell menu, Avenger, Geoscape, squad select, explore and combat. Victory and Defeat don't — they're stingers, they play once and stop, and there's nothing there to loop. Resistance Radio is the pool Radio Mode draws from and has no twin either.

> 🕳️ **Leave a folder empty and we get out of the way.** MMS or the game's own music takes that screen back over. Silence, where it happens, is a decision, not a bug we haven't caught yet.

> ### 📁 Only these folders play on their own — and only at the top level
>
> Drop four tracks straight into `STATE_MISSION_COMBAT/` and all four play. Put one in `STATE_MISSION_COMBAT/` and three in `STATE_MISSION_COMBAT/heavy/`, and **only the one plays.** The other three aren't hidden or broken; nothing is looking in that subfolder.
>
> **The app now tells you when that has happened**, once per scan, in the comms log:
>
> ```
> Music nothing will ever reach — 2 folder(s): STATE_MISSION_COMBAT/heavy, chosen.
> Only the STATE_ folders play on their own, and only at the top level. Move the
> tracks into one of those, or point a station at the folder in
> xipod_settings.json and call it whatever you like.
> ```
>
> Two ways out, both perfectly good: **move the tracks up a level**, or **write a station that points at your subfolder** and call it whatever you like — that's [the format clock](The-format-clock), and it's how you'd get a "heavy combat" station in the first place.
>
> Folders the app already knows about are never mentioned: the `STATE_` folders themselves, anything a station in your settings points at, an installed pack, and any folder you've handed to a DJ. Empty folders are ignored too — a warning you learn to scroll past is worth less than no warning.

> ### 🎯 Fill the Avenger folders first. Think twice about the combat ones.
>
> **The strategy layer is where this design is at its best** — shell menu, Avenger, Geoscape, squad select, victory, defeat. Unambiguous screens you sit on for minutes. It just works.
>
> **Combat and explore work too, but you may get results you didn't ask for.** A firefight isn't a screen change, and the explore/combat switch isn't even ours — it's read out of **MMS's own log lines**, after the fact, off a disk. Late, doubled, or fired for a concealment break that came to nothing.
>
> So for the two tactical folders, we honestly suggest **leaving them empty and using [MMS music packs](https://steamcommunity.com/sharedfiles/filedetails/?id=757398474) instead.** MMS is required anyway, it's already the thing deciding when combat starts, and it doesn't have to tell us via a log file. [The reasoning in full](How-it-works#-where-this-works-well-and-where-it-doesnt).

Full breakdown in `music_readme.md`, in your music folder.

---

## 📻 Radio Mode

**If you only try one thing on this page, make it this one.**

Hit **Radio Mode** and the Avenger tunes into a station, with one twist that changes everything: **every track drops you in at a random point.** Nothing starts at the top, ever. It stops feeling like a playlist doing laps and starts feeling like a broadcast that's been running the whole time, whether you were in the room or not.

### 🍔 The thirty-second pitch

Go find a **GTA radio station rip**. Long, unbroken, full of DJ banter and fake adverts. Drop it into `STATE_RESISTANCE_RADIO/`, flip Radio Mode on.

Now every trip back to the Avenger lands you somewhere new — mid-song, mid-ad-break, mid-rant about an energy drink that is absolutely, definitely not a real brand. It's ridiculous. It's the best thing on this list.

> 🎚️ **Long files earn their keep here.** A 30–60 minute mix gives the random-start trick plenty of room to breathe. Short tracks still work, but the "always mid-broadcast" magic wants big, continuous audio to play with.

### Avenger only — and that's on purpose

Radio Mode lives **on the Avenger and nowhere else.**

Long-form radio is downtime noise. It's perfect for pottering around the ship. It is actively bad everywhere else — on the main menu it's fighting the game's own music for airtime, and a DJ cracking wise mid-firefight kills the tension stone dead.

### Radio Source

Three buttons decide what the Avenger actually pulls from:

| Button | What plays |
|---|---|
| **Radio Only** | `STATE_RESISTANCE_RADIO/` *(falls back to `STATE_AVENGER/` if that's empty)* |
| **Avenger Only** | Your normal Avenger tracks, just with random start points now |
| **Mix Both** | Both folders, trading off between them |

**Avenger Only is the sleeper hit** — it hands your existing library the "tuned in halfway through" treatment without needing a radio folder at all.

> ⚖️ **Mix Both splits evenly, whatever the file counts are.** Share it out by file count instead and two hour-long station rips would bury your Avenger tracks almost entirely — so file counts don't come into it, and it keeps trading off instead of camping on one folder for six tracks straight.

### Small print

- **Off by default**, but it remembers itself — the switch and your Source pick survive between sessions.
- **It overrides `STATE_AVENGER_LOOP/`** and Loop Track while it's running. A station that replays one track forever isn't much of a station. Switch it off and your loop comes straight back.
- **You get five minutes of a station, then it re-tunes.** An hour-long rip is never loaded whole — that would cost a few hundred MB and a long, silent wait before the first note. So Radio Mode takes a five-minute slice, plays it, and then tunes somewhere else entirely: new track, new random landing, new sweep across the band. That's a station, not a track running to its end, and it's the behaviour you want out of one. Nothing to configure; the five minutes is fixed. *(With Radio Mode off, the same five-minute windows are used to stream a long file without the wait — but there the next window is the same file carrying on, so an hour-long track plays right through.)*
- Your per-state **Radio Source checkboxes in Effects stay untouched** by this button — they're a separate dial.

### 🔀 Changing stations

No menu to dig through. **Dip in and out of the Geoscape** — exactly like the original Resistance Radio worked. Every round trip reshuffles and drops you somewhere fresh.

Prefer buttons? There are three other ways in, and none of them needs the desktop window: the [in-game overlay](#-the-in-game-overlay), the [global hotkeys](#-driving-it-without-the-window), and `XiPodNext` / `XiPodPrev` / `XiPodPlay` / `XiPodPause` on XCOM's own console.

---

## 🎚️ The window

One window now. It used to be six buttons opening four separate windows, with a setup wizard in front of all of them on a first run — that's gone, and everything it held is a tab down the right-hand side that's always open.

### Starting up

A small panel comes up first saying **"Hold on a moment, just loading stuff up..."**, and stays there until the app is ready.

That isn't decoration. The app used to sit doing nothing visible for the first few seconds — not frozen, just busy, with nothing on screen to say so. Click at it during that and Windows would offer to close the program that isn't responding, which is an alarming thing to be told by a music player.

Measured the way Windows measures it, by poking the app every 20 milliseconds to see whether it answers: **before, up to 6.2 seconds of not answering; after, 0.93 seconds.** Windows starts calling a program dead at about five. It takes just as long to start as it always did — it just isn't rude about it any more.

### The title bar

It draws its own, so it doesn't look like a stray Windows dialog. Left to right: the wordmark **ANARCHYME (XIPOD)**, the version, a red line saying **"Settings incomplete, app won't work"** when something's missing, then four buttons — **?**, **↻**, minimise, maximise, close. Drag it, snap it, resize it from any edge — it behaves like a normal window because it tells Windows which pixel is which.

| Button | Does |
|---|---|
| **?** | Opens this manual. It ships **inside the app** and opens in whatever browser you already have, so it works with the network unplugged. Nothing is downloaded and no browser engine is bundled — it's the pages you're reading now, rendered to HTML at build time. |
| **↻** | Check for an update, from anywhere in the app. [Below](#-staying-up-to-date). |

That red line deliberately doesn't say *what's* wrong. The Options tab says that, by colouring the offending box.

### Down the left

- **The `-forcelogflush` readout**, checked on every launch. Green means you're covered. Red means your music is about to talk over the next cinematic — and there's a **Fix it** button sitting right there for exactly that.
- **▶ Launch Game** — starts XCOM. On XCOM's own exe it slips in `-forcelogflush` for you.
- **Get Mod Launcher** — opens the Alternative Mod Launcher's releases page. It's the better way to run a modded XCOM 2, because it keeps its own argument list, so the flag gets set once and stays set.
- **Radio Mode** and its Radio Source row — [the good bit](#-radio-mode).
- **Tuning FX** — a short sweep across the band whenever a track starts part-way in rather than at its beginning. Landing mid-track is what tuning across a band sounds like, so that's what it marks. A track starting at 0:00 gets nothing. Click to switch it off.
- **Transport** — play/pause, next/previous, master volume.
- **State toggles** — flip us on or off, per screen. Switch one off and MMS hands that screen's music straight back to the game. *(The toggle itself takes effect immediately; silencing the game's own music waits for the next launch, because XCOM reads its config once at startup and refuses to be told otherwise mid-session.)*
- **App behaviour** — close-with-XCOM, shuffle your local library, and **Interface size**, a slider from **80% to 125%**. The app ships at 80% deliberately: it's a music player, not a cockpit. Restart to apply, and the label says so rather than hiding it in a tooltip.

  > Both ends of that slider are measured rather than guessed — 125% is where the Effects tab starts pushing controls out of reach, and 80% is the smallest the overlay stays readable at. Hand-editing `ui_scale` in `xipod_config.json` past either end is folded back inside a wider safety clamp, so you can go further, you just can't break the window doing it.

- **Music Folder** — opens your music folder in Explorer. That's the whole feature.

### The tabs

**Eight of them**, in this order:

| Tab | What's on it |
|---|---|
| **Options** | Paths, and nothing else. Bad ones go red, good ones go green, right there in the box |
| **Local Files** | Everything the scan found, folder by folder — [the "did my drag-and-drop work?" tab](#-did-it-find-my-music) |
| **Effects** | [Below](#-effects) |
| **Addons** | [Music packs](#-music-addons) |
| **Stations** | [Your own dial — a name, your music, a screen, and a DJ if you want one](Stations) |
| **Updater** | [Below](#-staying-up-to-date) |
| **Comms Log** | Where JAX and SILO bicker about what's queued |
| **Test Bench** | [Below](#the-test-bench) |

The panel opens on **Options**, so a broken setup is the first thing you see.

> 🔎 **"Find my paths"** is the old wizard's whole job as a button. Set your Game Launcher / AML, press it, and it works out the rest — Workshop folder, game config folder, ModBuddy output. It never overwrites a path you set yourself.

It tucks into the **system tray** while you're playing. **Close XCOM and the music cuts out immediately**, then it lingers briefly in case you're relaunching through a mod launcher, and shuts itself down once that's gone too. Don't want that? Untick **Close me when XCOM closes**.

### The Test Bench

A tab that plays the game for you. Every button on it writes a real `XIPOD:` line into a fake log, and the app reads that line exactly the way it reads XCOM's — same matchers, same bus, same director, same playback. If it works here it works in the game.

Press **Arm test mode** and the tab goes red, the app stops listening to XCOM and starts listening to the fake file. Every other control on the page is dead until you do — a button that wrote nothing would be a button that lied.

Nine cards, top to bottom:

| Card | What's on it |
|---|---|
| **Arm** | **Arm test mode** / **Disarm**, a banner saying which file is being read, a live readout of the current screen, track and transition, and **Release the hold** for when a cinematic hold is stuck on |
| **Transitions** | **From** and **To** dropdowns over every screen the app knows, **Run**, and **Bounce** — back and forth ×2, ×4 or ×8, for shaking out a crossfade |
| **Screens** | One button per screen and per `_LOOP` folder, plus the tactical marker |
| **What the game and MMS write** | The native lines — engine startup, map loads, MMS's own explore/combat/ambience chatter, a Kismet concealment break — plus **Write 8 lines of noise**, for checking nothing matches when nothing should |
| **Specific missions** | A handful of named plots and a named boss, for the [mission and enemy qualifiers](The-format-clock#-scoring-the-battlefield) |
| **Cinematics** | Mod cinematic on and off, a film starting and finishing, a film nobody has heard of, and **a whole film in one read** — the case `-forcelogflush` exists to prevent |
| **Cues** | One button per cue the mod can send: a soldier bleeding out, stabilised, down, unconscious, critical; a Chosen or Ruler arriving; last soldier standing; squad wipe; a kill; enemies sighted; area clear |
| **Console verbs** | Every verb the game console can put on the wire, one button each — then **Verbs that take a value**, where `SET`, `CONFIG` and `STATION` get a row with dropdowns for the group, the key and the value, so a legal line is picked rather than typed |
| **Scenarios** | Whole sessions, replayed line by line at 1×, 5×, 10×, 25× or 50×, with a **Stop** and a progress count |

Under **Scenarios** sits **Replay a real session** — genuine captured `Launch.log`s. Those live in `helpers/test_logs/` and aren't bundled into the exe, so in a release build that half is empty and says so. It's a from-source thing.

It's always visible and always starts disarmed. Nothing is hidden behind a config key — while it's disarmed it writes nothing at all, so there's nothing to hide it from.

> 🧯 **Useful when nothing is playing and you can't tell whose fault it is.** Arm it, press a screen button, and you've split the question in two: music here means the app is fine and the game isn't reaching it.

---

## 📋 Did it find my music?

That is the entire question the **Local Files** tab answers, and it answers it by listing what the library actually holds — folder by folder, with a count on each and every track named underneath. A total sits at the top: *"30 tracks across 15 folders."*

You drag files into a folder. You have no idea whether the app noticed. This is where you look.

**It draws what the engine loaded, not what's on your disk.** That distinction is the whole value of the tab. A page that went and re-scanned your folders for itself would happily show you a file the player never actually picked up — and that disagreement is precisely the failure you came here to find. If a track is listed here, it is in the library. If it isn't, it isn't, whatever Explorer says.

Folders show under their plain-English names rather than their `STATE_` spelling — *Main Menu Music*, *Avenger Music Loop*, *Victory Sting*. Rename one in the `xipod_settings.json` beside your music and it's that name here too, because both are reading the same file. Fold a folder open to read the tracks in it.

**Tracks from a pack are named as such.** Inside a folder, your own files sit under **Yours** and each pack's under that pack's own name, each with its own count. Two kinds and not three, and the rule is what decides it: a heading is earned by a kind of track you can do something *different* with. Your own files you can move. A pack's files you switch off on the [Addons](#-music-addons) tab. There is no third kind.

Folders you haven't put anything in yet don't get a card each — they're named on one line at the bottom, *"Nothing in these yet: …"*, which is a list you can read rather than fifteen empty boxes you have to scroll past.

> 🔎 **The one-line diagnosis.** Music missing from a screen? Open this tab.
>
> **Not listed** → the app never saw the files. Check the music folder on **Options**, check the tracks are at the top level of a `STATE_` folder rather than in a subfolder of one, then rescan — **Refresh** on the [Addons](#-music-addons) tab does one, so does `XiPodRescan` on the game console, and so does restarting.
>
> **Listed but silent** → the files are fine and the fault is downstream: that screen's toggle, its volume, or the game never telling the app which screen you're on.

---

## 🎛 Effects

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_effects.png" alt="The Effects tab: seven sub-tabs across the top, then What-plays and How-it-sounds boxes above ten groups of sliders" width="720">
</p>

<p align="center"><em>Shell Menu's page. Every control you can see belongs to this one screen — the Avenger's page is the same shape with its own numbers, and the two can sound nothing alike.</em></p>

**Seven sub-tabs: one per screen** — Shell Menu, Avenger, Geoscape, Battle, Squad Select — then **Presets** and **Extras**.

That is new. There used to be a Per-State tab and a Global FX Sliders tab, and the sliders on the second one only did anything when a screen's sound was set to Custom — so you could set the Avenger to Clean, drag every slider, and hear nothing change. Nothing said so.

### A screen's tab

Everything about one screen, on one page. Nothing on it belongs to a different screen, and nothing on it can be inert.

**And you hear it.** Move a slider for the screen you're listening to and the playing track morphs into the new sound about half a second after you let it settle — mid-note, no restart, no waiting for the next track.

| | |
|---|---|
| **What plays on the {screen}** | Play my music here · Volume · Radio Source · Loop Track · Random Start |
| **How it sounds here** | **Apply effects** toggle, **Sound:** dropdown, a line saying what that sound is, and **Save as…** |
| The effects | Ten groups, fourteen sliders between them — [the rack](#the-rack) |

**Geoscape, Squad Select and Shell Menu also get "No music here? Use my Avenger music instead."** It only does anything if that screen's own folder is empty — drop one track in and it plays that instead, straight away. Volume and sound stay the screen's own.

**Battle also carries the two mission phases and the two stingers**, because that is where they belong: Explore and Combat are the two halves of one screen, and Victory and Defeat are its two cues.

### Presets

A preset is one saved sound. Pick one on any screen's tab to drop it on that screen; move any slider and the name changes to **Custom**, because it is no longer that preset. Move it back and the name comes back.

To hear music clean with no effects applied, untick **Apply effects** at the top right of that screen's tab. It leaves every slider exactly where you left it — it's a bypass, not a reset.

| Sound | |
|---|---|
| **Avenger Main** | The ship's radio, dialled in by ear — warm, crunchy, in a big stone room (it even brings its own: `roomtype: knightshall` rides in the preset). What the Avenger wears out of the box |
| **Custom** | Your own values, not matching anything with a name |

**Save as… names one, and there is no limit.** There used to be three slots called "User Preset 1/2/3", which told you nothing about what they sounded like and could not be sent to anybody.

The **Presets** tab lists them all and has three buttons: **Add one…** opens a preset file somebody sent you, **Send this one…** saves the highlighted preset as a file you can send, and **Delete this one** forgets one of your own. The presets that came with the app can be sent but not deleted.

### The rack

Fourteen sliders, and they're all in plain English now — you shouldn't need a mixing desk to work out what a control does.

| Sliders | What they do |
|---|---|
| **Tinny** · **Muffled** | The radio-in-a-tin-can pair — a highpass and a lowpass, in Hz |
| **Room size** · **Room amount** | How big the space is, and how much of it you hear |
| **Bass boost** | Up to 12 dB of it |
| **Wobble** · **Wobble speed** | Chorus, depth and rate |
| **Crunch** | Bit depth, 16 down to 4. 16 is off |
| **Bad signal** | MP3, encoded until it hurts. 0 to 9, higher is worse |
| **Echo gap** · **Echo amount** | Delay in ms, and how much comes back |
| **Fuzzy** | Drive, up to 30 dB |
| **Phone call** | The GSM codec. On or off, nothing in between |
| **Real room** | See below |

**Every one of them belongs to the screen whose tab it is on**, so the Avenger and the Geoscape can sound completely different.

Two of the groups have a tick box above them — **Make it sound like a radio** and **Play it in a room**. The sliders under those do nothing until the box is ticked, and the tooltips say so, because that used to be the one thing you could only find out by choosing a preset that happened to have it on.

### Real room

**Fuzzy**, **Crunch** and the rest are simulations. **Real room** is a convolution reverb — it puts the music in an actual measured space.

You supply the spaces. Drop impulse responses into an `impulses/` folder beside the app and they turn up in the **Which room** dropdown next to the slider, named from your own filenames — `irconv_cathedral.wav` reads as *Cathedral*. Takes `.wav`, `.aiff`, `.aif` and `.flac`. **No files, no rooms:** none ship with the app, and until you put one there the slider does nothing.

The dropdown opens on **Off**, and Off means off — nothing is convolved with anything until you pick a room yourself. Pick one per screen; go back to Off whenever you like. If a room you picked later disappears out of the folder, that screen goes dry and the comms log says which file went missing, rather than quietly swapping you into a room you never chose.

### Extras

The last sub-tab, and the only one that isn't about a single screen. Three things live on it, and they apply everywhere.

**Track changes** — how one record becomes the next, on every screen change and every skip. Three styles, pick one:

| | |
|---|---|
| **Hard Cut** | No blend at all. The old track stops, the new one starts |
| **Crossfade** | The old fades down as the new fades up. What every version before this one did |
| **Sweep** | A DJ segue — the old track filtered up and away on a rising echo while the new one comes up underneath. **The one it ships with** |

There is no separate length for these. They all run for whatever `crossfade_ms` says, which is [one of the console-reachable settings](Console-commands#settings-xipodset-and-xipodconfig) and is 2500 by default.

The other two things on Extras get a heading each below: [your own plugin](#your-own-plugin) and [vinyl crackle](#vinyl-crackle).

### Your own plugin

On the **Extras** tab. There's a VST3 slot at the very end of the chain, after the echo — the sliders above shape the sound before your plugin ever hears it. **Load VST…** points it at a file, **Clear** empties the slot.

> ⚠️ **A VST3 is a program, not a settings file** — loading one runs somebody else's code inside this app. Use plugins from their maker, and expect your antivirus to take more interest in this app once you do.

A plugin that won't load is skipped, the music carries on without it, and the comms log says what the plugin reported.

### Vinyl crackle

Also on **Extras**. A layer of record noise under everything, running continuously — it doesn't restart when a track or a screen changes. **Play the crackle under the music** switches it on; **Crackle level** sets how much. 100% is the level the sound pack shipped at; drop it if it's sitting over the music rather than under it.

---

## 📺 The in-game overlay

**The controls, over the game, without alt-tabbing.** A second window, drawn by *our* exe rather than by an in-game screen — so however badly it goes wrong, it cannot take XCOM down with it. That's the whole argument for it: crashes with this mod are basically non-existent, and an in-game panel is exactly how you'd lose that.

Three ways in: **Ctrl+Alt+R**, a **‹** tab a few pixels wide on the right edge of your screen, or **Show Overlay** in the tray menu. Don't want the edge tab? Switch it off and the other two still work.

> 🖥️ **Borderless windowed only.** In exclusive fullscreen the game covers it — no windowed app can draw over that mode. The app says so out loud in the comms log at startup rather than leaving you to work it out.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_v3_overlay.jpg" alt="The overlay open over XCOM's main menu: a strip across the top-right of the screen with the station list down its left side and the chosen station's tracks filling the rest" width="760">
</p>

<p align="center"><em>Over the shell menu, tuned to a station. The header knows both things worth knowing — <strong>which screen the game is on</strong> and <strong>what is playing right now</strong> — and the amber <strong>OVERRIDE</strong> flag says the track was your pick rather than the programme's.</em></p>

**Along the top**, left to right: the current screen and the current track, the four page buttons, transport (back / pause / forward), the **OVERRIDE** flag when one is up, and a close **✕**.

**Down the left** is the station list, with **«** **»** to step through it a station at a time. Below it sit two switches:

- **Show all stations** — off, the list is the stations worth *tuning to*: your packs, the Avenger and the radio pool. On, every `STATE_` folder joins them, combat music and all. Nobody tunes to Squad Select Music on purpose, which is why it takes a switch.
- **Switch back when the screen changes** — what happens after an override. See [below](#override--play-what-you-want-when-you-want).

**Filling the rest** is the chosen station's tracks, each with its length, each with **Play** and **Override** on hover.

**▶ Shuffle**, on the station's own header, tunes to that station and spins a random track off it — press it again to re-roll. It is deliberately **not** an override: it re-points the programme rather than holding a track against it, so there's nothing to hand back afterwards.

The bottom-right corner gives the **length** of what's playing. Not a progress clock, and not an oversight: Random Start begins a track part-way in, so a counter running up from zero would sit there disagreeing with the audio, and a control that lies about its own state is worse than one that says less.

Four pages:

| Page | What's on it |
|---|---|
| **Tracks** | The chosen station's track list |
| **Effects** | Volume, sound and effects for each of the game's screens |
| **Addons** | Your music packs — tick them on or off the dial |
| **Options** | The hotkey, the edge tab and the tuning sting |

**One thing isn't on that list: a DJ pack that isn't on a station yet.** A presenter with no records used to sit on the dial like any other station, and tuning to one announced them by name and then played the screen's own shuffle underneath — somebody else's music wearing their name. Put them on a station with something to play, over on [Stations](Stations), and they appear straight away.

> **This list is your packs and your `STATE_` folders.** Tuning to one plays it directly, over the top of whatever the screen was doing. It isn't the same dial as the stations you build on the **Stations** tab — where two of those share a screen, which one plays is set by **Default station** there, not from here.

**This is where the in-game Mod Config Menu's controls went.** The MCM is deleted — the listener and the whole bundled `ModConfigMenuAPI` are out of the mod — and everything it carried is on these four pages now.

**The `«` `»` buttons walk the dial properly now.** They used to get stuck: five presses from a cold start would land you on the same station five times, and fifteen of seventeen stations were simply unreachable, with nothing on screen suggesting the button had done anything. They step one station per press now, and they hold their place even when what's playing isn't a station at all.

### Override — play what you want, when you want

Hover any row on the Tracks page and two buttons appear. **Play** plays it now. **Override** plays it *instead*, and keeps playing it until you say otherwise — an **OVERRIDE** flag appears which you click to hand control back. The desktop window's screen line reads `Screen: … (your pick)` while it's up, so you're never wondering who chose the current track.

There's a switch for what happens next: **Switch back when the screen changes**. On, your pick plays until the game changes screen and then the programme takes over again. Off, it keeps playing.

The strip fades to about half opacity when your cursor leaves it and snaps straight back when it returns. Asymmetric on purpose — fading out is scenery, coming back is you wanting something.

---

## 📦 Music addons

Someone builds a music pack, you subscribe on the Workshop, **it just appears.** No mod launcher wrangling, no copying files by hand.

The tab lists everything you're subscribed to — author, genre tags, description, track count, and which screens the pack actually has music for — with a switch beside each one.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_addons.png" alt="The Addons tab: sort and genre dropdowns, Enable all and Disable all, then one folding row per pack with a tick box, a badge saying where it came from, and its track count" width="720">
</p>

<p align="center"><em>One row per pack, folded up. The badge on the right of the name is where it came from — grey <strong>Workshop Folder</strong> for the ordinary case, amber <strong>TEST</strong> for one out of your addon testing folder. The count at the bottom left is how many are switched on.</em></p>

> 🚚 **Nothing gets copied to your drive.** Tracks play straight out of the workshop folder Steam already put them in. Deliberate: a station-rip pack can run to gigabytes, and once its files are sitting in your own music folder there's no telling them apart from yours — meaning no way to switch the pack back **off** again.

- Sort by name, genre or track count; filter down to one genre.
- **Enable all / Disable all** for quickly A/B-testing a new pack.
- **There's no Save button.** Flick a switch and it's written and the library rescanned about half a second later — one write and one scan however many you flick, so "Enable all" doesn't cost you a scan per pack.
- **Refresh** goes and looks for packs that weren't there when the tab was built — a subscription you just made, a folder you just dropped in — and rescans the library so anything it finds actually plays. No restart, no reopening anything.
- **Your own music always wins a filename collision**, so a pack can never quietly shadow a track you put there yourself.

### 📮 A pack somebody sent you

The Workshop isn't the only way in any more. **Unzip a pack folder straight into your music library folder** and it's listed alongside the subscribed ones, with its own switch, exactly as though you'd subscribed to it.

For this to work the pack has to declare an `"id"` in its descriptor. A folder name isn't good enough: unzip it as *RadioPack (1)* because there was already one, or rename it to something readable, and a folder-name id would change under you — and a pack you'd switched *off* would come back on. A declared id travels with the pack.

**Every card says where its pack came from**, so three roots never leave you guessing: *Workshop Folder* in muted grey for the ordinary case, and *Music Library Folder* or **TEST** in amber for the two that didn't come from Steam and might need something doing about them.

### 📻 Hear what it's for

<a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3775888357">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_covers/mod_resistance_podcast.jpg" align="left" width="120" hspace="14">
</a>

**[Resistance Podcast](https://steamcommunity.com/sharedfiles/filedetails/?id=3775888357)** — two hosts talking about life under ADVENT.

Long-form chatter written for the Avenger, and the pack [Radio Mode](#-radio-mode) was built around. Switch Radio Mode on with it and you tune in mid-sentence rather than at the top of an episode, which is the entire effect in one subscribe.

[**Full collection of addons -->**](https://steamcommunity.com/workshop/filedetails/?id=3785517540)

<br clear="left">

More packs are linked from the [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3796844123).

### Making your own

**Make a Pack** (on this tab) opens the walkthrough: **[Making a music pack](Making-a-music-pack)**.

It's a manual job through the XCOM 2 SDK. The app doesn't stamp a project out for you in one click — doing that is flaky and fights the SDK at every turn. Easier to just not.

> ⚠️ Publishing a pack means uploading audio to Steam **under your own account**, so what's in it is on you. Your own music, or something explicitly licensed for redistribution. The guide leads with this for a reason.

Only want an album scoring your own campaign, nothing more? **You don't need a pack for that.** Just drop the files straight into your own `STATE_*` folders.

---

## ⌨️ Driving it without the window

Two ways to work it while the game has the screen — three, counting the [overlay](#-the-in-game-overlay).

### Global hotkeys

Registered with Windows at startup, so they arrive whatever the game is doing with the screen — exclusive fullscreen included, which is the one place the overlay cannot help you.

| Key | Does |
|---|---|
| **Ctrl+Alt+R** | Open the overlay |
| **Ctrl+Alt+P** | Play / pause |
| **Ctrl+Alt+N** | Next track |
| **Ctrl+Alt+B** | Previous track |

Media keys work too — write `MediaPlayPause`, `MediaNext` or `MediaPrev` — but they are deliberately **not** the default. Registering a media key takes it from the entire desktop, and the desktop includes every other player you own — press Next expecting one of those and you'll be skipping a track in here instead.

There's no UI to record a new binding, because the overlay is built never to take focus and so can never receive the keystroke you'd be typing at it. Edit `xipod_config.json` beside the exe. Leave one blank to not register it at all. If something else already owns a key, the comms log says so and names what still works.

### The game's own console

Eighteen commands. Type **`XiPod`** (or `XiPodHelp`) in XCOM's console and it prints the list, with an example beside each one that takes arguments.

| | |
|---|---|
| **Transport** | `XiPodPlay` `XiPodPause` `XiPodNext` `XiPodPrev` `XiPodTrack 42` |
| **Listing** | `XiPod` `XiPodHelp` `XiPodStates` `XiPodTracks` `XiPodStations` `XiPodOptions` |
| **Settings** | `XiPodSet` `XiPodConfig` `XiPodPresetSave <name>` `XiPodPresetDelete <name>` |
| **Other** | `XiPodRescan` re-reads the music folders · `XiPodRelease` stops overriding and hands you back to the programme · `OpenXiPod` opens the old in-game track browser the overlay replaced |

**`XiPodStations`** is the dial. On its own it prints your installed packs, numbered, with track counts. `XiPodStations 1` shows what's on one. `XiPodStations Play 1` plays something off it. Type the pack's name instead of the number if you'd rather — that works too. Its sibling `XiPodStates` files the same tracks by screen instead of by pack.

`XiPodSet` reaches eleven groups of settings — `fx`, `fx_enabled`, `loop`, `master_volume`, `preset`, `radio`, `radio_fx`, `random_start`, `reverb`, `state_volume`, `toggle` — so `XiPodSet fx bitcrush 8` and `XiPodSet toggle avenger off` both land. `XiPodConfig` reaches thirteen of the app's own keys, `XiPodConfig crossfade_ms 2500` among them. `XiPodOptions` prints all of it in-game so you don't have to keep this page open.

Presets are named, not numbered. `XiPodPresetSave Dusty AM` is one preset called *Dusty AM* — the rest of the line is the name, spaces and all.

Folders, the game path, the hotkeys and your VST choice are deliberately **not** reachable from the console. A game console is not the place to be repointing an app at a file.

**[Full reference, with every argument and every legal value →](Console-commands)**

> ⚡ **Start the app first, then XCOM.** Everything except the listing commands works by writing one line into XCOM's log, which the app reads off disk — so if the app isn't running, nothing happens and the console has no way to tell you. There's no line coming back. The track list the listing commands read is written by the app and read by XCOM **once**, at launch, and it cannot be made to re-read it; both listing commands say so if it's empty.

---

## 🔄 Staying up to date

The app checks for a newer build on startup and can install it itself. There's also a **↻** button on the title bar, and an **Updater** tab, for whenever you'd rather ask than wait.

**The check is off-thread and it never interrupts you.** No modal, no "an update is available" box stealing your click. What you get is a red dot on the **Updater** tab and a line in the status list; the offer sits there until you deal with it. If the check fails — no network, a page that didn't parse — the startup check says nothing at all, and the **↻** button is the one that reports it, because you asked.

When you do open it, it names the version you're on and the version on offer, and gives you three buttons:

| Button | Does |
|---|---|
| **Install** | Downloads, verifies, swaps, restarts. Greyed out if it can't — running from source, or nothing to download |
| **Download Manually** | Opens the download folder in your browser and leaves you to it |
| **Later** | Shuts the box; the tab keeps the dot |

> 📝 **There are no release notes, and there's a reason.** Builds are published to a plain shared folder, which has nowhere to put them — so the box says it has none rather than showing you a blank space. What changed lives on the Workshop page.

**How it works:** Windows refuses to let a running program overwrite itself — but it's perfectly happy to let you rename one. So your current version gets moved into a `_previous_v...` folder, and the new one moves into the space it left behind.

- 🛡️ **Nothing is ever overwritten.** The old failure mode isn't patched, it's structurally impossible now.
- ↩️ **The old version stays**, complete and working, with a `HOW_TO_REVERT.txt` inside. Delete the folder whenever you want the space back — nothing needs it hanging around.
- ⏮️ **There's a button for it now too.** The Updater tab carries **Go back to v…**, named after whatever's actually in the backup folder rather than a bare "Revert". It confirms, then restarts you on the old version. Settings, presets and music are left alone, and the version you were on is kept, so you can come forward again without downloading anything.
- 📦 **Your settings and music never move.** They sit beside the app and work fine with either version.
- 🔍 **Downloads get verified before anything's touched** — every build ships a checksum per file.
- 🛟 **A failed update puts everything back** the way it was, and tells you so.
- 👀 **The updater runs in a window you can actually see**, which is exactly why failures stopped being invisible.

Don't want any part of it? Untick **Check for updates when Anarchy Music Engine starts**.

> 🤨 **Updated and nothing looks different?** Right-click `AnarchyME.exe` → Properties → Details and check the version. If it hasn't moved, [grab the zip](https://drive.google.com/drive/folders/1ALThBR63ANKujNiqlUrygeqxSCVFXRHA) and unzip it by hand — that always works. There's an `update_manually.bat` in the app folder that opens the right page for you. It's also the one to reach for if a bad update stops the app starting at all, because a button inside the app is no use then.

Running from source? It'll just mention the new version and leave the rest to `git pull`.
