# 📡 Anarchy Music Engine — the station manual

**This app puts your own music into XCOM 2.** You drop music files into folders. Each part of the game gets its own folder — the main menu, the ship, the Geoscape, a firefight — and the app plays the right folder at the right moment.

**New here? Start with [Get it working](#-from-a-zip-to-music-playing) below.** It's about ten minutes, and most of that is Steam downloading things.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_main_menu.png" alt="The app's window: the playback controls and one on/off switch per part of the game down the left, the eight-tab settings panel filling the rest" width="720">
</p>

---

## ⏱️ The short version

Four steps. If any of them lose you, the [long version](#-from-a-zip-to-music-playing) is the same four steps with every detail filled in.

**1 · Subscribe to the [install pack](https://steamcommunity.com/workshop/filedetails/?id=3801328303) on Steam and hit "Subscribe to all".**

You get three items. Two are mods and both need switching on in your mod launcher. The third isn't a mod — it's just how Steam hands you the app.

**2 · Add `-forcelogflush` to XCOM 2's launch options.**

Launch options are extra settings you give the game before it starts. In Steam: right-click **XCOM 2 → Properties → Launch Options**. Skip this and your music will talk over every cinematic.

**3 · Unzip the app somewhere of your own, and run `AnarchyME.exe` from there.**

Not from the folder Steam put it in. Steam wipes that folder every time the app updates, and your settings would go with it.

**4 · Put your music in the folders the app makes for you.**

That's it. *Vigilo Confido.*

---

## 🎬 From a zip to music playing

The same four steps, slowly, with nothing left to guess.

### 1 · Subscribe, and switch the two mods on

<a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3801304028">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_covers/anarchyme_binaries.jpg" alt="Anarchy Music Engine Binaries" align="center" width="360">
</a>

Open the **[install pack](https://steamcommunity.com/workshop/filedetails/?id=3801328303)** and press **Subscribe to all**. Three things arrive:

| What you get | What it is |
|---|---|
| **Anarchy Music Engine** | The mod. It watches which screen you're on and writes it down. Makes no sound itself. |
| **Music Modding System** | Another mod, by someone else. Its job is to quieten XCOM's own soundtrack so yours can be heard. |
| **XIPOD: Binaries** | Not a mod. It's a folder with the app's zip file in it. Don't look for it in your mod launcher — it won't be there. |

**Now switch the first two on in your mod launcher.** Subscribing isn't enough — they have to be ticked as well. You need both: one tells the app where you are, the other makes room for the music. Neither does the other's job.

### 2 · Add `-forcelogflush` to your launch options

**In Steam:** right-click **XCOM 2** → **Properties** → **General**, and type `-forcelogflush` into the **Launch Options** box at the bottom.

**In the [Alternative Mod Launcher](https://github.com/X2CommunityCore/xcom2-launcher):** **Options → Settings → Active arguments**, and add it on the **end** of whatever's already in there. Don't delete the rest — it's all doing a job.

Skip this step and your music plays straight over every cinematic. [Here's why that happens](Troubleshooting#-music-plays-over-cinematics).

> **You don't have to do this blind.** The app checks your launcher and tells you on its main window whether the setting is there. If it isn't, and you're using the Alternative Mod Launcher, there's a **Fix it** button right beside the message. It backs your settings file up first and changes nothing else.

### 3 · Find the zip, and unzip it somewhere of your own

Steam puts it in `steamapps\workshop\content\268500\3801304028`.

The quickest way there: right-click **XCOM 2 in Steam → Manage → Browse local files**. That opens `steamapps\common\XCOM 2`. Go **up two folders** to `steamapps`, then down into `workshop\content\268500\3801304028`.

**Unzip it into a folder of your own** — Documents, your desktop, a games folder, anywhere that belongs to you. Then run `AnarchyME.exe` from there. It doesn't install anything and it doesn't need to sit next to XCOM.

> ⚠️ **Don't run it out of the Steam folder.** Steam owns that folder and replaces everything in it every time the app updates — which would take your settings and your saved sounds with it. Copy it out first and that can't happen.

> **Can't see the new version yet?** Steam only refreshes Workshop items for games you have installed, and usually only when the game starts. Launch XCOM once and look again. In a hurry, or not on Steam? The same zip is in the **[Google Drive folder](https://drive.google.com/drive/folders/1ALThBR63ANKujNiqlUrygeqxSCVFXRHA)**.

> 🛡️ **Antivirus stopped you?** That's a false alarm, and [here's the honest reason why](Troubleshooting#-flagged-as-a-virus).

<br clear="right">

### 4 · Tell the app where things are

There's no setup wizard. The settings panel is open down the right-hand side from the moment the app starts, and it opens on the **Options** tab so a half-finished setup is the first thing you see.

1. Set **Game Launcher / AML** at the top — that's either `XCom2.exe` or your mod launcher.
2. Press **Find my paths**. It works out most of the rest from that one answer, and drops a music folder beside the app to start you off.
3. Check the boxes. **Green** means that one's good. **Red** means it couldn't work that one out and needs you. The title bar keeps a red warning line until nothing is red.

It never overwrites a box you filled in yourself.

### 5 · Make the music folders

**Point Music Library Folder wherever you want your music to live**, if you don't like where it landed.

Then press **Create JSON File** underneath that box. It builds the music folders for you and writes a starter settings file into them. Pressing it twice is harmless — it never overwrites anything.

### 6 · Put music in the folders

You'll see a set of folders with `STATE_` at the start of their names. There's one for each part of the game.

**Start with two: `STATE_AVENGER/` and `STATE_SHELL_MENU/`** — the ship and the main menu. They're the two you'll hear first, and the two this app is best at.

Music files go **directly inside** those folders, not in another folder tucked inside one. Nothing looks inside a folder-within-a-folder.

Takes `.mp3`, `.ogg`, `.wav`, `.flac`, `.m4a`, `.opus` and `.wma`. No converting, no renaming.

### 7 · Check it worked, before you launch anything

Open the **Local Files** tab. Every folder the app found is listed with a count, and every track is named underneath.

Your files are there, or the app never saw them. That's the whole question answered in one look, with no game running.

### 8 · Start the app first, then XCOM

**In that order, always.** The game reads the app's track list once when it launches, and cannot be made to read it again.

You should hear your music on the main menu. If you don't, [Troubleshooting](Troubleshooting) opens with the two faults that account for nearly all of it.

---

## 🎯 Where it's good, and where it isn't

Read this before you fill every folder — it'll save you an evening.

**The ship and the strategy layer are where this thing sings.** The main menu, the Avenger, the Geoscape, squad select, the post-mission summaries. You linger in those places, the app can tell exactly when you arrive, and it just works.

**Combat works too, but you may get results you didn't ask for.** A firefight isn't you walking into a new room. It's a judgement about what's happening, and the app works that out after the fact. It can land late, or twice, or for a moment of being spotted that came to nothing.

> 🎼 **For combat, we honestly recommend [Music Modding System music packs](https://steamcommunity.com/sharedfiles/filedetails/?id=757398474) instead.** You already need that mod installed, it's already the thing deciding when combat starts, and it doesn't have to go the long way round to say so. Leave `STATE_MISSION_COMBAT/` empty and it takes combat straight back.
>
> Us for the ship, Music Modding System for the shooting. [The longer version, with the reasons](How-it-works#-where-this-works-well-and-where-it-doesnt).

**And pointing music at a particular enemy** — a Chosen, or an Alien Ruler — is **very experimental and genuinely buggy.** It can be missed entirely. [Why, and what to expect](How-it-works#-enemy-type-detection-is-buggy-and-very-experimental).

---

## 📢 Changing the music without leaving the game

You don't have to alt-tab out to change the record. There are two ways in.

### The overlay

A panel that draws over the top of the game. Three ways to open it: press **`Ctrl+Alt+R`**, click the little **`‹`** tab on the right-hand edge of your screen, or pick **Show Overlay** from the tray icon.

It has a station list down one side and four pages:

| Page | What's on it |
|---|---|
| **Tracks** | What's on the station you're looking at |
| **Effects** | Volume and sound, for each part of the game |
| **Addons** | Your music packs — tick them on or off |
| **Options** | The keyboard shortcut, the edge tab, and the tuning sound |

It's a second window from our own app, not something pushed into XCOM. A separate program can't crash the game — worst case, our window dies and the music stops.

> ⚠️ **Borderless windowed only.** That's one of the choices under display mode in XCOM's video options. In exclusive fullscreen the game covers the overlay up, and nothing in a window can draw over that — it's how Windows works, not us being lazy. Borderless costs you nothing in XCOM 2.

### The game's console

The console is a box you can type commands into while the game is running. There are eighteen commands — `XiPodPlay`, `XiPodPause`, `XiPodNext`, `XiPodPrev` and fourteen more.

These work by writing a line into a file the app reads, so they don't care what your display settings say. **That makes them the answer for anyone playing in exclusive fullscreen**, where the overlay can't draw at all.

You'll need `-allowconsole` in your launch options first. Full list: **[Console commands](Console-commands)**.

> **Start the app first, then XCOM.** The commands that *print* lists — your tracks, the parts of the game, the station dial — read a file the app writes, and the game reads that file once at launch. Add a music pack halfway through a session and you won't see it listed until next time.

---

## 🎧 Actually using it

| Page | What's in it |
|---|---|
| **[Features](Features)** | The full tour — Radio Mode, the overlay, effects, music packs, MMS converter, settings for each part of the game |
| **[Troubleshooting](Troubleshooting)** | Two soundtracks at once, dead silence, antivirus panic, known gremlins |
| **[Console commands](Console-commands)** | All eighteen — the fallback for exclusive fullscreen |
| **[Programme a station](The-format-clock)** | Running orders, idents, DJ links — a station with a real shape instead of shuffle |
| **[Making a music pack](Making-a-music-pack)** | The complete handbook: soundtracks, stations, format clocks, DJs, and live battle events |
| **[Stations](Stations)** | Build your own dial — a name, your music, a place in the game, and a DJ if you want one |
| **[FAQ](FAQ)** | Questions that keep coming up |

## 🔧 For the curious

| Page | What's in it |
|---|---|
| **[How it works](How-it-works)** | The two halves, running from source, how the code is laid out |
| **[Building the exe](Building-the-exe)** | Compile it yourself, trust nobody |

## 🔗 Elsewhere

- 📂 Which folder plays where — `music_readme.md`, in your music folder
- ⬇️ [The install pack](https://steamcommunity.com/workshop/filedetails/?id=3801328303) — all three items in one subscribe
- ⬇️ [The app's zip on Google Drive](https://drive.google.com/drive/folders/1ALThBR63ANKujNiqlUrygeqxSCVFXRHA) — the fallback, and where the app's own updater looks
- 📻 [Resistance Radio Remade (XIPOD)](https://steamcommunity.com/sharedfiles/filedetails/?id=3803922248) — the flagship 8-station radio overhaul with auto-assigned DJs
- 📻 [The music pack collection](https://steamcommunity.com/workshop/filedetails/?id=3785517540) — the packs we've put out, in one place
- 🐛 [Report a bug](https://github.com/emzakit/xcom_ame_readme/issues)

---

## 📻 Who's actually talking to you

The **Comms Log** tab inside the app isn't a status readout. It's the broadcast.

| | |
|---|---|
| **SHEN** | Gets you through setup, and tells you the truth when something's genuinely on fire. She knows you're listening. |
| **JAX** | On the decks. Tracks, playlists, what's queued next. |
| **SILO** | On the wire. The signal, the world outside, whether ADVENT's found the van yet. |

JAX and SILO have **no idea anyone from XCOM is tuned in.** As far as they know, it's just the two of them and an audience of nobody. If the log reads like they're bickering with each other, that's the intended broadcast, not a bug.

> Fancy a different crew entirely? Every line lives in one file you can edit inside the app folder — `helpers/dialogue.json`. Sack the lot and write your own. Go on, we won't stop you.
