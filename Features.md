# 🎛️ Everything this thing does

**The full tour of every button in the app.** Read this when you've got it working and you want to know what the rest of it is for.

Just want it playing? [Home](Home) is four steps and you're done.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_main_menu.png" alt="The whole window: title bar across the top, a fixed left rail of controls, and the tabbed settings panel filling the rest — here showing the Local Files tab" width="720">
</p>

<p align="center"><em>Two halves, and they never move. The <strong>left strip</strong> holds the play controls and the switches you reach for mid-game. The <strong>tabbed panel</strong> is everything else. Nothing here opens a second window.</em></p>

- [Adding your music](#-adding-your-music)
- [Radio Mode](#-radio-mode) ← **the good bit**
- [The window](#-the-window)
- [Did it find my music? — the Local Files tab](#-did-it-find-my-music)
- [Effects](#-effects)
- [The in-game overlay](#-the-in-game-overlay)
- [Music addons](#-music-addons)
- [MMS Converter](#-mms-converter)
- [Driving it without the window](#-driving-it-without-the-window)
- [Staying up to date](#-staying-up-to-date)

---

## 📂 Adding your music

Files. In folders. That's the whole thing — there's no clever bit hiding underneath.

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
| `STATE_RESISTANCE_RADIO/` | What Radio Mode plays. Avenger only, and always starts part-way into a track. **The fun one.** |

Takes `.mp3`, `.ogg`, `.wav`, `.flac`, `.m4a`, `.opus`, `.wma`. **No converting, no renaming, no ffmpeg, no `.upk` file the size of a small moon.**

**Six of those nine have a `_LOOP` twin** (`STATE_AVENGER_LOOP/` and so on) for one track you want repeating instead of a shuffle: main menu, Avenger, Geoscape, squad select, explore and combat.

Victory and Defeat don't get one — they're one-off jingles, they play once and stop, and there's nothing there to loop. Resistance Radio is what Radio Mode draws from, and has no twin either.

> 🕳️ **Leave a folder empty and we get out of the way.** **Music Modding System** — the other mod you need installed — or the game's own music takes it back over. Silence, where it happens, is a decision, not a bug we haven't caught yet.

> ### 📁 Only these folders play on their own — and only at the top level
>
> Drop four tracks straight into `STATE_MISSION_COMBAT/` and all four play. Put one in `STATE_MISSION_COMBAT/` and three in `STATE_MISSION_COMBAT/heavy/`, and **only the one plays.** The other three aren't hidden or broken; nothing is looking in that inner folder.
>
> **The app tells you when that has happened**, once per scan, in the comms log:
>
> ```
> Music nothing will ever reach — 2 folder(s): STATE_MISSION_COMBAT/heavy, chosen.
> Only the STATE_ folders play on their own, and only at the top level. Move the
> tracks into one of those, or point a station at the folder in
> xipod_settings.json and call it whatever you like.
> ```
>
> Two ways out, both perfectly good: **move the tracks up a level**, or **make a station of your own that points at your inner folder** and call it whatever you like — that's [how you'd build a station](The-format-clock), and it's how you'd get a "heavy combat" one in the first place.
>
> Folders the app already knows about are never mentioned: the `STATE_` folders themselves, anything one of your own stations points at, an installed pack, and any folder you've handed to a DJ. Empty folders are ignored too — a warning you learn to scroll past is worth less than no warning.

> ### 🎯 Tactical transitions: make sure log flushing is active
>
> Both exploration (`STATE_MISSION_EXPLORE`) and combat (`STATE_MISSION_COMBAT`) transitions work smoothly. The app detects firefights as soon as pods activate.
>
> To make sure combat music cuts in the exact second shooting starts rather than lagging behind Windows log buffers, **add `-forcelogflush` to your XCOM launch arguments**. See [Troubleshooting](Troubleshooting#-music-plays-over-cinematics).

Full breakdown in `music_readme.md`, in your music folder.

---

## 📻 Radio Mode

**If you only try one thing on this page, make it this one.**

Hit **Radio Mode** and the Avenger tunes into a station, with one twist that changes everything: **every track drops you in at a random point.** Nothing starts at the top, ever.

It stops feeling like a playlist doing laps and starts feeling like a broadcast that's been running the whole time, whether you were in the room or not.

### 🍔 The thirty-second pitch

1. Go find a **GTA radio station rip**. Long, unbroken, full of DJ banter and fake adverts.
2. Drop it into `STATE_RESISTANCE_RADIO/`.
3. Flip Radio Mode on.

Now every trip back to the Avenger lands you somewhere new — mid-song, mid-ad-break, mid-rant about an energy drink that is absolutely, definitely not a real brand. It's ridiculous. It's the best thing on this list.

> 🎚️ **Long files earn their keep here.** A 30–60 minute mix gives the random-start trick plenty of room to breathe. Short tracks still work, but the "always mid-broadcast" magic wants big, continuous audio to play with.

### Avenger only — and that's on purpose

Radio Mode plays **on the Avenger and nowhere else.**

Long-form radio is downtime noise. It's perfect for pottering around the ship. It is actively bad everywhere else — on the main menu it fights the game's own music for airtime, and a DJ cracking wise mid-firefight kills the tension stone dead.

### Radio Source

Three buttons decide what the Avenger actually pulls from:

| Button | What plays |
|---|---|
| **Radio Only** | `STATE_RESISTANCE_RADIO/` *(uses `STATE_AVENGER/` instead if that's empty)* |
| **Avenger Only** | Your normal Avenger tracks, just with random start points now |
| **Mix Both** | Both folders, trading off between them |

**Avenger Only is the sleeper hit** — it gives your existing library the "tuned in halfway through" treatment without needing a radio folder at all.

> ⚖️ **Mix Both splits evenly, however many files are in each folder.** Share it out by file count instead and two hour-long station rips would bury your Avenger tracks almost entirely — so file counts don't come into it. It keeps trading off, rather than camping on one folder for six tracks straight.

### Small print

- **Off to begin with**, but it remembers itself — the switch and your Source pick survive between sessions.
- **It beats `STATE_AVENGER_LOOP/` and Loop Track** while it's running. A station that replays one track forever isn't much of a station. Switch it off and your loop comes straight back.
- **You get five minutes of a station, then it re-tunes.** An hour-long rip is never loaded whole — that would cost a few hundred MB and a long, silent wait before the first note. So Radio Mode takes a five-minute slice, plays it, then tunes somewhere else entirely: new track, new random landing, new sweep across the band. That's a station, not a track running to its end, and it's the behaviour you want out of one. Nothing to set up; the five minutes is fixed. *(With Radio Mode off, the same five-minute chunks are used to play a long file without the wait — but there the next chunk is the same file carrying on, so an hour-long track plays right through.)*
- Your per-tab **Radio Source tick boxes in Effects stay untouched** by this button. They're a separate control.

### 🔀 Changing stations

No menu to dig through. **Dip in and out of the Geoscape** — exactly like the original Resistance Radio worked. Every round trip reshuffles and drops you somewhere fresh.

Prefer buttons? There are three other ways in, and none of them needs the desktop window: the [in-game overlay](#-the-in-game-overlay), the [keyboard shortcuts](#-driving-it-without-the-window), and `XiPodNext` / `XiPodPrev` / `XiPodPlay` / `XiPodPause` typed into XCOM's own console.

---

## 🎚️ The window

One window now. It used to be six buttons opening four separate windows, with a setup wizard in front of all of them on a first run. That's gone, and everything it held is a tab down the right-hand side that's always open.

### Starting up

A small panel comes up first saying **"Hold on a moment, just loading stuff up..."**, and stays there until the app is ready.

That isn't decoration. The app used to sit doing nothing visible for the first few seconds — not frozen, just busy, with nothing to say so. Click at it during that and Windows would offer to close the program that isn't responding, which is an alarming thing to be told by a music player.

Measured the way Windows measures it, by poking the app every 20 milliseconds to see whether it answers: **before, up to 6.2 seconds of not answering; after, 0.93 seconds.** Windows starts calling a program dead at about five. It takes just as long to start as it always did — it just isn't rude about it any more.

### The title bar

It draws its own, so it doesn't look like a stray Windows dialog. Left to right: the name **ANARCHYME (XIPOD)**, the version, a red line saying **"Settings incomplete, app won't work"** when something's missing, then four buttons — **?**, **↻**, minimise, maximise, close.

Drag it, snap it, resize it from any edge — it behaves like a normal window because it tells Windows which pixel is which.

| Button | Does |
|---|---|
| **?** | Opens this manual. It ships **inside the app** and opens in whatever browser you already have, so it works with the network unplugged. Nothing is downloaded and no browser is bundled — it's the pages you're reading now, turned into web pages when the app was built. |
| **↻** | Check for an update, from anywhere in the app. [Below](#-staying-up-to-date). |

That red line deliberately doesn't say *what's* wrong. The Options tab says that, by colouring the box that's causing it.

### Down the left

- **The `-forcelogflush` readout**, checked every time you launch. Green means you're covered. Red means your music is about to talk over the next cinematic — and there's a **Fix it** button sitting right there for exactly that.
- **▶ Launch Game** — starts XCOM. If it's pointed at XCOM's own exe, it slips `-forcelogflush` in for you.
- **Get Mod Launcher** — opens the Alternative Mod Launcher's download page. It's the better way to run a modded XCOM 2, because it keeps its own list of launch settings, so `-forcelogflush` gets set once and stays set.
- **Radio Mode** and its Radio Source row — [the good bit](#-radio-mode).
- **Tuning FX** — a short sweep across the band whenever a track starts part-way in rather than at its beginning. Landing mid-track is what tuning across a radio band sounds like, so that's what it marks. A track starting at 0:00 gets nothing. Click to switch it off.
- **The player controls** — play/pause, next/previous, and the main volume.
- **The on/off switches, one for each part of the game.** Switch one off and Music Modding System hands that music straight back to the game. *(The switch itself works immediately; quietening the game's own music waits for the next launch, because XCOM reads its settings once at startup and refuses to be told otherwise mid-session.)*
- **App behaviour** — close-with-XCOM, shuffle your own music, and **Interface size**, a slider from **80% to 125%**. The app ships at 80% deliberately: it's a music player, not a cockpit. Restart to apply, and the label says so rather than hiding it in a tooltip.

  > Both ends of that slider were measured, not guessed — 125% is where the Effects tab starts pushing controls out of reach, and 80% is the smallest the overlay stays readable at. If you edit `ui_scale` in `xipod_config.json` by hand and go past either end, the app pulls it back inside a wider set of limits, so you can go further, you just can't break the window doing it.

- **Music Folder** — opens your music folder in Explorer. That's the whole feature.

### The tabs

**Eight of them**, in this order:

| Tab | What's on it |
|---|---|
| **Options** | Folder locations, and nothing else. Bad ones go red, good ones go green, right there in the box |
| **Local Files** | Everything the app found, screen by screen — [the "did my drag-and-drop work?" tab](#-did-it-find-my-music) |
| **Effects** | [Below](#-effects) |
| **Addons** | [Music packs](#-music-addons) |
| **Stations** | [Your own station — a name, your music, where it plays, and a DJ if you want one](Stations) |
| **Updater** | [Below](#-staying-up-to-date) |
| **Comms Log** | Where JAX and SILO bicker about what's queued |
| **Test Bench** | [Below](#the-test-bench) |

The panel opens on **Options**, so a broken setup is the first thing you see.

> 🔎 **"Find my paths"** is the old wizard's whole job as a button. Set your Game Launcher / AML, press it, and it works out the rest — Workshop folder, game settings folder, and the addon testing folder. That last one lands on ModBuddy's output folder if you happen to have the XCOM 2 SDK installed for other modding, and on a folder beside the app if you don't; making a music pack needs neither. It never overwrites a folder you set yourself.

It tucks into the **system tray** while you're playing. **Close XCOM and the music cuts out immediately**, then it lingers briefly in case you're relaunching through a mod launcher, and shuts itself down once that's gone too. Don't want that? Untick **Close me when XCOM closes**.

### The Test Bench

A tab that plays the game for you. Every button on it writes a real `XIPOD:` line into a pretend log file, and the app reads that line exactly the way it reads XCOM's — nothing about the app knows the difference. If it works here it works in the game.

Press **Arm test mode** and the tab goes red, the app stops listening to XCOM and starts listening to the pretend file. Every other control on the page is dead until you do — a button that wrote nothing would be a button that lied.

Nine cards, top to bottom:

| Card | What's on it |
|---|---|
| **Arm** | **Arm test mode** / **Disarm**, a banner saying which file is being read, a live readout of where you are, what's playing and how it will change, and **Release the hold** for when a cinematic hold is stuck on |
| **Transitions** | **From** and **To** dropdowns covering everywhere the app knows about, **Run**, and **Bounce** — back and forth ×2, ×4 or ×8, for shaking out a crossfade |
| **Screens** | One button per place in the game and per `_LOOP` folder, plus the mission marker |
| **What the game and MMS write** | The lines the game and Music Modding System write themselves — engine startup, map loads, its own sneaking/shooting/quiet chatter, a soldier being spotted — plus **Write 8 lines of noise**, for checking nothing matches when nothing should |
| **Specific missions** | A handful of named missions and a named boss, for [pointing music at one mission or one enemy](The-format-clock#-scoring-the-battlefield) |
| **Cinematics** | Mod cinematic on and off, a film starting and finishing, a film nobody has heard of, and **a whole film in one read** — the exact case `-forcelogflush` exists to prevent |
| **Cues** | One button per event the mod can report: a soldier bleeding out, stabilised, down, unconscious, critical; a Chosen or Ruler arriving; last soldier standing; squad wipe; a kill; enemies sighted; area clear |
| **Console verbs** | Every console command that can be sent, one button each — then **Verbs that take a value**, where `SET`, `CONFIG` and `STATION` get a row with dropdowns for the group, the key and the value, so a legal line is picked rather than typed |
| **Scenarios** | Whole sessions, replayed line by line at 1×, 5×, 10×, 25× or 50×, with a **Stop** and a progress count |

Under **Scenarios** sits **Replay a real session** — genuine captured `Launch.log`s. Those live in `helpers/test_logs/` and aren't packed into the download, so in a release build that half is empty and says so. It's a from-source thing.

It's always visible and always starts disarmed. Nothing is hidden behind a setting — while it's disarmed it writes nothing at all, so there's nothing to hide it from.

> 🧯 **Useful when nothing is playing and you can't tell whose fault it is.** Arm it, press one of the buttons, and you've split the question in two: music here means the app is fine and the game isn't reaching it.

---

## 📋 Did it find my music?

That is the entire question the **Local Files** tab answers, and it answers it by listing what the app actually holds — grouped by screen, with a track count on each and every track named underneath. A total sits at the top: *"30 tracks across 15 folders."*

You drag files into a folder. You have no idea whether the app noticed. This is where you look.

**It shows what the app loaded, not what's on your disk.** That difference is the whole value of the tab. A page that went off and re-checked your folders for itself would happily show you a file the player never actually picked up — and that disagreement is exactly the fault you came here to find. If a track is listed here, the app has it. If it isn't, it doesn't, whatever Explorer says.

Folders show under plain-English names rather than their `STATE_` spelling — *Main Menu Music*, *Avenger Music Loop*, *Victory Sting*. Rename one in the `xipod_settings.json` beside your music and it's that name here too, because both are reading the same file. Fold a folder open to read the tracks in it.

**A screen and its `_LOOP` twin sit together**, in one folding section named after the screen with that screen's whole track count on it. They're two halves of the same thing — one folder shuffles, the other repeats — and in a flat list they'd sit at opposite ends of a long scroll, so the one question you came to ask ("what have I got for the Avenger?") took two finds instead of one. Sections start open and the folder cards inside them start closed.

**A screen where you're only using one of the two is still a single plain card.** A heading over one card is a box round a box: it costs you a click to reach something that was already on screen, and most of this page is screens with one folder in use.

**Tracks from a pack are named as such.** Inside a folder, your own files sit under **Yours** and each pack's under that pack's own name, each with its own count. Two kinds and not three, and here's the rule that decides it: a heading is earned by a kind of track you can do something *different* with. Your own files you can move. A pack's files you switch off on the [Addons](#-music-addons) tab. There is no third kind.

Folders you haven't put anything in yet don't get a card each — they're named on one line at the bottom, *"Nothing in these yet: …"*, which is a list you can read rather than fifteen empty boxes you have to scroll past.

> 🔎 **The one-line diagnosis.** Music missing from somewhere in the game? Open this tab.
>
> **Not listed** → the app never saw the files. Check the music folder on **Options**, check the tracks are sitting directly in a `STATE_` folder rather than in a folder inside one, then rescan — **Refresh** on the [Addons](#-music-addons) tab does one, so does `XiPodRescan` on the game console, and so does restarting.
>
> **Listed but silent** → the files are fine and the fault is further along: that folder's on/off switch, its volume, or the game never telling the app where you are.

---

## 🎛 Effects

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_effects.png" alt="The Effects tab: seven sub-tabs across the top, then What-plays and How-it-sounds boxes above ten groups of sliders" width="720">
</p>

<p align="center"><em>Main Menu's page. Every control you can see belongs to this one tab — the Avenger's page is the same shape with its own numbers, and the two can sound nothing alike.</em></p>

**Seven sub-tabs: one for each part of the game** — Main Menu, Avenger, Geoscape, Battle, Squad Select — then **Presets** and **Extras**.

That is new. There used to be a Per-State tab and a Global FX Sliders tab, and the sliders on the second one only did anything when the sound was set to Custom — so you could set the Avenger to Clean, drag every slider, and hear nothing change. Nothing said so.

### One part of the game, one tab

Everything about one part of the game, on one page. Nothing on it belongs anywhere else, and nothing on it can be dead.

**And you hear it.** Move a slider on the tab you're currently listening to and the playing track morphs into the new sound about half a second after you let it settle — mid-note, no restart, no waiting for the next track.

| | |
|---|---|
| **What plays on the Avenger** *(the box is named after whichever tab you're on)* | Play my music here · Volume · Radio Source · Loop Track · Random Start |
| **How it sounds here** | **Apply effects** tick box, **Sound:** dropdown, a line saying what that sound is, and **Save as…** |
| The effects | Ten groups, fourteen sliders between them — [the rack](#the-rack) |

**Geoscape, Squad Select and Main Menu also get "No music here? Use my Avenger music instead."** It only does anything if that folder is empty — drop one track in and it plays that instead, straight away. Volume and sound stay that tab's own.

**Battle also carries the two halves of a mission and the two jingles**, because that is where they belong: sneaking and shooting are two halves of the same thing, and Victory and Defeat are how it ends.

### Presets

A preset is one saved sound. Pick one on any tab to drop it there; move any slider and the name changes to **Custom**, because it is no longer that preset. Move it back and the name comes back.

To hear music with no effects at all, untick **Apply effects** at the top right of the tab. It leaves every slider exactly where you left it — it mutes the effects, it doesn't wipe them.

| Sound | |
|---|---|
| **Avenger Main** | The ship's radio, dialled in by ear — warm, crunchy, in a big stone room (it even brings its own: the preset asks for a room called `knightshall`). What the Avenger wears out of the box |
| **Custom** | Your own values, not matching anything with a name |

**Save as… names one, and there's no limit.** There used to be three slots called "User Preset 1/2/3", which told you nothing about what they sounded like and couldn't be sent to anybody.

The **Presets** tab lists them all and has three buttons: **Add one…** opens a preset file somebody sent you, **Send this one…** saves the highlighted preset as a file you can send, and **Delete this one** forgets one of your own. The presets that came with the app can be sent but not deleted.

### The rack

Fourteen sliders, and they're all in plain English now — you shouldn't need a mixing desk to work out what a control does.

| Sliders | What they do |
|---|---|
| **Tinny** · **Muffled** | The radio-in-a-tin-can pair — one cuts the bass away, the other cuts the treble. Both measured in Hz |
| **Room size** · **Room amount** | How big the space sounds, and how much of it you hear |
| **Bass boost** | Up to 12 dB of it |
| **Wobble** · **Wobble speed** | A wobbling, doubled sound — how deep it goes, and how fast |
| **Crunch** | Coarseness, 16 down to 4. 16 is off |
| **Bad signal** | MP3, squashed until it hurts. 0 to 9, higher is worse |
| **Echo gap** · **Echo amount** | How long until the echo comes back, in ms, and how much of it |
| **Fuzzy** | Overdrive, up to 30 dB |
| **Phone call** | The sound of an old mobile call. On or off, nothing in between |
| **Real room** | See below |

**Every one of them belongs to the tab it's on**, so the Avenger and the Geoscape can sound completely different.

Two of the groups have a tick box above them — **Make it sound like a radio** and **Play it in a room**. The sliders under those do nothing until the box is ticked, and the tooltips say so, because that used to be the one thing you could only find out by choosing a preset that happened to have it on.

### Real room

**Fuzzy**, **Crunch** and the rest are fakes. **Real room** isn't — it plays your music inside a recording made in a real building.

You supply the buildings. Drop room recordings into an `impulses/` folder beside the app and they turn up in the **Which room** dropdown next to the slider, named from your own filenames — `irconv_cathedral.wav` reads as *Cathedral*. Takes `.wav`, `.aiff`, `.aif` and `.flac`.

**No files, no rooms:** none ship with the app, and until you put one there the slider does nothing.

The dropdown starts on **Off**, and Off means off — nothing happens until you pick a room yourself. Pick one per tab; go back to Off whenever you like. If a room you picked later disappears out of the folder, that music plays without one and the comms log says which file went missing, rather than quietly swapping you into a room you never chose.

### Extras

The last sub-tab, and the only one that isn't about one part of the game. Two things live on it, and they apply everywhere.

**Track changes** — how one record becomes the next, every time you move somewhere else in the game and every time you skip. Three styles, pick one:

| | |
|---|---|
| **Hard Cut** | No blend at all. The old track stops, the new one starts |
| **Crossfade** | The old fades down as the new fades up. What every version before this one did |
| **Sweep** | A DJ segue — the old track filtered up and away on a rising echo while the new one comes up underneath. **The one it ships with** |

There's no separate length for these. They all run for whatever `crossfade_ms` says, which is [one of the settings you can change from the game console](Console-commands#settings-xipodset-and-xipodconfig) and is 2500 by default.

The other thing on Extras gets a heading of its own below: [your own plugin](#your-own-plugin).

### Your own plugin

On the **Extras** tab. There's a slot for an audio plugin — a VST3 — at the very end, after the echo. Every slider above shapes the sound before your plugin ever hears it. **Load VST…** points it at a file, **Clear** empties the slot.

> ⚠️ **A plugin is a program, not a settings file** — loading one runs somebody else's code inside this app. Use plugins from the people who made them, and expect your antivirus to take more interest in this app once you do.

A plugin that won't load is skipped, the music carries on without it, and the comms log says what the plugin complained about.

---

## 📺 The in-game overlay

**The controls, over the game, without alt-tabbing.** It's a second window drawn by *our* app rather than by the game — so however badly it goes wrong, it cannot take XCOM down with it. That's the whole argument for it: crashes with this mod are basically non-existent, and an in-game panel is exactly how you'd lose that.

Three ways in: **Ctrl+Alt+R**, a **‹** tab a few pixels wide on the right edge of your monitor, or **Show Overlay** in the tray menu. Don't want the edge tab? Switch it off and the other two still work.

> 🖥️ **Borderless windowed only.** In exclusive fullscreen the game covers it — no ordinary window can draw over that mode. The app says so out loud in the comms log at startup rather than leaving you to work it out.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_v3_overlay.jpg" alt="The overlay open over XCOM's main menu: a strip across the top-right of the screen with the station list down its left side and the chosen station's tracks filling the rest" width="760">
</p>

<p align="center"><em>Over the main menu, tuned to a station. The header knows both things worth knowing — <strong>where you are in the game</strong> and <strong>what is playing right now</strong> — and the amber <strong>OVERRIDE</strong> flag means the track was your pick rather than the app's.</em></p>

**Along the top**, left to right: where you are and what's playing, the four page buttons, the player controls (back / pause / forward), the **OVERRIDE** flag when one is up, and a close **✕**.

**Down the left** is the station list, with **«** **»** to step through it one station at a time. Below it sit two switches:

- **Show all stations** — off, the list is the stations worth *tuning to*: your packs, the Avenger and the radio folder. On, every `STATE_` folder joins them, combat music and all. Nobody tunes to Squad Select Music on purpose, which is why it takes a switch.
- **Switch back when the screen changes** — what happens after you force a track. See [below](#override--play-what-you-want-when-you-want).

**Filling the rest** is the chosen station's tracks, each with its length, each with **Play** and **Override** appearing when you hover.

**▶ Shuffle**, on the station's own header, tunes to that station and spins a random track off it — press it again to re-roll. It is deliberately **not** an override: it points the app at a new station rather than pinning one track down, so there's nothing to hand back afterwards.

The bottom-right corner gives the **length** of what's playing. Not a progress clock, and not an oversight: Random Start begins a track part-way in, so a counter running up from zero would sit there disagreeing with the audio, and a control that lies about itself is worse than one that says less.

Four pages:

| Page | What's on it |
|---|---|
| **Tracks** | The chosen station's track list |
| **Effects** | Volume, sound and effects for each part of the game |
| **Addons** | Your music packs, under the same three headings the desktop tab uses — **Soundtracks**, **Stations**, **DJs** — with a tick box on each |
| **Options** | The keyboard shortcut, the edge tab and the tuning sound |

**One thing isn't on that list: a DJ pack that hasn't got a station yet.** A presenter with no records used to sit in the list like any other station, and tuning to one announced them by name and then played a shuffle underneath — somebody else's music wearing their name. Give them a station with something to play, over on [Stations](Stations), and they appear straight away.

> **This list is your packs and your `STATE_` folders.** Tuning to one plays it directly, over the top of whatever was already playing. It isn't the same list as the stations you build on the **Stations** tab — where two of those want to play in the same place, which one wins is set by **Default station** there, not from here.

**This is where the in-game Mod Config Menu's controls went.** That menu is deleted, along with the extra files it needed, and everything it carried is on these four pages now.

**The `«` `»` buttons walk the list properly now.** They used to get stuck: five presses from a cold start would land you on the same station five times, and fifteen of seventeen stations were simply unreachable, with nothing to suggest the button had done anything. They step one station per press now, and they hold their place even when what's playing isn't a station at all.

### Override — play what you want, when you want

Hover any row on the Tracks page and two buttons appear. **Play** plays it now. **Override** plays it *instead*, and keeps playing it until you say otherwise — an **OVERRIDE** flag appears, which you click to hand control back. The desktop window reads `Screen: … (your pick)` while it's up, so you're never wondering who chose the current track.

There's a switch for what happens next: **Switch back when the screen changes**. On, your pick plays until you move somewhere else in the game, and then the app takes over again. Off, it keeps playing.

The strip fades to about half see-through when your cursor leaves it and snaps straight back when it returns. Uneven on purpose — fading out is scenery, coming back is you wanting something.

---

## 📦 Music addons

Someone builds a music pack, you subscribe on the Workshop, **it just appears.** No mod launcher wrangling, no copying files by hand.

The tab lists everything you're subscribed to — author, genre tags, description, track count, and which parts of the game the pack actually has music for — with a switch beside each one.

**There are three kinds of pack, and the list is sorted into a section for each:**

| | |
|---|---|
| **Soundtracks** | Plays in the background and follows the screen you're on. You never tune to one, and most packs are this by default |
| **Stations** | Sits on the dial. You tune to it by name and it stays put while you move around the game |
| **DJs** | A presenter and no music at all — they do their show over *your* records. You don't tune to a DJ; you pick one as the DJ on a station of your own, over on [Stations](Stations) |

**Each heading folds, and carries its own count** — *3/5 enabled*, being how many of that section's packs are switched on out of how many it holds. It keeps up as you flick switches, without the list rebuilding underneath you and scrolling you back to the top. Sections start open and the pack cards inside them start closed, so you land on three headings rather than a wall of descriptions. A heading with nothing under it isn't drawn at all: with no DJ packs installed you see two sections, not three with one of them apologising.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_addons.png" alt="The Addons tab: sort and genre dropdowns, Enable all and Disable all, then one folding row per pack with a tick box, a badge saying where it came from, and its track count" width="720">
</p>

<p align="center"><em>One row per pack, folded up. The badge to the right of the name says where it came from — grey <strong>Workshop Folder</strong> for the ordinary case, amber <strong>TEST</strong> for one out of your addon testing folder. The count at the bottom left is how many are switched on.</em></p>

> 🚚 **Nothing gets copied to your drive.** Tracks play straight out of the Workshop folder Steam already put them in. That's deliberate: a station-rip pack can run to gigabytes, and once its files are sitting in your own music folder there's no telling them apart from yours — which means no way to switch the pack back **off** again.

- Sort by name, genre or track count; narrow it down to one genre.
- **A Show box — All, On or Off — sits beside those two.** The headings already say what kind each pack is, so the question left over is what you've actually got running.
- **Enable all / Disable all** for quickly comparing a new pack against your own music.
- **There's no Save button.** Flick a switch and it's saved, and your music rechecked, about half a second later — one save and one check however many you flick, so "Enable all" doesn't cost you a check per pack.
- **Refresh** goes and looks for packs that weren't there when the tab was built — a subscription you just made, a folder you just dropped in — and rechecks your music so anything it finds actually plays. No restart, no reopening anything.
- **Your own music always wins if two files share a name**, so a pack can never quietly hide a track you put there yourself.

### 📮 A pack somebody sent you

The Workshop isn't the only way in any more. **Unzip a pack folder straight into your music folder** and it's listed alongside the subscribed ones, with its own switch, exactly as though you'd subscribed to it.

For this to work the pack needs an `"id"` line in its own settings file. A folder name isn't good enough: unzip it as *RadioPack (1)* because there was already one, or rename it to something readable, and an id based on the name would change under you — so a pack you'd switched *off* would come back on. An id written into the pack travels with it.

**Every card says where its pack came from**, so three places never leave you guessing: *Workshop Folder* in muted grey for the ordinary case, and *Music Library Folder* or **TEST** in amber for the two that didn't come from Steam and might need something doing about them.

### 📻 Hear what it's for

<a href="https://steamcommunity.com/workshop/filedetails/?id=3785517540">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/xipod_artwork.png" align="left" width="120" hspace="14">
</a>

**[The addon collection](https://steamcommunity.com/workshop/filedetails/?id=3785517540)** — soundtracks and stations, all free, all built with this app. (All 8 official DJ packs come pre-bundled directly in the app binaries, so you don't even need to subscribe to them individually!)

Subscribe to whatever sounds good and it turns up in the **Addons** tab on its own — nothing to unzip, nothing copied onto your drive.

<br clear="left">

#### 🎙️ Featured Pack: Resistance Radio Remade (XIPOD)

<a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3803922248">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_covers/mod_resistance_radio_remade.jpg" alt="Resistance Radio Remade" align="left" width="140" hspace="14">
</a>

The new and improved rebuild of the original [Resistance Radio mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2863096697), remade from the ground up for Anarchy Music Engine:

- **[Steam Workshop: Resistance Radio Remade (XIPOD)](https://steamcommunity.com/sharedfiles/filedetails/?id=3803922248)**
- **Eight dedicated dial stations**, each with its own genre, tracklist, and custom track names:
  - **The Sundown Frequency 89.3** — Blues (hosted by DJ Roy Hollis)
  - **Boom-Bap Insurgency 96.1** — Hip-Hop (hosted by DJ Boom-Bap Steele)
  - **Doomsday Drivetime 104.7** — Dance (hosted by DJ Roxy)
  - **Scorched Earth Radio 66.6** — Classic Rock (hosted by DJ Valentine Sable)
  - **High-Altitude Truth 99.9** — Rock (hosted by DJ Jetpack Jimmy)
  - **Demoncrusher 61.6** — Metal (hosted by DJ Duke Van Halen)
  - **Sorry Baby 106.9** — Pop (hosted by DJ Sister Don Daddy Cool)
  - **Donk FM 108.4** — Electro / Donk (hosted by DJ Donk On It)
- **Track Selection & Titles:** Unlike the original mod, you can browse and play the exact song you want directly from the overlay, with human-readable track names.
- **Baked Reverb:** Audio has the original Avenger echo/reverb pre-baked into the files, so Anarchy Music Engine automatically bypasses its own filters (`fx: "none"`).
- **Auto-Assigned DJs:** Shows up in the **Stations** tab automatically. All 8 DJ packs ship bundled directly inside the [Workshop Binaries item (3801304028)](https://steamcommunity.com/sharedfiles/filedetails/?id=3801304028) under `DJs/`! Each host takes their booth automatically on launch. If a DJ is disabled or not present, the station plays cleanly on its own.

<br clear="left">

### Making your own

**Make a Pack** (on this tab) opens the walkthrough: **[Making a music pack](Making-a-music-pack)**.

**No SDK, no ModBuddy, nothing to compile.** A pack is a folder you copy. `Music Pack Template` sits in the folder you unzipped the app into: rename it, drop your music in, fill in a few lines of settings. Uploading is the [Alternative Mod Uploader](https://steamcommunity.com/sharedfiles/filedetails/?id=1134322341)'s job, and a pack needs no enabling in any mod launcher — players switch it on right here in the Addons tab.

> ⚠️ Publishing a pack means uploading audio to Steam **under your own account**, so what's in it is on you. Your own music, or something you've been explicitly allowed to share. The guide leads with this for a reason.

Only want an album scoring your own campaign, nothing more? **You don't need a pack for that.** Just drop the files straight into your own `STATE_*` folders.

---

## 🔄 MMS Converter

**Turn your existing Music Modding System (MMS) mods into Anarchy Music Engine addons in one click.**

If you have spent years collecting MMS music packs on the Steam Workshop, you do not have to leave them behind or unpack them by hand. The **MMS Converter** tab scans your subscribed Workshop items (and lets you browse for any loose mod folder on your disk) to discover installed MMS mods.

### How it works
1. Open the **MMS Converter** tab.
2. The list populates with all detected MMS mods, showing their title, author, published ID, and track count.
3. Select the pack(s) you wish to convert.
4. Choose your **Export format**:
   - **WAV** — bit-identical PCM audio extracted directly from the `.upk` package with zero generation loss.
   - **MP3** — high quality encoding that saves substantial disk space.
   - **OGG (Opus)** — modern, ultra-efficient container with pristine clarity.
5. Click **Convert Selected**.

The converter extracts the audio, creates standard `STATE_*` folders (e.g. `STATE_MISSION_COMBAT`, `STATE_AVENGER`, `STATE_SHELL_MENU`), maps the cue loops and explore/combat transitions, and writes a valid `xipod_settings.json` descriptor.

Converted packs land right in your music library or addons folder, ready to enable immediately on the **Addons** tab!

---

## ⌨️ Driving it without the window

Two ways to work it while the game is in front of you — three, counting the [overlay](#-the-in-game-overlay).

### Keyboard shortcuts

Claimed from Windows when the app starts, so they work whatever the game is doing — exclusive fullscreen included, which is the one place the overlay can't help you.

| Key | Does |
|---|---|
| **Ctrl+Alt+R** | Open the overlay |
| **Ctrl+Alt+P** | Play / pause |
| **Ctrl+Alt+N** | Next track |
| **Ctrl+Alt+B** | Previous track |

Media keys work too — write `MediaPlayPause`, `MediaNext` or `MediaPrev` — but they're deliberately **not** the defaults. Claiming a media key takes it from your entire desktop, and that includes every other music player you own — press Next expecting one of those and you'll be skipping a track in here instead.

There's no button for recording a new one, because the overlay is built never to take focus and so can never receive the keystroke you'd be typing at it. Edit `xipod_config.json` beside the app instead. Leave one blank and the app doesn't claim it at all. If something else already owns a key, the comms log says so and names what still works.

### The game's own console

Eighteen commands. Type **`XiPod`** (or `XiPodHelp`) in XCOM's console and it prints the list, with an example beside each one that takes extra words.

| | |
|---|---|
| **Play controls** | `XiPodPlay` `XiPodPause` `XiPodNext` `XiPodPrev` `XiPodTrack 42` |
| **Listing** | `XiPod` `XiPodHelp` `XiPodStates` `XiPodTracks` `XiPodStations` `XiPodOptions` |
| **Settings** | `XiPodSet` `XiPodConfig` `XiPodPresetSave <name>` `XiPodPresetDelete <name>` |
| **Other** | `XiPodRescan` re-reads the music folders · `XiPodRelease` stops forcing a track and hands you back to the app's own choices · `OpenXiPod` opens the old in-game track browser the overlay replaced |

**`XiPodStations`** is the station list. On its own it prints your installed packs, numbered, with track counts. `XiPodStations 1` shows what's on one. `XiPodStations Play 1` plays something off it. Type the pack's name instead of the number if you'd rather — that works too. Its sibling `XiPodStates` files the same tracks by where they play instead of by pack.

`XiPodSet` reaches eleven groups of settings — `fx`, `fx_enabled`, `loop`, `master_volume`, `preset`, `radio`, `radio_fx`, `random_start`, `reverb`, `state_volume`, `toggle` — so `XiPodSet fx bitcrush 8` and `XiPodSet toggle avenger off` both land. `XiPodConfig` reaches eleven of the app's own settings, `XiPodConfig crossfade_ms 2500` among them. `XiPodOptions` prints all of it in-game so you don't have to keep this page open.

Presets are named, not numbered. `XiPodPresetSave Dusty AM` is one preset called *Dusty AM* — the rest of the line is the name, spaces and all.

Folders, the game path, the keyboard shortcuts and your plugin choice are deliberately **not** reachable from the console. A game console is not the place to be repointing an app at a file.

**[Full reference, with every option and every legal value →](Console-commands)**

> ⚡ **Start the app first, then XCOM.** Everything except the listing commands works by writing one line into XCOM's log, which the app then reads off disk — so if the app isn't running, nothing happens and the console has no way to tell you. Nothing comes back. The track list the listing commands read is written by the app and read by XCOM **once**, at launch, and it can't be re-read; both listing commands say so if it's empty.

---

## 🔄 Staying up to date

The app checks for a newer build when it starts, and can install it itself. There's also a **↻** button on the title bar, and an **Updater** tab, for whenever you'd rather ask than wait.

### Steam brings you the zip

**The app is a Workshop item of its own now** — **[Anarchy Music Engine (XIPOD: Binaries)](https://steamcommunity.com/sharedfiles/filedetails/?id=3801304028)**, which is where a new build goes up first. Subscribe and Steam downloads it the way it downloads a mod: no browser warnings, nothing to click past. It adds nothing to the game on its own — it's a folder with a zip in it, and there's nothing to enable in any mod launcher.

**That's delivery, not updating, and the difference matters.** Steam puts the zip on your drive and stops there. Everything below this — the startup check, the **↻** button, **Install**, **Go back to v…** — is the app's own updater, which reads the shared Drive folder it always has and knows nothing about Steam. Take whichever route suits you.

> ⚠️ **Unzip it somewhere of your own and run it from there.** Documents, your desktop, a games folder — anywhere but where Steam put it. **Steam owns the Workshop folder and replaces everything in it every time the item updates**, so an app living there would have its settings and saved sounds wiped out by the next version going up. Copy it out first and that can't happen.
>
> To find the zip: right-click **XCOM 2** in Steam → **Manage** → **Browse local files**, which opens `steamapps\common\XCOM 2`. Go **up two folders** to `steamapps`, then into `workshop\content\268500\3801304028`.

> 🕐 **Just published and you can't see it?** Steam only refreshes Workshop items for games you have installed, and it usually does it when the game launches. Start XCOM once, then look again.

### The app's own updater

**The check happens in the background and it never interrupts you.** No pop-up, no "an update is available" box stealing your click. What you get is a red dot on the **Updater** tab and a line in the status list; the offer sits there until you deal with it.

If the check fails — no network, a page it couldn't read — the startup check says nothing at all, and the **↻** button is the one that reports it, because you asked.

When you do open it, it names the version you're on and the version on offer, and gives you three buttons:

| Button | Does |
|---|---|
| **Install** | Downloads, checks it, swaps it in, restarts. Greyed out if it can't — running from source, or nothing to download |
| **Download Manually** | Opens the download folder in your browser and leaves you to it |
| **Later** | Shuts the box; the tab keeps the dot |

> 📝 **There are no release notes, and there's a reason.** Builds are published to a plain shared folder, which has nowhere to put them — so the box says it has none rather than showing you a blank space. What changed lives on the Workshop page.

**How it works:** Windows refuses to let a running program overwrite itself — but it's perfectly happy to let you rename one. So your current version gets moved into a `_previous_v...` folder, and the new one moves into the space it left behind.

- 🛡️ **Nothing is ever overwritten.** The old failure isn't patched, it's impossible now.
- ↩️ **The old version stays**, complete and working, with a `HOW_TO_REVERT.txt` inside. Delete the folder whenever you want the space back — nothing needs it hanging around.
- ⏮️ **There's a button for it now too.** The Updater tab carries **Go back to v…**, named after whatever's actually in the backup folder rather than a bare "Revert". It asks first, then restarts you on the old version. Settings, saved sounds and music are left alone, and the version you were on is kept, so you can come forward again without downloading anything.
- 📦 **Your settings and music never move.** They sit beside the app and work fine with either version.
- 🔍 **Downloads get checked before anything's touched** — every build ships a fingerprint for each file.
- 🛟 **A failed update puts everything back** the way it was, and tells you so.
- 👀 **The updater runs in a window you can actually see**, which is exactly why failures stopped being invisible.

Don't want any part of it? Untick **Check for updates when Anarchy Music Engine starts**.

> <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3801304028">
>   <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_covers/anarchyme_binaries.jpg" alt="Anarchy Music Engine Binaries" align="left" width="110" hspace="12">
> </a>
>
> 🤨 **Updated and nothing looks different?** Right-click `AnarchyME.exe` → Properties → Details and check the version. If it hasn't moved, grab the zip and unzip it by hand — that always works.
>
> It's in the [Workshop Binaries item](https://steamcommunity.com/sharedfiles/filedetails/?id=3801304028) if you're subscribed, sitting in `steamapps\workshop\content\268500\3801304028`, and in the [Drive folder](https://drive.google.com/drive/folders/1ALThBR63ANKujNiqlUrygeqxSCVFXRHA) if you'd rather not go near Steam for it. Same zip either way. Unzip it somewhere of your own rather than running it out of the Workshop folder, for the reason [above](#steam-brings-you-the-zip).
>
> There's an `update_manually.bat` in the app folder that opens the Drive folder for you. It's the one to reach for if a bad update stops the app starting at all, because a button inside the app is no use then — and because a plain batch file still works when nothing else in the folder does.
>
> <br clear="left">

Running from source? The app will notify you when a new version is available. Source code lives in the [_source_code folder on Google Drive](https://drive.google.com/drive/folders/1ALThBR63ANKujNiqlUrygeqxSCVFXRHA) — grab the latest zip from there.
