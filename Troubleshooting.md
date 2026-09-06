# 🔧 When the signal goes bad

Something's wrong. Take a breath. It's almost always one of about six things, and the first one on this list accounts for most of the traffic.

- [Music plays over cinematics](#-music-plays-over-cinematics) ← **start here**
- [Two soundtracks at once](#-two-soundtracks-at-once)
- [The app says "Waiting for XCOM..."](#-the-app-says-waiting-for-xcom-while-youre-clearly-playing)
- [No music at all](#-no-music-at-all)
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

**Add `-forcelogflush` to XCOM 2's launch options.** Required since v2.3.0, and it's comfortably the number one cause of weird audio timing anyone reports. If you read nothing else on this page, read this bit.

> 💡 **Since v2.4.2 the app can do this for you.** Open it and look above the Radio Mode button — there's a readout that turns **red** the instant the flag's missing, with a **Fix it** button right next to it. Running the Alternative Mod Launcher? One click, and it backs up your settings first, no drama.

### In Steam

Library → right-click **XCOM 2** → **Properties** → **General**, then type it into the **Launch Options** box at the bottom.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_inst_forceflush_xcom_launcher_01.png" alt="Right-click XCOM 2 in your Steam library and choose Properties" width="440">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_inst_forceflush_xcom_launcher_02.png" alt="Type -forcelogflush into the Launch Options box" width="620">
</p>

### In the Alternative Mod Launcher

**Options → Settings**, then add it to the **Active arguments** field.

> ⚠️ **On the END of what's already there. Don't nuke the existing line.** Those other arguments are pulling their own weight. Wiping them clean trades one problem for several livelier new ones.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_inst_forceflush_aml_launcher_01.png" alt="AML Options menu, Settings" width="440">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_inst_forceflush_aml_launcher_02.png" alt="-forcelogflush added to the end of the Active arguments field" width="620">
</p>

*Different launcher entirely? Same idea applies. Find its arguments field, tack it onto the end.*

### 🤔 Why this is even a problem

The app works out where you are in the game by **reading its log file** — which, translated, is basically SILO sat there with headphones on, listening in on XCOM's own radio chatter, and shouting "they're on the ship!" through to JAX the second he hears it.

The snag: XCOM **buffers** that log. It writes in batches instead of as things happen, and a cinematic writes *nothing whatsoever* while it plays — so there's nothing around to force the buffer out early. "A cinematic started" can turn up **27 seconds late**, well after the film's already over and the music's thoroughly ruined the moment.

`-forcelogflush` makes the game write its log as it goes, in real time. That's the entire trick.

*Cost: XCOM hits the disk a bit more often. If you notice new stuttering mid-mission, pull it back out and tell me.*

---

## 🔊 Two soundtracks at once

Two DJs, one microphone, neither of them backing down. Easy to fix.

**First: are you on v2.3.0 or later, with the updated Workshop mod?** Before that version, the app was writing MMS's silencing settings somewhere the game never actually looked — so XCOM's own soundtrack kept playing underneath everything, no matter what your toggles said. Zeroing the Music volume was the old workaround. **You don't need that any more.**

Still doubled up?

1. **Check the comms log for a "Can't find the installed Anarchy Music Engine mod folder" complaint.** That means the app has no idea where the mod lives and can't silence anything at all. Open the **Options** tab and set the **Workshop Folder** — that's where it looks. Not a Workshop install (a ModBuddy build, or copied in by hand)? Set **XiPod Folder Override** to point straight at the mod folder instead.
2. **Toggle changes need a game restart.** XCOM reads its config once, at launch — like a briefing it flatly refuses to update mid-mission. A screen you just switched on won't actually go quiet until the next session.
3. **Running a music pack alongside this?** See [Known issues](#-known-issues) — you and the pack can still tie on a screen you've both got enabled.

---

## ⏳ The app says "Waiting for XCOM..." while you're clearly playing

That label means one specific thing: **the app has not seen a single screen
report from the game.** It isn't guessing or being slow — nothing has arrived.

The app doesn't talk to XCOM directly. The Workshop mod writes a line into the
game's `Launch.log` every time you change screen, and the app watches that file.
So there are only two possibilities: nobody is writing those lines, or the app
is watching the wrong file.

**One test settles which.** Open your `Launch.log` in Notepad and search for
`XIPOD:` —

```
%USERPROFILE%\Documents\my games\XCOM2 War of the Chosen\XComGame\Logs\Launch.log
```

### ✅ Lines beginning `XIPOD:` are in there

The mod is working perfectly. **The app is reading a different file.** Open the
**Options** tab and set **XCOM 2 Log File** to the folder you just found that
file in. (The browse button asks for the *Logs folder*, not the file — on a
fresh install `Launch.log` doesn't exist yet, and you can't pick a file that
isn't there.)

By far the most common reason is **OneDrive**. It relocates your Documents
folder, which leaves you with two `my games` folders that look identical:

```
C:\Users\You\Documents\my games\...
C:\Users\You\OneDrive\Documents\my games\...
```

The game writes to one, the app was pointed at the other. Use whichever one you
just found the `XIPOD:` lines in.

Also worth checking:

- **Playing vanilla XCOM 2 rather than War of the Chosen?** The mod is
  WOTC-only, and the two keep separate log folders. `XCOM2 War of the Chosen`
  is the one you want.
- **Multiple XCOM installs**, or a launcher pointed at a different game folder,
  will do the same thing.

### ❌ No `XIPOD:` lines anywhere

The mod isn't loading, so nothing is reporting anything.

1. **Is the Workshop mod subscribed *and* enabled?** Subscribing alone isn't
   enough — it has to be ticked in your launcher's mod list too.
2. **Is [Music Modding System](https://steamcommunity.com/workshop/filedetails/?id=757398474)
   subscribed and enabled?** Required, always.
3. **Did the game actually load mods this session?** Launching straight from
   the Steam "Play" button with the wrong launcher selected will skip them
   entirely.

### Still says "Waiting" and the lines are definitely there

**Add `-forcelogflush` to your launch options.** Without it XCOM buffers the log
hard, and screen reports can take twenty-plus seconds to appear — long enough
that a quick look makes it seem like nothing is happening at all. It is also
the single most-skipped setup step. See
[Music plays over cinematics](#-music-plays-over-cinematics) for how to set it.

**And check the Test Bench tab isn't armed.** While it is, the app is
deliberately reading a fake log instead of XCOM's, and will keep doing so until
you disarm. See [The Test Bench is still armed](#-the-test-bench-is-still-armed).

> **There's no in-game settings menu any more.** The old Mod Config Menu page
> is gone, along with the bundled MCM API — its controls live in the in-game
> overlay now (**Ctrl+Alt+R**), and the console has the rest. Nothing about
> that affects whether your music plays.

---

## 🔇 No music at all

Work down this list. It's nearly always number 1 or number 4.

> **Does the app say "Waiting for XCOM..."?** Then start with
> [that section above](#-the-app-says-waiting-for-xcom-while-youre-clearly-playing)
> instead — it's a different fault with a different fix.

1. **Is MMS installed and enabled?** Anarchy Music Engine is an **add-on to [Music Modding System](https://steamcommunity.com/workshop/filedetails/?id=757398474), not a replacement for it.** MMS does the actual silencing. Nothing here works without it. Nothing at all.
2. **Is the Workshop mod subscribed and enabled?** That half makes zero sound on its own — its only job is telling the app what screen you're on. Both halves are required.
3. **Is the desktop app actually running?** It hides in the system tray, easy to lose track of.
4. **Are there any files sitting in that screen's folder?** An empty folder reads as "leave this screen alone", and MMS or the game's own music takes it over instead.
5. **Is that state toggled on?** The seven screen toggles are down the left of the main window — and remember, they only take effect on the **next** game launch.
6. **Is XCOM's Music volume sitting at 0?** That was the old advice, and it gags MMS and every pack too. Turn it back up.
7. **Ask the game what it thinks you have.** Open XCOM's console and type `XiPodStates` — it files every track the app found under the screen it plays on, so a screen with no tracks under it is your answer in one line. `XiPod` on its own prints every command there is.

> ⚠️ **Start the app first, then XCOM.** That track list is handed over once, when the game launches, and cannot be made to re-read it. If `XiPodStates` says there's no list, that's usually all this is — and it says so itself.

Still nothing? **The comms log will usually tell you exactly why.** JAX is remarkably vocal about having nothing queued to play.

---

## 📁 Some of my music never plays, and the rest is fine

Almost always this: **the tracks are in a subfolder.**

Only the `STATE_` folders play by themselves, and only at the **top level** of
your music folder. One track in `STATE_MISSION_COMBAT/` and three in
`STATE_MISSION_COMBAT/heavy/` means one track plays. The other three aren't
broken and aren't hidden — nothing is looking in there.

**The comms log names the folders now**, once per scan:

```
Music nothing will ever reach — 2 folder(s): STATE_MISSION_COMBAT/heavy, chosen.
Only the STATE_ folders play on their own, and only at the top level. Move the
tracks into one of those, or point a station at the folder in
xipod_settings.json and call it whatever you like.
```

Two ways to fix it, both fine:

* **Move the tracks up a level**, into the `STATE_` folder itself.
* **Point a station at the subfolder** in your `xipod_settings.json` and give
  it any name you like — that's [the format clock](The-format-clock), and it's
  how you'd build a "heavy combat" station on purpose.

Folders the app already knows about are never named here: the `STATE_` folders,
anything one of your own stations points at, and an installed pack. Empty
folders are skipped too.

---

## 🎙️ My DJ is on air and playing nothing

Look in the comms log. It now names the DJ, the screen, the folder, and which
of three things went wrong:

* **"that folder is not there"** — the folder has moved, been renamed, or lives
  on a drive that isn't plugged in. Point it somewhere real and hit Save &
  Rescan.
* **"that folder holds no music"** — the folder exists but has no playable
  audio in it.
* **"none of the N records in it reached that screen — another folder already
  has those filenames"** — this one looks like a bug and isn't.

That last one happens when you copy your music into a second folder for the
station. The app only ever plays **one** copy of a song, so that you don't hear
the same track twice as often as everything else — and when the same filename
appears in both a `STATE_` folder and the station's folder, the `STATE_` copy is
the one it keeps. Which leaves the station with nothing.

**Point the station at the screen's own folder**, or at a folder of genuinely
different music. Either works.

> **The log line still says "Assign DJ" at the front.** That was the tab's name
> before v3 and the message hasn't caught up. It's the **Stations** tab now.

Full details on the [Stations page](Stations).

---

## 🔁 A `_LOOP` station says it has no tracks

**Fixed in v3.0.0.** If your `STATE_GEOSCAPE_LOOP` folder had two tracks in it
and the app's track list said the station was empty, that was ours: a file
called `STATE_GEOSCAPE_LOOP_01.mp3` was being read as background noise and left
out of the listing. The music was playing the whole time — you just couldn't
see it listed.

Update and it comes back. Nothing to rename.

---

## 🏛️ The room effect doesn't do anything

**A room only plays if you pick one.** Effects → your screen → **Which room**.
It opens on **Off**, and Off is what a fresh install gets — the app doesn't
choose a room for you any more, and doesn't ship one either.

* **The dropdown is empty.** You've got no room files. We ship none, because a
  room recording is somebody's recording of somebody else's building and the
  licence isn't ours to hand out. Drop `.wav`, `.aiff`, `.aif` or `.flac`
  impulse responses into the `impulses` folder beside the app and they'll turn
  up in the list.
* **The comms log says "I can't find … in the impulses folder".** The room you
  picked has gone. That screen plays dry until the file is back.
* **You loaded the Avenger Main sound and got that message.** Expected: it asks
  for a room called *knightshall*, which — since we ship no rooms — you almost
  certainly haven't got. It plays dry, which sounds fine. Drop
  `irconv_knightshall.wav` into `impulses` if you want it as the author
  intended.

---

## 📦 A music pack isn't showing up

Packs are found in three places now: your Steam Workshop folder, the addon
testing folder, and **your own music folder** — so a pack a friend zips up and
sends you has somewhere to go without a Workshop subscription.

1. **Press Refresh.** The **Addons** tab has a **Refresh** button that goes and
   looks for packs that weren't there when the panel was built — a subscription
   you just made, or a folder you just dropped in — and rescans the library so
   anything it finds actually plays. No restart.
2. **Read the pack's own card.** Each one carries a **Scores:** line naming the
   screens it can fill. If it reads **Scores: nothing usable**, the pack is
   installed fine and has nothing the app can play — that's the pack's problem,
   not your setup.
3. **Subscribed and still missing?** Check the **Workshop Folder** on the
   Options tab. Wrong folder, no packs.
4. **Dropped one into your music folder?** It needs a folder of its own,
   alongside your screen folders — not *inside* one of them. Unzip it into
   `avenger` and the comms log will say so: *"looks like a music pack, but it
   is one of your own music folders — move the pack into a folder of its own
   beside it."*
5. **A pack that arrived by hand should declare an `"id"`** in its
   `xipod_settings.json` — 1 to 64 letters, digits, `-` or `_`. Without one it's
   identified by its folder name, so renaming the folder (or unzipping it as
   "RadioPack (1)" because there was already one) loses whatever you'd set its
   on/off switch to. An id with anything else in it is refused outright, and
   the comms log says which pack.

*A pack badged **TEST** came out of your addon testing folder. That's a pack
somebody is building, not one that was published.*

---

## 🚪 I disabled the mod and now there's no music

Classic gremlin. The mod's gone, but its silencing settings are still lying around behind it.

**In the Alternative Mod Launcher:** Tools → **Clean mods**.

**By hand:** open `XComModOptions.ini` in
`\my games\XCOM2 War of the Chosen\XComGame\Config`,
remove **AnarchyME** from the `ActiveMods` list, save, relaunch.

---

## 💨 The app closes on its own

**Right after you open it, on v2.4.1 or earlier? Update.** That one was a genuine bug and it's fixed.

The app used to launch XCOM the second it opened. If you'd pointed it at XCOM's own exe, that process would flicker into existence and vanish almost immediately (XCOM wants to arrive via Steam, not run standalone) — and the app read that flicker as *"the game's been played and closed"*, then politely shut itself down about six seconds later.

It looked exactly like a crash. It was the precise opposite of a crash. It was the app being **far too well-mannered for its own good.**

As of **v2.4.2** the app doesn't launch a single thing unless you press **Launch Game** yourself.

**Closing when you quit XCOM, though, is on purpose.** There's a **Close me when XCOM closes** checkbox down the left of the main window and it's ticked by default. Two separate things hang off the game exiting:

- **The music pauses** when XCOM goes, whatever that checkbox says. Serenading an empty desktop isn't a feature.
- **The app quits** once *both* the game and its launcher are gone — and only with that box ticked. Untick it if you launch XCOM more than once a session.

> Genuinely crashing instead? Since v2.4.2 it leaves a note behind: **`%TEMP%\anarchyme_crash.log`**. That file is gold in a bug report — attach it, always.

---

## 🧪 The Test Bench is still armed

The **Test Bench** is the last tab on the settings panel, and it exists so the whole app can be driven with no game running: every button on it writes a real `XIPOD:` line into a fake log, `xipod_test.log`, sitting beside the exe.

**Arming it stops the app listening to XCOM.** That's the entire point of it, and it's the one thing about it that can look like a fault. While it's armed:

- the tab turns **red** and gains a ✖,
- the page carries a red banner naming the file it's reading instead,
- and if XCOM is running when you arm, the comms log says so outright: *"XCOM is running. While the test log is armed I can't hear it — disarm when you want the real game back."*

**Two ways back.** Press **Disarm** on the tab, or restart the app — arming is never remembered, so every launch starts off.

*Left alone, the tab is completely inert. It writes nothing and the app tails your real log exactly as it always did, which is why it ships visible rather than hidden behind a setting.*

---

## 📡 The overlay won't open over the game

The overlay is a second window drawn by the desktop app — not by XCOM, which is precisely why it can't take the game down with it. Three ways in: **Ctrl+Alt+R**, the thin **`‹`** tab against the right edge of the screen, or the tray icon → **Show Overlay**.

**If nothing appears when you're in the game, it's almost certainly your display mode.** In the app's own words:

> The overlay only shows over XCOM in borderless-windowed mode. In exclusive fullscreen the game covers it.

No windowed application can draw over exclusive fullscreen. Switch XCOM to borderless windowed and it's there.

**Playing exclusive fullscreen and staying that way?** The transport still reaches you. **Ctrl+Alt+P**, **Ctrl+Alt+N** and **Ctrl+Alt+B** are registered with Windows rather than with a window, so play/pause, next and back work in any display mode — and so do the `XiPod` console commands inside the game.

**Switched the edge tab off?** Then the hotkey and the tray icon are the way back in.

---

## ⌨️ A hotkey does nothing

Windows only lets one program own a combination at a time, and whoever asked first keeps it. **The comms log names the one that was refused**, at startup:

> Couldn't grab Ctrl+Alt+R — another program already has it. The edge tab and the tray icon still open the overlay.

> Couldn't grab Ctrl+Alt+N for Next track — most likely another program already has it. The overlay's own buttons still work, and so do the XiPod console commands.

Each of the four is asked for on its own, so losing one costs one control rather than all of them.

The defaults are **Ctrl+Alt+R** overlay, **Ctrl+Alt+P** play/pause, **Ctrl+Alt+N** next, **Ctrl+Alt+B** back. There's no control for changing them — edit `xipod_config.json` beside the exe:

```json
"overlay_hotkey":     "Ctrl+Alt+R",
"hotkey_play_pause":  "Ctrl+Alt+P",
"hotkey_next":        "Ctrl+Alt+N",
"hotkey_prev":        "Ctrl+Alt+B"
```

Leave one **blank** and it isn't registered at all — that's how you hand a combination back to whatever else wants it. `MediaPlayPause`, `MediaNext` and `MediaPrev` are accepted too, but they are deliberately not the default: grabbing a media key takes it from the entire desktop, along with whatever else you had bound to it.

---

## 🔄 An update didn't seem to do anything

Check whether it actually landed first: **right-click `AnarchyME.exe` → Properties → Details** and look at the version number. The app's own title bar carries it too, next to the wordmark, and the **↻** button beside the window controls checks for a new one from anywhere in the app.

If it hasn't budged, **[download the zip by hand](https://drive.google.com/drive/folders/1ALThBR63ANKujNiqlUrygeqxSCVFXRHA)** and unzip it. That route always works. There's also an `update_manually.bat` sitting in the app folder that opens the right page for you.

> **Want to roll back a version?** Whenever there's a usable `_previous_v...` folder beside the app, the **Updater** tab carries a **Go back to v…** button naming that exact version. It puts that one back and restarts; your settings, presets and music are left exactly as they are. Nothing needs that folder to exist — delete it the moment you want the space back, and the button goes with it.
>
> If a bad update ever stops the app starting at all, the button is unreachable by definition. `update_manually.bat` next to the exe lists what you can go back to, and each backup keeps its own `HOW_TO_REVERT.txt`.

*What actually went wrong: Windows won't let a running program overwrite itself, and every version before 2.4.2 tried to sneak around that rule and occasionally failed in total, deafening silence. It doesn't overwrite anything any more — problem solved by making it structurally impossible.*

---

## ⚔️ Tactical is rough

Straight answer: the tactical side — combat, explore, the victory/defeat stingers, cinematics — is **beta.** It works most of the time and it *will* trip occasionally. An overlap here, the wrong mood there, timing that lands like a rookie freezing on turn one.

**The Avenger and the rest of the strategy layer are the polished core** — the main menu, the ship, the Geoscape, Squad Select. That's where the real effort went, and that's the bit I'll stand behind without hesitation. Those screens are unambiguous, you sit on them for minutes, and a moment of latency costs nothing.

**Combat is a judgement, not a screen.** And it isn't even *our* judgement — the explore/combat switch is read out of **MMS's own log lines**. Our mod says "a mission HUD is up" and stops there; MMS decides when the shooting has started, and we hear about it second-hand, off a disk, a beat later. That's the whole reason it's the rough end.

> 🎼 **So for combat, use MMS music packs.** Genuinely. You already have MMS installed — it's required — and it's already the thing making the call, so letting it play the music too takes an entire round trip out of the picture.
>
> Leave `STATE_MISSION_COMBAT/` empty, or switch that screen off in the state toggles, and MMS hands the screen back. Anarchy Music Engine is perfectly happy running alongside a pack, covering the ship and the strategy layer — it's a companion to MMS, never a rival to it.

**And enemy-type detection — pointing music at a specific Chosen or Alien Ruler — is very experimental.** It can be missed outright, and there's no message when it is. [The mechanism, and why it's fragile](How-it-works#-enemy-type-detection-is-buggy-and-very-experimental).

---

## 🐛 Known issues

- **One screen plays your music some sessions and a pack's the next.** Some packs are exactly as pushy as we are. When your folder *and* the pack both have music queued for the same screen, XCOM picks one at startup and commits to it for the session. Turn that one toggle off in the app and the pack wins, every single time.
- **Turning on "Allow fallback" in MMS's own settings brings that back everywhere.** That setting explicitly tells MMS to shuffle everything together at random, which undoes the tidy split described above.
- **Tactical transitions trip occasionally** — see above.
- **A Chosen or Ruler can be missed, and nothing says so.** We can't plug into the game. Twice a second the mod runs its eye down the list of everyone on the battlefield, and if it recognises a name it writes a line into a log we then read. A modded Chosen isn't on the list of names at all, and a line that doesn't reach us in time is simply never heard about. [The full explanation](How-it-works#-enemy-type-detection-is-buggy-and-very-experimental).
- **A Chosen arriving mid-firefight doesn't change the music until the screen does.** Guaranteed, not occasional — the station is re-picked on the next screen change, and a mission that stays in combat throughout isn't one.

*Fixed in v2.4.2: updates that silently did nothing, and the app closing itself a few seconds after opening.*
*Fixed in v2.4: Radio Mode's "both folders" setting playing the bigger folder almost exclusively, and combat going silent.*
*Fixed in v2.3.0: music over cinematics, and music carrying on into the main menu.*

---

## 🛡️ Flagged as a virus?

**It's a false positive.** Here's the honest, unglamorous explanation.

The app is packaged with a tool called [Nuitka](https://nuitka.net/), which compiles the Python into C and ships the language runtime alongside it — translated, that's a Sectoid in a trenchcoat: technically suspicious behaviour, entirely harmless intentions. A freshly compiled, unsigned exe that nobody has ever seen before, carrying its own runtime, is exactly the shape malware takes when it is hiding — so your antivirus's *heuristics*, the guesswork it does about programs with no reputation, get twitchy. Practically every unsigned indie build on the internet gets flagged the same way.

Don't take my word for it. That's rather the point of it being open source:

- 📖 Read the source — it ships with the project, under `src/`
- 🔨 [Build it yourself](Building-the-exe) and know precisely what you're running

Code signing would clear it up properly — it also runs to a few hundred a year, for a free XCOM mod built in a van. So: no, not happening.

> **One case where your antivirus has a point.** The Effects tab lets you load your own VST3 plugin. A VST3 is a program, not a settings file — loading one runs somebody else's code inside this app, and your antivirus will reasonably take more interest afterwards. Use plugins from the people who made them. That slot is empty unless you fill it.

---

## 📮 Reporting a bug

<!-- STALE SCREENSHOT — recapture and uncomment. img_main_menu.png was last
     updated 2026-08-02 and predates the frameless title bar, the tabbed
     settings panel and the comms log moving into a tab.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_main_menu.png" alt="Where to find the comms log" width="420">
</p>
-->

**Get in touch through the Steam Workshop page** and bring these along:

- 📋 **The comms log** — it's the **Comms Log** tab on the settings panel down the right-hand side of the window. Grab it right after the problem happens; there's a Clear button and it's very easy to lose the moment.
- 📄 **Your `Launch.log`**, from `Documents\my games\XCOM2 War of the Chosen\XComGame\Logs\`.
- 💥 **`%TEMP%\anarchyme_crash.log`** if the app actually fell over. *(`%TEMP%` is Windows shorthand for your temporary folder — paste that whole line into the address bar at the top of any Explorer window and it'll take you straight there.)*
- 🎯 What screen you were on, and what you were expecting to hear instead.

Those logs together show exactly what the game reported and exactly what the app did in response. Usually that's enough to spot the problem on sight.

I can't test every combination — life's busy and there's only one of me running this station. Tell me when it goes sideways and I'll take a proper look.
