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
- [An update didn't seem to do anything](#-an-update-didnt-seem-to-do-anything)
- [Tactical is rough](#-tactical-is-rough)
- [Known issues](#-known-issues)
- [Flagged as a virus?](#-flagged-as-a-virus)
- [Reporting a bug](#-reporting-a-bug)

---

## 🎬 Music plays over cinematics

**Add `-forcelogflush` to XCOM 2's launch options.** Launch options are the extra settings you give the game before it starts.

This one is required, and it's easily the number one cause of odd timing. If you read nothing else on this page, read this bit.

> 💡 **The app can do this for you.** Open it and look just above the Radio Mode button. There's a line that turns **red** the moment the setting is missing, with a **Fix it** button next to it. On the Alternative Mod Launcher it's one click, and it backs your settings up first.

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

*The cost: XCOM writes to your disk a bit more often. If you notice new stuttering mid-mission, take it back out and tell me.*

---

## 🔊 Two soundtracks at once

Two DJs, one microphone, neither backing down. Easy to fix — work down this list.

**1 · Look in the comms log for "Can't find the installed Anarchy Music Engine mod folder".**

That message means the app doesn't know where the mod lives, so it can't quieten anything. Open the **Options** tab and set the **Workshop Folder** — that's where it looks.

Didn't install the mod from the Workshop? If you built it yourself in ModBuddy, or copied it in by hand, set **XiPod Folder Override** to point straight at the mod folder instead.

*This is about the **mod**, not a music pack. Packs need none of this.*

**2 · Remember that switching a part of the game on or off needs a game restart.**

XCOM reads its settings once, when it starts, and won't be told otherwise — like a briefing that flatly refuses to update mid-mission. Somewhere you've just switched on won't go quiet until the next session.

**3 · Running a music pack alongside this?**

See [Known issues](#-known-issues). You and the pack can still clash somewhere you've both got switched on.

---

## ⏳ The app says "Waiting for XCOM..." while you're clearly playing

That label means one specific thing: **the app has not received a single message from the game.** It isn't guessing or being slow — nothing has arrived.

The app doesn't talk to XCOM directly. The mod writes a line into the game's log file every time you move somewhere else, and the app watches that file. So there are only two possibilities: **nobody is writing those lines**, or **the app is watching the wrong file**.

### One test settles it

Open your `Launch.log` in Notepad and search it for `XIPOD:`. The file lives here:

```
%USERPROFILE%\Documents\my games\XCOM2 War of the Chosen\XComGame\Logs\Launch.log
```

Then follow whichever of the two answers you got.

### ✅ Lines beginning `XIPOD:` are in there

The mod is working perfectly. **The app is reading a different file.**

Open the **Options** tab and set **XCOM 2 Log File** to the folder you just found that file in. The browse button asks for the *Logs folder*, not the file itself — on a fresh install `Launch.log` doesn't exist yet, and you can't pick a file that isn't there.

**The usual culprit is OneDrive.** It moves your Documents folder, which leaves you with two `my games` folders that look identical:

```
C:\Users\You\Documents\my games\...
C:\Users\You\OneDrive\Documents\my games\...
```

The game writes to one, the app was looking at the other. Use whichever one you just found the `XIPOD:` lines in.

Also worth checking:

- **Are you playing plain XCOM 2 rather than War of the Chosen?** The mod is War of the Chosen only, and the two games keep separate log folders. `XCOM2 War of the Chosen` is the one you want.
- **Do you have more than one XCOM installed?** Or a launcher pointed at a different game folder? Either does the same thing.

### ❌ No `XIPOD:` lines anywhere

The mod isn't loading, so nothing is reporting anything.

1. **Is the mod subscribed *and* switched on?** Subscribing isn't enough — it also has to be ticked in your launcher's mod list.
2. **Is [Music Modding System](https://steamcommunity.com/workshop/filedetails/?id=757398474) subscribed and switched on?** Required, always.
3. **Did the game actually load mods this session?** Hitting Steam's "Play" button with the wrong launcher selected skips them entirely.

### Still says "Waiting", and the lines are definitely there

**Add `-forcelogflush` to your launch options.** Without it XCOM saves the log up and writes it in batches, so moving from one part of the game to another can take twenty-plus seconds to show up — long enough that a quick look makes it seem like nothing is happening at all. It's also the single most-skipped setup step. [Here's how to set it](#-music-plays-over-cinematics).

**And check the Test Bench tab isn't armed.** While it is, the app is deliberately reading a pretend log instead of XCOM's, and will keep doing so until you disarm it. See [The Test Bench is still armed](#-the-test-bench-is-still-armed).

> **There's no in-game settings menu any more.** The old Mod Config Menu page is gone, along with the extra files it needed. Its controls live in the in-game overlay now (**Ctrl+Alt+R**), and the console has the rest. None of that affects whether your music plays.

---

## 🔇 No music at all

Work down this list. It's nearly always number 1 or number 4.

> **Does the app say "Waiting for XCOM..."?** Then start with [that section above](#-the-app-says-waiting-for-xcom-while-youre-clearly-playing) instead — it's a different fault with a different fix.

> 🪓 **Cut the problem in half first — it takes one click.** Open the **Local Files** tab. It lists every folder the app found, with a count on each and every track named underneath.
>
> * **Your tracks are listed.** The app has them. Nothing below number 4 is your problem — the fault is further along: that folder's on/off switch, its volume, or the game never telling the app where you are.
> * **Your tracks aren't listed.** The app has never seen them. That's numbers 3 and 4 on this list — wrong folder, or files tucked inside a folder-within-a-folder — and you can fix it without launching XCOM at all.

1. **Is Music Modding System installed and switched on?** Anarchy Music Engine is an **add-on to [Music Modding System](https://steamcommunity.com/workshop/filedetails/?id=757398474), not a replacement for it.** That mod is what actually quietens the game's own music. Nothing here works without it. Nothing at all.
2. **Is the Anarchy Music Engine mod subscribed and switched on?** That half makes no sound of its own — its only job is telling the app where you are in the game. You need both halves.
3. **Is the desktop app actually running?** It hides in the system tray, and it's easy to lose track of.
4. **Are there any files in the folder for that part of the game?** An empty folder means "leave this one alone", so Music Modding System or the game's own music takes it over.
5. **Is that part of the game switched on?** The seven on/off switches are down the left of the main window — and remember, they only take effect on the **next** game launch.
6. **Is XCOM's Music volume sitting at 0?** That was the old advice, and it silences Music Modding System and every pack too. Turn it back up.
7. **Ask the game what it thinks you have.** Open XCOM's console and type `XiPodStates`. It lists every track the app found, under the part of the game it plays in — so an empty one is your answer in a single line. Type `XiPod` on its own to print every command there is.

> ⚠️ **Start the app first, then XCOM.** That track list is handed over once, when the game launches, and can't be handed over again. If `XiPodStates` says there's no list, that's usually all this is — and it says so itself.

Still nothing? **The comms log will usually tell you exactly why.** JAX is remarkably vocal about having nothing queued to play.

---

## 🔕 Only ONE part of the game has music — everything else is silent

If the Avenger plays and the Geoscape doesn't, or one screen works and six
don't, this is almost certainly it, and it is not a fault:

**That part of the game is switched off.**

Each of the seven parts has its own on/off switch. Switched off means *"leave
this one alone"* — the app deliberately stands down and lets XCOM's own music
play there. That is a feature, and it is easy to turn on by accident while
you're trying things out.

> 🧑‍🔧 **This caught the person who wrote the app.** He had six of seven
> switched off, heard nothing but the Avenger, and spent an evening convinced a
> music pack was broken. The pack was fine. If it can happen to him it can
> happen to anyone, which is why this section exists.

**How to tell in five seconds.** Look at the comms log when you arrive on a
silent screen. A switched-off screen says so twice:

```
JAX: Faders down on state_geoscape. Not our shift.
'state_geoscape' is switched OFF, so XCOM's own music plays there and
nothing of yours will. Turn it back on with the screen's tick box in
Effects, or in the mod's settings in-game.
```

That second line names the screen and the cure. If you see it, you've found
your answer.

**How to fix it.** Tick the screen back on — the seven switches are down the
left of the main window, and the same switches are in the mod's settings
in-game. Then restart XCOM, because the list is handed over at launch.

> **This is not the same as an empty folder.** An empty folder says *"I have
> nothing for this screen"* and the log says `No tape for state_geoscape`. A
> switched-off screen says *"don't play here at all"* — and it stays silent
> even when the folder is full, which is what makes it so confusing.

---

## 📁 Some of my music never plays, and the rest is fine

Almost always this: **those tracks are in a folder inside a folder.**

Only the `STATE_` folders play by themselves, and only when they sit directly in your music folder. One track in `STATE_MISSION_COMBAT/` and three in `STATE_MISSION_COMBAT/heavy/` means one track plays. The other three aren't broken and aren't hidden — nothing is looking in there.

**The Local Files tab shows you this directly.** That folder will say *1 track* where you expected four, and the three in the inner folder are named nowhere on the page, because as far as the app is concerned they don't exist.

**The comms log names the folders too**, once per scan:

```
Music nothing will ever reach — 2 folder(s): STATE_MISSION_COMBAT/heavy, chosen.
Only the STATE_ folders play on their own, and only at the top level. Move the
tracks into one of those, or point a station at the folder in
xipod_settings.json and call it whatever you like.
```

Two ways to fix it, both fine:

* **Move the tracks up a level**, into the `STATE_` folder itself.
* **Point a station at the inner folder** in your `xipod_settings.json` and give it any name you like. That's [how you build your own station](The-format-clock), and it's how you'd make a "heavy combat" station on purpose.

Folders the app already knows about are never named here: the `STATE_` folders, anything one of your own stations points at, and an installed pack. Empty folders are skipped too.

---

## 🎙️ My DJ is on air and playing nothing

Look in the comms log. It names the DJ, where it was meant to play, the folder, and which of three things went wrong:

* **"that folder is not there"** — the folder has moved, been renamed, or is on a drive that isn't plugged in. Point it at something real and hit Save & Rescan.
* **"that folder holds no music"** — the folder exists, but there's no music it can play in there.
* **"none of the N records in it reached that screen — another folder already has those filenames"** — this one looks like a bug and isn't. Read on.

**That last one happens when you copy your music into a second folder for the station.** The app only ever plays **one** copy of a song, so you don't hear the same track twice as often as everything else. When the same filename turns up in both a `STATE_` folder and the station's folder, the `STATE_` copy is the one it keeps — which leaves the station with nothing.

**The fix:** point the station at the folder that part of the game already uses, or at a folder of genuinely different music. Either works.

> **The log line still says "Assign DJ" at the front.** The message hasn't caught up with the tab's name. It's the **Stations** tab.

Full details on the [Stations page](Stations).

---

## 🏛️ The room effect doesn't do anything

**A room only plays if you pick one.** Go to **Effects** → the tab for that part of the game → **Which room**.

It starts on **Off**, and Off is what a fresh install gets. The app doesn't choose a room for you, and doesn't ship one either.

* **The dropdown is empty.** You've got no room recordings. We ship none, because a room recording is somebody's recording of somebody else's building and the licence isn't ours to hand out. Drop `.wav`, `.aiff`, `.aif` or `.flac` room recordings into the `impulses` folder beside the app and they'll turn up in the list.
* **The comms log says "I can't find … in the impulses folder".** The room you picked has gone. Your music plays with no room until the file is back.
* **You loaded the Avenger Main sound and got that message.** That's expected. It asks for a room called *knightshall*, which — since we ship no rooms — you almost certainly haven't got. It plays without one, which sounds fine. Drop `irconv_knightshall.wav` into `impulses` if you want it as the author intended.

---

## 📦 A music pack isn't showing up

The app looks for packs in three places: your Steam Workshop folder, the addon testing folder, and **your own music folder** — so a pack a friend zips up and sends you has somewhere to go without a Workshop subscription.

1. **Press Refresh.** The **Addons** tab has a **Refresh** button that goes looking for packs that weren't there when the tab was built — a subscription you just made, or a folder you just dropped in. It also rescans your music, so anything it finds actually plays. No restart needed.
2. **Read the pack's own card.** Each one has a **Scores:** line naming the parts of the game it can fill. If it says **Scores: nothing usable**, the pack is installed fine and has nothing the app can play. That's the pack's problem, not your setup.
3. **Subscribed and still missing?** Check the **Workshop Folder** on the Options tab. Wrong folder, no packs.
4. **Dropped one into your music folder?** It needs a folder of its own, sitting *alongside* your music folders — not *inside* one of them. Unzip it into `avenger` and the comms log will say so: *"looks like a music pack, but it is one of your own music folders — move the pack into a folder of its own beside it."*
5. **A pack that arrived by hand needs an `"id"` line** in its `xipod_settings.json` file. That's 1 to 64 letters, digits, `-` or `_`. Without one the app has to go by the folder name instead — so renaming the folder, or unzipping it as "RadioPack (1)" because there was already one, loses whatever you'd set its on/off switch to. An id with anything else in it is refused outright, and the comms log says which pack.

*A pack badged **TEST** came out of your addon testing folder. That's a pack somebody is building, not one that was published.*

---

## 🚪 I disabled the mod and now there's no music

Classic gremlin. The mod's gone, but the settings that told the game to go quiet are still lying around behind it.

**In the Alternative Mod Launcher:** Tools → **Clean mods**.

**By hand:**

1. Open `XComModOptions.ini` in `\my games\XCOM2 War of the Chosen\XComGame\Config`.
2. Remove **AnarchyME** from the `ActiveMods` list.
3. Save, and relaunch.

---

## 💨 The app closes on its own

**The app never starts anything unless you press Launch Game yourself.**

That matters, because a program it started could flash into existence and vanish again. Point it at XCOM's own exe and that's exactly what happens, since XCOM wants to arrive via Steam rather than run on its own — and a flash like that looks to the app like *"the game has been played and closed"*. So it doesn't start anything behind your back.

**Closing when you quit XCOM, though, is on purpose.** There's a **Close me when XCOM closes** tick box down the left of the main window, and it's ticked to begin with. Two separate things happen when the game exits:

- **The music pauses** when XCOM goes, whatever that box says. Serenading an empty desktop isn't a feature.
- **The app quits** once *both* the game and its launcher are gone — and only with that box ticked. Untick it if you launch XCOM more than once a session.

> Genuinely crashing instead? It leaves a note behind at **`%TEMP%\anarchyme_crash.log`**. That file is gold in a bug report — attach it, always.

---

## 🧪 The Test Bench is still armed

The **Test Bench** is the last tab on the settings panel. It's there so the whole app can be driven with no game running: every button on it writes a real `XIPOD:` line into a pretend log file, `xipod_test.log`, sitting beside the app.

**Arming it stops the app listening to XCOM.** That's the entire point of it, and it's the one thing about it that can look like a fault. While it's armed:

- the tab turns **red** and gains a ✖,
- the page carries a red banner naming the file it's reading instead,
- and if XCOM is running when you arm it, the comms log says so outright: *"XCOM is running. While the test log is armed I can't hear it — disarm when you want the real game back."*

**Two ways back.** Press **Disarm** on the tab, or restart the app — arming is never remembered, so every launch starts off.

*Left alone, the tab does nothing at all. It writes nothing, and the app watches your real log exactly as it always did. That's why it ships visible rather than hidden behind a setting.*

---

## 📡 The overlay won't open over the game

The overlay is a second window drawn by the desktop app, not by XCOM — which is exactly why it can't take the game down with it. Three ways in: **Ctrl+Alt+R**, the thin **`‹`** tab against the right edge of the screen, or the tray icon → **Show Overlay**.

**If nothing appears when you're in the game, it's almost certainly your display mode.** In the app's own words:

> The overlay only shows over XCOM in borderless-windowed mode. In exclusive fullscreen the game covers it.

No ordinary window can draw over exclusive fullscreen. Switch XCOM to borderless windowed and it's there.

**Playing exclusive fullscreen and staying that way?** You can still control the music. **Ctrl+Alt+P**, **Ctrl+Alt+N** and **Ctrl+Alt+B** are registered with Windows rather than with a window, so play/pause, next and back work in any display mode — and so do the `XiPod` console commands inside the game.

**Switched the edge tab off?** Then the hotkey and the tray icon are the way back in.

---

## ⌨️ A hotkey does nothing

Windows only lets one program own a key combination at a time, and whoever asked first keeps it. **The comms log names the one that was turned down**, at startup:

> Couldn't grab Ctrl+Alt+R — another program already has it. The edge tab and the tray icon still open the overlay.

> Couldn't grab Ctrl+Alt+N for Next track — most likely another program already has it. The overlay's own buttons still work, and so do the XiPod console commands.

Each of the four is asked for on its own, so losing one costs you one control rather than all of them.

The defaults are **Ctrl+Alt+R** overlay, **Ctrl+Alt+P** play/pause, **Ctrl+Alt+N** next, **Ctrl+Alt+B** back.

**There's no button for changing them.** Open `xipod_config.json` beside the app in Notepad and edit these lines:

```json
"overlay_hotkey":     "Ctrl+Alt+R",
"hotkey_play_pause":  "Ctrl+Alt+P",
"hotkey_next":        "Ctrl+Alt+N",
"hotkey_prev":        "Ctrl+Alt+B"
```

Leave one **blank** and the app doesn't claim it at all — that's how you hand a combination back to whatever else wants it.

`MediaPlayPause`, `MediaNext` and `MediaPrev` work too, but they're deliberately not the defaults: claiming a media key takes it from every other program on your desktop, including every other music player you own.

---

## 🔄 An update didn't seem to do anything

**Check whether it actually landed first.** Right-click `AnarchyME.exe` → **Properties** → **Details** and look at the version number. The app's own title bar shows it too, next to the name, and the **↻** button beside the window controls checks for a new one from anywhere in the app.

If it hasn't moved, fetch a build by hand. Two places keep one, and it's the same zip in both.

### From the Steam Workshop

Subscribe to **[Anarchy Music Engine (XIPOD: Binaries)](https://steamcommunity.com/sharedfiles/filedetails/?id=3801304028)** and Steam downloads the zip for you, the same way it downloads a mod. It adds nothing to the game and doesn't want ticking in any launcher — it's a folder with a zip in it.

Finding where Steam put it is the only fiddly part:

1. Right-click **XCOM 2** in your Steam library → **Manage** → **Browse local files**. That opens `steamapps\common\XCOM 2`.
2. Go **up two folders**, to `steamapps`.
3. Go into `workshop\content\268500\3801304028`.

> ⚠️ **Unzip it somewhere of your own and run it from there. Never out of the Workshop folder.** Steam owns that folder and replaces what's in it every time the app updates — and `xipod_config.json` and `xipod_presets.json` live beside the app, wherever the app is. Leave it in there and one routine Steam update takes your settings and your saved sounds with it, without asking and without a word. Documents, your desktop, a games folder — anywhere that's yours.

> **Subscribed, and the new version hasn't turned up?** Steam only refreshes Workshop items for games you've got installed, and it usually only does it when the game starts. Launch XCOM once and look again.

### From Google Drive

**[The same zip is here](https://drive.google.com/drive/folders/1ALThBR63ANKujNiqlUrygeqxSCVFXRHA)**, if you'd sooner skip the Workshop. That route always works. There's also an `update_manually.bat` sitting in the app folder that opens that page for you.

> **The ↻ button doesn't know about Steam.** The app's own updater reads the Drive folder, exactly as it always has. The Workshop item is somewhere to *get* the zip, not a new way for the app to update itself. So if you came in through the Workshop, both routes still work — they simply aren't the same route.

### Going back a version

Whenever there's a usable `_previous_v...` folder beside the app, the **Updater** tab has a **Go back to v…** button naming that exact version. It puts that one back and restarts. Your settings, saved sounds and music are left exactly as they are.

Nothing needs that folder to stay — delete it the moment you want the space back, and the button goes with it.

If a bad update ever stops the app starting at all, that button is out of reach. `update_manually.bat` next to the app lists what you can go back to, and each backup keeps its own `HOW_TO_REVERT.txt`.

*Why it works that way: Windows won't let a running program overwrite itself, and sneaking around that rule fails occasionally, in total silence. So the updater doesn't overwrite anything — it puts the new version in a new folder beside the old one.*

---

## ⚔️ Tactical is rough

Straight answer: the tactical side — combat, sneaking about, the victory and defeat jingles, cinematics — is **beta.** It works most of the time and it *will* trip occasionally. Two tracks overlapping here, the wrong mood there, timing that lands like a rookie freezing on turn one.

**The Avenger and the rest of the strategy layer are the polished core** — the main menu, the ship, the Geoscape, squad select. That's where the real effort went, and that's the bit I'll stand behind without hesitation. Those places are unambiguous, you sit in them for minutes, and a second's delay costs nothing.

**Combat is a judgement call, not a place you walk into.** And it isn't even *our* judgement — the app finds out whether you're sneaking or shooting by reading **Music Modding System's own log lines**. Our mod says "a mission has started" and stops there. Music Modding System decides when the shooting has started, and we hear about it second-hand, off a disk, a beat later. That's the whole reason it's the rough end.

> 🎼 **So for combat, use Music Modding System music packs.** Genuinely. You already have that mod installed — it's required — and it's already the thing making the call, so letting it play the music too takes a whole round trip out of the picture.
>
> Leave `STATE_MISSION_COMBAT/` empty, or switch that part of the game off, and Music Modding System takes it back. Anarchy Music Engine is perfectly happy running alongside a pack, covering the ship and the strategy layer. It's a companion, never a rival.

**And pointing music at a particular enemy — a Chosen or an Alien Ruler — is very experimental.** It can be missed outright, and there's no message when it is. [How it works, and why it's fragile](How-it-works#-enemy-type-detection-is-buggy-and-very-experimental).

---

## 🐛 Known issues

- **One part of the game plays your music some sessions and a pack's the next.** Some packs are exactly as pushy as we are. When your folder *and* the pack both have music lined up for the same place, XCOM picks one when it starts and sticks with it for the session. Switch that one off in the app and the pack wins, every single time.
- **Turning on "Allow fallback" in Music Modding System's own settings brings that back everywhere.** That setting tells it to shuffle everything together at random, which undoes the tidy split described above.
- **Tactical transitions trip occasionally** — see above.
- **A Chosen or Ruler can be missed, and nothing says so.** We can't plug into the game. Twice a second the mod runs its eye down the list of everyone on the battlefield, and if it recognises a name it writes a line into a log we then read. A modded Chosen isn't on the list of names at all, and a line that doesn't reach us in time is simply never heard about. [The full explanation](How-it-works#-enemy-type-detection-is-buggy-and-very-experimental).
- **A Chosen arriving mid-firefight doesn't change the music until you move somewhere else.** Guaranteed, not occasional — the music is re-picked when you move from one part of the game to another, and a mission that stays in combat throughout never does.

---

## 🛡️ Flagged as a virus?

**It's a false alarm.** Here's the honest, unglamorous explanation.

The app is packaged with a tool called [Nuitka](https://nuitka.net/), which turns the Python code into a program you can run without installing Python first, and packs everything it needs alongside it. Translated: a Sectoid in a trenchcoat — technically suspicious behaviour, entirely harmless intentions.

A brand-new, unsigned program that nobody has ever seen before, carrying its own bits and pieces with it, is exactly the shape malware takes when it's hiding. So your antivirus starts guessing, and the guesses go badly. Practically every unsigned indie program on the internet gets flagged the same way.

Don't take my word for it. That's rather the point of it being open source:

- 🔎 **[Look at it scanned by about seventy engines](https://github.com/emzakit/xcom_ame_readme/wiki/Changelog)** — every release has its own report on the changelog page
- 📖 Read the code — it ships with the project, under `src/`
- 🔨 [Build it yourself](Building-the-exe) and know precisely what you're running

**You can also check the copy you downloaded is that exact file**, rather than something that picked up a passenger on the way to you. Open PowerShell in the folder you unzipped into and run:

```powershell
Get-FileHash .\AnarchyME.exe -Algorithm SHA256
```

Then compare what it prints with the checksum for your version on the
**[changelog page](https://github.com/emzakit/xcom_ame_readme/wiki/Changelog)**. They should match exactly — upper or lower case
doesn't matter.

*That's the fingerprint of **`AnarchyME.exe`**, never of the zip. Zips get repacked and re-compressed by half the things that carry them, so a zip's fingerprint tells you nothing worth knowing. The app is what actually runs, so the app is what's worth checking.*

Buying a code signing certificate would clear it up properly. It also runs to a few hundred a year, for a free XCOM mod built in a van. So: no, not happening.

> **One case where your antivirus has a point.** The Effects tab lets you load your own audio plugin — a VST3. A plugin is a small program, not a settings file, so loading one runs somebody else's code inside this app, and your antivirus will reasonably take more interest afterwards. Use plugins from the people who made them. That slot is empty unless you fill it.

---

## 📮 Reporting a bug

**Get in touch through the Steam Workshop page** and bring these along:

- 📋 **The comms log** — it's the **Comms Log** tab on the settings panel down the right-hand side of the window. Grab it right after the problem happens; there's a Clear button and it's very easy to lose the moment.
- 📄 **Your `Launch.log`**, from `Documents\my games\XCOM2 War of the Chosen\XComGame\Logs\`.
- 💥 **`%TEMP%\anarchyme_crash.log`** if the app actually fell over. *(`%TEMP%` is Windows shorthand for your temporary folder — paste that whole line into the address bar at the top of any Explorer window and it'll take you straight there.)*
- 🎯 Where you were in the game, and what you were expecting to hear instead.

Those two logs together show exactly what the game reported and exactly what the app did about it. Usually that's enough to spot the problem on sight.

I can't test every combination — life's busy and there's only one of me running this station. Tell me when it goes sideways and I'll take a proper look.
