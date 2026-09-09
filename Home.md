# 📡 Anarchy Music Engine — the station manual

**Frequency found.** Well done. It's coming out of a van somewhere in the Wilderness, run by two people with no business operating broadcast equipment and even less business staying alive this long.

This wiki covers everything past *"download it and run the exe."* Brand new here? Start with the **[Features](Features)** page — it's the whole tour.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_main_menu.png" alt="The app's window: the playback controls and one on/off switch per part of the game down the left, the eight-tab settings panel filling the rest" width="720">
</p>

---

## ⏱️ The two-minute version

**1.** Subscribe to the **[Anarchy Music Engine mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3796844123)** *and* **[Music Modding System](https://steamcommunity.com/workshop/filedetails/?id=757398474)**.

> Both, not one. Music Modding System mutes the game's own soundtrack; we fill the silence with yours. Neither does the other's job.

**2.** Add **`-forcelogflush`** to XCOM 2's launch options — the box where you type extra options for the game before it starts.

> *Steam → right-click XCOM 2 → Properties → Launch Options.*
> On the **[Alternative Mod Launcher](https://github.com/X2CommunityCore/xcom2-launcher)**? *Options → Settings → Active arguments*, tacked onto the **end** of what's already sitting there.
> Skip it and your music talks straight over every cinematic — [here's the why](Troubleshooting#-music-plays-over-cinematics).
>
> **You don't have to do it blind any more.** The app checks your launcher and says on the main window whether the option is there. If it isn't, and you're on the AML, there's a **Fix it** button beside the line — it backs up your `settings.json` first and changes nothing else.

**3.** [Download the app](https://drive.google.com/drive/folders/1ALThBR63ANKujNiqlUrygeqxSCVFXRHA), unzip it anywhere, **run the exe.**

> No wizard. The settings panel is open down the right-hand side from the moment it starts, and it opens on the **Options** tab so a half-finished setup is the first thing you see. Set your **Game Launcher / AML** at the top, press **Find my paths**, and it works most of the rest out from there. Anything it can't, it marks in red on the box that fixes it.

**4.** Drop your music into the folders it builds for you. Done. *Vigilo Confido.*

---

## 🎬 From a zip to music playing

The four steps above in full, for anyone who'd rather not guess. It's about ten minutes, most of which is Steam downloading things.

**1 · Subscribe to both mods and let Steam fetch them.** Tick both in whatever launcher you use — subscribing on its own isn't enough, they have to be *enabled* as well.

**2 · Unzip the app anywhere you like** and run `AnarchyME.exe`. Its own folder is fine; it doesn't want to live next to XCOM and it doesn't install anything.

> Antivirus stopped you? [That's a false alarm and here's the honest reason why](Troubleshooting#-flagged-as-a-virus).

**3 · The panel opens on the Options tab.** Set **Game Launcher / AML** — `XCom2.exe`, or your mod launcher — then press **Find my paths**. That one answer gets it the Workshop folder, the log folder, the game settings folder and the addon testing folder, and it drops a music folder beside the app to start you off. It never overwrites a box you filled in yourself. A box it couldn't work out goes **red**; a good one goes **green**. The title bar carries a red line until none are red.

**4 · Point Music Library Folder wherever you want your tracks to live** if the one it picked isn't where you want it. Then press **Create JSON File** underneath that box: it builds the `STATE_` folders for you and writes a starter settings file into the folder. Pressing it twice is harmless — it never overwrites.

**5 · Put music in them.** Start with `STATE_AVENGER/` and `STATE_SHELL_MENU/` — the ship and the main menu. They're the two you'll hear first and the two this app is best at. Any of `.mp3` `.ogg` `.wav` `.flac` `.m4a` `.opus` `.wma`, sitting directly in the folder — **not inside another folder**, because nothing looks in one.

**6 · Check it worked, before you launch anything.** Open the **Local Files** tab. Every folder the app found is listed with a count, and every track named underneath. Your files are there, or the app never saw them — and that's the whole question answered in one look, with no game running.

**7 · Start the app first, then XCOM.** In that order, always: the game reads the app's track list once at launch and cannot be made to read it again.

**8 · You should hear your music on the main menu.** If you don't, [Troubleshooting](Troubleshooting) opens with the two faults that account for nearly all of it.

---

## 🎯 Where it's good, and where it isn't

Read this before you fill every folder, because it'll save you an evening.

**The Avenger and the strategy layer are where this thing sings.** The main
menu, the ship, the Geoscape, squad select, the post-mission summaries. You
linger there, the app can tell exactly when you arrive, and it just works.

**Combat and the tactical layer work too — but you may get results you didn't
ask for.** A firefight isn't you walking into somewhere new. It's a judgement
about what's happening, and we're working that out from a log file after the
fact. It can land late, or twice, or for a concealment break that came to
nothing.

> 🎼 **For combat, we honestly recommend using [Music Modding System music
> packs](https://steamcommunity.com/sharedfiles/filedetails/?id=757398474)
> instead.** You already need Music Modding System installed, it's already the
> thing deciding when combat starts, and it doesn't have to go via a log file to
> say so. Leave `STATE_MISSION_COMBAT/` empty and it takes combat straight back.
>
> Us for the ship, Music Modding System for the shooting. [The longer version,
> with the reasons](How-it-works#-where-this-works-well-and-where-it-doesnt).

And **spotting which enemy you're facing** — pointing music at a Chosen or an
Alien Ruler — is **very experimental and genuinely buggy.** It can be missed.
[Why, and what to
expect](How-it-works#-enemy-type-detection-is-buggy-and-very-experimental).

---

## 📢 It reaches into the game

You don't have to alt-tab out to change the record.

**The overlay** — `Ctrl+Alt+R`, or the little **`‹`** tab on the right-hand edge of your screen, or **Show Overlay** on the tray icon. Stations down one side, and four pages: **Tracks** *(the chosen station's track list)*, **Effects** *(volume, sound and effects for each part of the game)*, **Addons** *(your music packs — tick them on or off the dial)* and **Options** *(the keyboard shortcut, the edge tab and the tuning sting)*. It's a second window from our own exe, not code pushed into XCOM — a separate program can't crash the game. Worst case, our window dies and the music stops.

> **⚠️ Borderless-windowed only.** That's one of the choices under display mode in XCOM's video options. The app's own words: *"The overlay only shows over XCOM in borderless-windowed mode. In exclusive fullscreen the game covers it."* Nothing in a window can draw over exclusive fullscreen — that's how Windows works, not us being lazy. Borderless costs you nothing in XCOM 2.

**The console** — `XiPodPlay`, `XiPodPause`, `XiPodNext`, `XiPodPrev` and fourteen others, typed straight into XCOM's console — the box you can type commands into while the game is running. These travel by log file, so they don't care what your display settings say — which makes them the answer for anyone in **exclusive fullscreen**, where the overlay can't draw at all. Full reference: **[Console commands](Console-commands)**. You'll need `-allowconsole` in your launch options first, and the version of the mod you've actually got installed decides which of them exist.

> **Start the app first, then XCOM.** The commands that *print* things — the track list, the places in the game, the station dial — read a file the app writes. Straight from the mod's own mouth: *"The game reads that list once, when it launches, and cannot be made to re-read it."* Add a pack mid-session and you won't see it listed until next time you load in.

---

## 🎧 Actually using it

| Page | What's in it |
|---|---|
| **[Features](Features)** | The full tour — Radio Mode, the overlay, effects, addons, settings for each part of the game |
| **[Troubleshooting](Troubleshooting)** | Two soundtracks at once, dead silence, antivirus panic, known gremlins |
| **[Console commands](Console-commands)** | All eighteen, every option, every value they take — the fallback for exclusive fullscreen |
| **[Programme a station](The-format-clock)** | Running orders, idents, host links — a station with a real shape instead of shuffle |
| **[Making a music pack](Making-a-music-pack)** | Build your own pack and put it on the Workshop |
| **[Stations](Stations)** | Build your own dial — a name, your music, a place in the game, and a DJ if you want one |
| **[FAQ](FAQ)** | The questions that keep coming up |

## 🔧 For the curious

| Page | What's in it |
|---|---|
| **[How it works](How-it-works)** | The two halves, running from source, how the code is laid out |
| **[Building the exe](Building-the-exe)** | Compile it yourself, trust nobody |

## 🔗 Elsewhere

- 📂 Which folder plays where — `music_readme.md`, in your music folder
- ⬇️ [Latest release](https://drive.google.com/drive/folders/1ALThBR63ANKujNiqlUrygeqxSCVFXRHA)
- 🎮 [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3796844123)
- 🐛 [Report a bug](https://github.com/emzakit/xcom_ame_readme/issues)
- 🐛 Something's broken — see [Troubleshooting](Troubleshooting)

---

## 📻 Who's actually talking to you

The **Comms Log** tab inside the app isn't a status readout. It's the broadcast.

| | |
|---|---|
| **SHEN** | Gets you through setup and tells you the truth when something's genuinely on fire. She knows you're listening. |
| **JAX** | On the decks. Tracks, playlists, what's queued next. |
| **SILO** | On the wire. The signal, the world outside, whether ADVENT's found the van yet. |

JAX and SILO have **no idea anyone from XCOM is tuned in.** As far as they know, it's just the two of them and an audience of nobody. If the log reads like they're bickering with each other, that's the intended broadcast, not a bug.

> Fancy a different crew entirely? Every line lives in one file you can edit inside the app folder. Sack the lot and write your own. Go on, we won't stop you.
