# 🔧 When the signal goes bad

**Something's wrong and you want it fixed.** Take a breath — it's almost always one of about six things, and the first one on this list causes most of them.

Find your problem below and jump straight to it.

- [Music plays over cinematics](#-music-plays-over-cinematics) ← **start here**
- [Two soundtracks at once](#-two-soundtracks-at-once)
- [The app says "Waiting for XCOM..."](#-the-app-says-waiting-for-xcom-while-youre-clearly-playing)
- [No music at all](#-no-music-at-all)
- [Only ONE part of the game has music](#-only-one-part-of-the-game-has-music--everything-else-is-silent)
- [Some of my music never plays, and the rest is fine](#-some-of-my-music-never-plays-and-the-rest-is-fine)
- [My DJ is on air and playing nothing](#-my-dj-is-on-air-and-playing-nothing)
- [The room effect doesn't do anything](#-the-room-effect-doesnt-do-anything)
- [A music pack isn't showing up](#-a-music-pack-isnt-showing-up)
- [I disabled the mod and now there's no music](#-i-disabled-the-mod-and-now-theres-no-music)
- [The app closes on its own](#-the-app-closes-on-its-own)
- [The Test Bench is still armed](#-the-test-bench-is-still-armed)
- [The overlay won't open over the game](#-the-overlay-wont-open-over-the-game)
- [A hotkey does nothing](#-a-hotkey-does-nothing)
- [Tactical transitions & combat music](#-tactical-transitions--combat-music)
- [Known issues](#-known-issues)
- [Flagged as a virus?](#-flagged-as-a-virus)
- [Reporting a bug](#-reporting-a-bug)

---

## 🎬 Music plays over cinematics

**Add `-forcelogflush` to XCOM 2's launch options.** Launch options are the extra settings you give the game before it starts.

This one is required, and it's easily the number one cause of odd timing. If you read nothing else on this page, read this bit.

> 💡 **The app can do this for you.** Open it and look just above the Radio Mode button. There's a line that turns **red** the moment the setting is missing, with a **Fix it** button next to it. On the Alternative Mod Launcher it's one click, and it backs your settings up first.

<details open>
<summary><b>Click to expand setup instructions for Steam & AML</b></summary>

### In Steam

1. Open your Steam library and right-click **XCOM 2**.
2. Choose **Properties**, then **General**.
3. Type `-forcelogflush` into the **Launch Options** box at the bottom.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_inst_forceflush_xcom_launcher_01.png" alt="Right-click XCOM 2 in your Steam library and choose Properties" width="440">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_inst_forceflush_xcom_launcher_02.png" alt="Type -forcelogflush into the Launch Options box" width="620">
</p>

### In the Alternative Mod Launcher

1. Open **Options → Settings**.
2. Find the **Active arguments** box.
3. Add `-forcelogflush` on the **end** of what's already in there.

> ⚠️ **Don't wipe out the rest of that box to make room.** Those other settings are all doing a job. Delete them and you swap one problem for several new ones.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_inst_forceflush_aml_launcher_01.png" alt="AML Options menu, Settings" width="440">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_inst_forceflush_aml_launcher_02.png" alt="-forcelogflush added to the end of the Active arguments field" width="620">
</p>

*Using some other launcher? Same idea. Find its box of startup settings and add it on the end.*

### 🤔 Why this is even a problem

The app works out where you are in the game by **reading the game's own log file** — a running text file XCOM writes as it plays. That's SILO sat there with headphones on, listening in on XCOM's radio chatter and shouting "they're on the ship!" through to JAX the second he hears it.

The snag: XCOM doesn't write that log as it goes. It saves the lines up and writes them out in batches.

And a cinematic writes *nothing at all* while it plays — so nothing comes along to push the saved-up lines out. "A cinematic started" can turn up **27 seconds late**, long after the film has finished and the music has ruined the moment.

`-forcelogflush` makes the game write each line the instant it happens. That's the entire trick.

</details>

---

## 🔊 Two soundtracks at once

<details>
<summary><b>Click to expand troubleshooting steps</b></summary>

Two DJs, one microphone, neither backing down. Easy to fix — work down this list:

1. **Look in the comms log for "Can't find the installed Anarchy Music Engine mod folder".**
   That message means the app doesn't know where the mod lives, so it can't quieten anything. Open the **Options** tab and set the **Workshop Folder** — that's where it looks.
   Didn't install the mod from the Workshop? If you built it yourself in ModBuddy, or copied it in by hand, set **XiPod Folder Override** to point straight at the mod folder instead.
2. **Remember that switching a part of the game on or off needs a game restart.**
   XCOM reads its settings once, when it starts, and won't be told otherwise. Somewhere you've just switched on won't go quiet until the next session.
3. **Running a music pack alongside this?**
   See [Known issues](#-known-issues). You and the pack can still clash somewhere you've both got switched on.

</details>

---

## ⏳ The app says "Waiting for XCOM..." while you're clearly playing

<details>
<summary><b>Click to expand diagnosis & log file paths</b></summary>

That label means one specific thing: **the app has not received a single message from the game.** It isn't guessing or being slow — nothing has arrived.

The app doesn't talk to XCOM directly. The mod writes a line into the game's log file every time you move somewhere else, and the app watches that file. So there are only two possibilities: **nobody is writing those lines**, or **the app is watching the wrong file**.

### One test settles it

Open your `Launch.log` in Notepad and search it for `XIPOD:`. The file lives here:
```
%USERPROFILE%\Documents\my games\XCOM2 War of the Chosen\XComGame\Logs\Launch.log
```
Then follow whichever of the two answers you got:

### ✅ Lines beginning `XIPOD:` are in there
The mod is working perfectly. **The app is reading a different file.**
Open the **Options** tab and set **XCOM 2 Log File** to the folder you just found that file in. The browse button asks for the *Logs folder*, not the file itself — on a fresh install `Launch.log` doesn't exist yet, and you can't pick a file that isn't there.

**The usual culprit is OneDrive.** It moves your Documents folder, which leaves you with two `my games` folders that look identical:
```
C:\Users\You\Documents\my games\...
C:\Users\You\OneDrive\Documents\my games\...
```
The game writes to one, the app was looking at the other. Use whichever one you just found the `XIPOD:` lines in.

### ❌ No `XIPOD:` lines anywhere
The mod isn't loading, so nothing is reporting anything.
1. **Is the mod subscribed *and* switched on?** Subscribing isn't enough — it also has to be ticked in your launcher's mod list.
2. **Is [Music Modding System](https://steamcommunity.com/workshop/filedetails/?id=757398474) subscribed and switched on?** Required, always.
3. **Did the game actually load mods this session?** Hitting Steam's "Play" button with the wrong launcher selected skips them entirely.

</details>

---

## 🔇 No music at all

<details>
<summary><b>Click to expand 7-point checklist</b></summary>

Work down this list:

> 🪓 **Cut the problem in half first — it takes one click.** Open the **Local Files** tab. It lists every folder the app found, with a count on each and every track named underneath.
> * **Your tracks are listed:** The app has them. The fault is further along: that folder's on/off switch, its volume, or the game never telling the app where you are.
> * **Your tracks aren't listed:** The app has never seen them: wrong folder, or files tucked inside a subfolder-within-a-subfolder.

1. **Is Music Modding System installed and switched on?** Anarchy Music Engine is an **add-on to [Music Modding System](https://steamcommunity.com/workshop/filedetails/?id=757398474), not a replacement for it.** That mod is what actually quietens the game's own music. Nothing here works without it.
2. **Is the Anarchy Music Engine mod subscribed and switched on?** That half makes no sound of its own — its only job is telling the app where you are in the game.
3. **Is the desktop app actually running?** Check the system tray.
4. **Are there any files in the folder for that part of the game?** An empty folder means "leave this one alone", so Music Modding System or default music takes it over.
5. **Is that part of the game switched on?** The seven on/off switches are down the left of the main window — they take effect on the **next** game launch.
6. **Is XCOM's Music volume sitting at 0?** That silences Music Modding System and every pack too. Turn it back up.
7. **Ask the game what it thinks you have.** Open XCOM's console and type `XiPodStates`. It lists every track the app found.

</details>

---

## 🔕 Only ONE part of the game has music — everything else is silent

<details>
<summary><b>Click to expand state toggles explanation</b></summary>

If the Avenger plays and the Geoscape doesn't, or one screen works and six don't:

**That part of the game is switched off.**

Each of the seven parts has its own on/off switch. Switched off means *"leave this one alone"* — the app deliberately stands down and lets XCOM's own music play there. That is a feature, and it is easy to turn on by accident while you're trying things out.

> 🧑‍🔧 **This caught us out during development.** Six of seven were switched off, hearing nothing but the Avenger, spending an entire evening convinced a music pack was broken. The pack was fine. It happens to everyone, which is why this section exists.

**How to tell in five seconds:** Look at the comms log when you arrive on a silent screen. A switched-off screen says so twice:
```
JAX: Faders down on state_geoscape. Not our shift.
'state_geoscape' is switched OFF, so XCOM's own music plays there and
nothing of yours will. Turn it back on with the screen's tick box in
Effects, or in the mod's settings in-game.
```
Tick the screen back on (down the left of the main window) and restart XCOM.

</details>

---

## 📁 Some of my music never plays, and the rest is fine

<details>
<summary><b>Click to expand folder nesting rules</b></summary>

Almost always this: **those tracks are in a folder inside a folder.**

Only the `STATE_` folders play by themselves, and only when they sit directly in your music folder. One track in `STATE_MISSION_COMBAT/` and three in `STATE_MISSION_COMBAT/heavy/` means one track plays. The other three aren't looked at unless you write a format clock.

The Local Files tab will show *1 track* where you expected four.

**Two ways to fix it:**
* **Move the tracks up a level**, into the `STATE_` folder itself.
* **Point a format clock at the inner folder** in your `xipod_settings.json` and give it any name you like. See [Making a music pack → The Format Clock](Making-a-music-pack#-the-format-clock-deep-dive).

</details>

---

## 🎙️ My DJ is on air and playing nothing

<details>
<summary><b>Click to expand DJ log messages & fixes</b></summary>

Look in the comms log:
* **"that folder is not there"** — folder moved, renamed, or on an unplugged drive. Point it at something real and hit Save & Rescan.
* **"that folder holds no music"** — folder exists, but holds no audio files.
* **"none of the N records in it reached that screen — another folder already has those filenames"** — the app only ever plays **one** copy of a song to prevent duplicate spam. When the same filename turns up in both a `STATE_` folder and the station's folder, the `STATE_` copy is kept.
  - **The fix:** point the station at the folder that part of the game already uses, or at a folder of genuinely different music.

</details>

---

## 🏛️ The room effect doesn't do anything

<details>
<summary><b>Click to expand Impulse response (IR) setup</b></summary>

**A room only plays if you pick one.** Go to **Effects** → the tab for that part of the game → **Which room**.

It starts on **Off**. The app doesn't choose a room for you, and doesn't ship one either (due to building impulse response copyright).
Drop `.wav`, `.aiff`, `.aif` or `.flac` room recordings into the `impulses` folder beside the app and they'll turn up in the list.

</details>

---

## 📦 A music pack isn't showing up

<details>
<summary><b>Click to expand pack discovery steps</b></summary>

1. **Press Refresh** on the **Addons** tab.
2. **Read the pack's card.** If it says **Scores: nothing usable**, the pack has no audio mapped to valid game states.
3. **Check Options → Workshop Folder** to make sure the app knows where Steam downloads mods.
4. **Dropped into your music folder?** It needs a folder of its own, sitting *alongside* your music folders — not *inside* one.
5. **Pack needs an `"id"` line** in `xipod_settings.json` (1 to 64 alphanumeric characters, `-` or `_`).
6. **Template folders are ignored:** Folders marked with `"template": true` (such as the shipped starter template) are intentionally hidden from the playable addons list.

</details>

---

## 🚪 I disabled the mod and now there's no music

<details>
<summary><b>Click to expand cleanup steps</b></summary>

The mod's gone, but the settings that told the game to go quiet are still lying around.
* **In AML:** Tools → **Clean mods**.
* **By hand:** Open `XComModOptions.ini` in `\my games\XCOM2 War of the Chosen\XComGame\Config`, remove **AnarchyME** from `ActiveMods`, save, and launch.

</details>

---

## 💨 The app closes on its own

<details>
<summary><b>Click to expand exit triggers</b></summary>

By default, **Close me when XCOM closes** is ticked. When both the game and launcher exit, the app shuts down cleanly.
Untick that box down the left of the main window if you launch XCOM multiple times in a session.
If the app crashes unexpectedly, inspect the log at **`%TEMP%\anarchyme_crash.log`**.

</details>

---

## 🧪 The Test Bench is still armed

<details>
<summary><b>Click to expand Test Bench status</b></summary>

The **Test Bench** writes real log lines into a mock log (`xipod_test.log`) so you can audition packs without launching XCOM.
While armed, the tab turns **red** with a ✖, and the app ignores real game events.
Click **Disarm** or restart the app to return to live game monitoring.

</details>

---

## 📡 The overlay won't open over the game

The overlay is a second window drawn by the desktop app, not by XCOM. Three ways in: **Ctrl+Alt+R**, the thin **`‹`** tab on the right screen edge, or the tray icon → **Show Overlay**.

**If nothing appears when you're in the game, it's almost certainly your display mode:**
> The overlay only shows over XCOM in borderless-windowed mode. In exclusive fullscreen the game covers it.

Switch XCOM to borderless windowed and it's there.
*(If you must stay in exclusive fullscreen, **Ctrl+Alt+P**, **Ctrl+Alt+N**, and **Ctrl+Alt+B** still work globally!)*

---

## ⌨️ A hotkey does nothing

<details>
<summary><b>Click to expand hotkey conflicts & configuration</b></summary>

Windows allows only one program to register a given global shortcut. If another app has claimed **Ctrl+Alt+R**, the comms log will note the collision at startup.
Custom shortcuts can be edited in `xipod_config.json` beside the app.

</details>

---

## ⚔️ Tactical transitions & combat music

Tactical transitions — shifting from quiet stealth exploration (`STATE_MISSION_EXPLORE`) into full-blown combat (`STATE_MISSION_COMBAT`), through to cinematics and the victory/defeat stings — are fully integrated and solid.

**How the engine tracks tactical flow:**
1. When your squad deploys, exploration music begins.
2. The moment a pod activates or shots are traded, Music Modding System and the game log signal combat, and Anarchy Music Engine transitions to your combat tracks with clean crossfading.
3. If you have `-forcelogflush` set in your launch arguments, this transition happens immediately. If that argument is missing, the log lines can arrive late, causing a noticeable delay between entering combat and the music picking up.

> 🎼 **Coexisting with other music mods:**
> If you have existing Music Modding System packs active, Anarchy Music Engine coordinates cleanly. If you prefer to let another music pack score combat while Anarchy Music Engine scores the Avenger and Geoscape, simply leave your `STATE_MISSION_COMBAT` folder empty or toggle that state off in the app.

**Pointing music at specific enemies (Chosen or Alien Rulers):**
Music can be mapped to specific encounters via format clocks (see [Making a music pack → Scoring the battlefield](Making-a-music-pack#-scoring-the-battlefield)). The engine checks battlefield presence twice a second. If a Chosen enters the map, the station mapped to that Chosen will take over.

---

## 🐛 Known issues

<details>
<summary><b>Click to expand known edge cases</b></summary>

- **Two packs claiming the same state:** When two packs both provide music for the same screen, XCOM shuffles their contents together in proportion to their track counts. Toggle one off in the **Addons** tab if you prefer one exclusively.
- **Delayed tactical transitions if log flushing is off:** If you haven't added `-forcelogflush` to your XCOM launch options, combat transitions can lag behind the action while Windows buffers log writes.
- **Mid-fight Chosen changes:** The engine selects music when a game state changes. If a Chosen teleports in during active combat, the music refreshes when you move state or when the next track cue initiates.

</details>

---

## 🛡️ Flagged as a virus?

<details open>
<summary><b>False Positive Explanation & Checksum Verification</b></summary>

**It's a false alarm.**

The app is packaged with [Nuitka](https://nuitka.net/), which compiles Python and its dependencies into a standalone executable. Translated: it looks like a Sectoid in a trenchcoat — technically suspicious behavior to heuristic virus scanners, but completely harmless.

You can inspect the code yourself — it ships with the project in `src/`, or check the official Google Drive archive:
- 🔎 **[Scanned by 70+ antivirus engines](https://github.com/emzakit/xcom_ame_readme/wiki/Changelog)** — clean reports for every release.
- 📖 **Read the code** — inspect every line in `src/`.
- 🔨 **[Build it yourself](Building-the-exe)** from source.

**Verify your download checksum:**
Open PowerShell in your app folder and run:
```powershell
Get-FileHash .\AnarchyME.exe -Algorithm SHA256
```
Compare the resulting hash against the official checksums published on the **[Changelog page](https://github.com/emzakit/xcom_ame_readme/wiki/Changelog)**.

</details>

---

## 📮 Reporting a bug

**Get in touch through the Steam Workshop page** and provide:
- 📋 **The comms log** from the **Comms Log** tab.
- 📄 **Your `Launch.log`** from `Documents\my games\XCOM2 War of the Chosen\XComGame\Logs\`.
- 💥 **`%TEMP%\anarchyme_crash.log`** if a crash occurred.
- 🎯 Where you were in the game and what you expected to hear.
