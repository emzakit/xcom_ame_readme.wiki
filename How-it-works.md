# ⚙️ How the sausage is made

For the curious, and for anyone who wants to run this thing from source instead of trusting our exe.

---

## 📡 The two halves

There are two pieces, and they gossip with each other through a log file, like two spies passing notes under a table because neither one trusts a phone line.

**1. The in-game mod** — a tiny Workshop item that makes **zero noise** of its own. All it does is watch where you are in the game and scribble the current state into XCOM's `Launch.log`:

```
ScriptLog: XIPOD: STATE_AVENGER
```

It also spots a cinematic coming and shouts about it *before* the thing actually starts — `XIPOD: CINE_ON` on the way in, `XIPOD: CINE_OFF` on the way out. That timing is the whole trick, and there's a section on it below.

**2. The desktop app** — reads that log, and the moment the state changes, it crossfades into a shuffled pick of your tracks for that part of the game. Effects, crossfades, all of it. It also writes the *silence* instructions into the settings of the **Music Modding System** — the other mod you have to have installed, MMS for short — so the game hushes its own music wherever you've put music of your own, and leaves the rest alone.

> 🛡️ **The nice side effect of keeping this as two separate processes:** one dodgy audio file can't take the game down with it. Worst case, the app shrugs, skips the track, and carries on regardless. Nobody's losing a campaign to a corrupted mp3.

The comms log — the seventh tab in the settings panel — is the app narrating exactly this, out loud: every state it spots, every track it picks, every path it can't find.

It also reads MMS's own log output as a backup, so one missed signal doesn't mean total silence.

<a id="where-this-works-well"></a>

### 🎯 Where this works well, and where it doesn't

Worth saying plainly, because the answer is not "everywhere, equally".

**The strategy layer is where this design is at its best.** The main menu, the
Avenger, the Geoscape, squad select, and the two post-mission summaries. Three
things line up there: moving from one of those to another is *unambiguous* —
you are on the Avenger or you are not — you **linger** in those places for
minutes at a time, and a few hundred milliseconds between you arriving and the
crossfade starting costs you absolutely nothing. This is the part the app was
built for and the part that behaves.

**Combat and the tactical layer work, but you may get results you didn't
want.** Nothing about a firefight is you cleanly walking out of one part of the
game and into another. The explore/combat split is a *judgement about what is
happening*, not a fact about which menu is open, and it can arrive late, arrive
twice, or arrive for a concealment break that turned out to be nothing. You
will hear it: a combat track starting a beat after the shooting did, or explore
music coming back while you are still very much being shot at.

There is a specific reason for that, and it's the useful one to know:

> 🔌 **On the tactical layer, we are not the one deciding — MMS is.** Our own mod
> writes `STATE_TACTICAL` when a mission HUD comes up, and that line is a *marker
> only*; it never picks a track. Every explore/combat switch the app makes is
> read out of **MMS's own log output** — `Started Explorer`, `Transition to
> Combat`, `Starting Ambience` — plus one native game line for a concealment
> break by civilians. The Geoscape is the same story: our mod emits no line for
> it at all, and MMS's is the only signal there is.

**So for combat, we honestly recommend [Music Modding System music packs](https://steamcommunity.com/sharedfiles/filedetails/?id=757398474).**
That mod has to be installed anyway, it is already the thing deciding when
combat starts, and letting it play the music too removes a whole round trip
through a log file. Leave `STATE_MISSION_COMBAT/` empty — or switch that part
of the game off in the state toggles — and MMS takes it straight back.
[Silence, where it happens, is a decision.](Features#-adding-your-music)

Use us for the ship and the strategy layer, where we're good. Use the Music
Modding System for the shooting, where it's good. That is not a climbdown; it's
the two mods doing the half each is actually shaped for.

<a id="enemy-type-detection"></a>

### 🎭 Enemy-type detection is buggy, and very experimental

You can point music at a specific **Chosen**, a specific **Alien Ruler**, a
**mission type** or a **map biome** — see
[Scoring the battlefield](The-format-clock#-scoring-the-battlefield). It's the
most fun thing in the app and it is also the least reliable, so here is the
honest version.

**We cannot plug into the game.** That is the whole explanation. There is no
hook, no callback, no shared memory — [and there's a section below on why we
don't even try](#-why-a-log-file-thats-a-bit-daft). What there is instead:

1. A watcher inside our Workshop mod **walks the mission's unit list twice a
   second** and checks each one against a hardcoded list of Chosen and Ruler
   template names.
2. When it finds one it has never announced this mission, it writes a single
   line into `Launch.log` — `XIPOD: FACT chosen=ChosenAssassin`.
3. The desktop app reads that line off disk and remembers it until the next map
   loads.

Every one of those steps is a place a detection can simply be **missed**:

- **The list is hardcoded.** Three Rulers and twelve Chosen template names live
  in the mod as a fixed list, because reaching XCOM's own copy would pull a DLC
  package into the build — and the last time this project touched that part of
  the build it cost a day. A **modded** Chosen or a fourth Ruler is invisible.
- **It fires on presence, not activation.** It announces when a Chosen is *on
  the field*, not when they switch on and start hunting you. Sometimes that is
  earlier than you'd expect.
- **The line has to survive the log.** `Launch.log` is a shared file that every
  mod you have installed writes into, buffered unless you have
  `-forcelogflush` set. A line that doesn't reach us on time doesn't reach us.
- **And it only takes effect the next time you move somewhere else in the
  game.** This one is guaranteed, not occasional: the app switches station when
  it next *observes a state*. A Chosen that walks in during a firefight, while
  the game stays in `state_mission_combat` throughout, **will not change the
  music until the game moves you somewhere else.**

None of that is going to be fixed by trying harder at the log. Treat it as a
lovely thing when it fires and a non-event when it doesn't, and don't build a
pack that only makes sense if it always works.

### 🤨 Why a log file? That's a bit daft.

Yeah, a little.

Doing it "properly" means **DLL injection** — which, translated, is roughly performing surgery on the Avenger while it's still in flight, with a spanner, while Bradford shouts at you from the doorway. In XCOM 2 specifically, that route means crashes the instant you so much as glance at it sideways.

Watching a log file is unglamorous, mildly ridiculous, and **completely stable.** It's open source partly in the hope someone sharper than me eventually works out how to do this properly, inside Unreal itself. That's the dream. I got close. I did not get there.

### 🚿 Why does `-forcelogflush` matter so much?

XCOM **buffers** its log — writes in chunks instead of as things happen. Fine, most of the time. Not fine during a cinematic, which writes *absolutely nothing* while it's playing, so there's nothing around to push the buffer out early. News of a cutscene can arrive at the app **27 seconds late**, by which point your music has already thoroughly trampled it.

The flag switches the buffering off. Who adds it depends on what you launch:

| You launch with | What happens |
|---|---|
| **XCOM's own exe** | The app passes `-forcelogflush` on the command line for you. Nothing to do. |
| **A mod launcher (AML)** | The app can't — its argument would go to the *launcher*, not the game. So it offers to add the flag to AML's own argument list instead, backs the file up first, and only ever appends. If the flag later goes missing it says so in red. |

[More on this here](Troubleshooting#-music-plays-over-cinematics).

That same blocking is why the mod's cinematic watcher exists at all. Once XCOM starts a film it blocks its own script thread for the film's entire runtime, so `Movie Started` and `Movie Finished` routinely reach us in the *same read*, after the thing is over. No amount of cleverer log parsing fixes that. The mod has to shout **before** the block, which is what `CINE_ON` is.

### 🤫 Where the actual silencing lives

MMS reads its settings from **each mod's own `Config` folder.** The game does *not* copy mod config files into your `Documents` config folder, no matter what else ends up sitting in there.

So the app writes `XComShellSound.ini`, `XComStrategySound.ini` and `XComTacticalSound.ini` directly into the installed Anarchy Music Engine folder — rewriting them on every launch, so a Workshop update can never leave them stale. If you've somehow got two copies of the mod installed, all of them get written, because we can't know which one your launcher will pick.

**That's why the app needs to know where the mod is.** Without a path to those files, nothing gets silenced at all — this turned out to be the actual root cause of the old "two soundtracks at once" complaint. Normally the **Workshop Folder** answers it. If you're running a local ModBuddy build instead, **XiPod Folder Override** or **Addon Testing / Offline Mod Folder** answers it just as well, and the app will not nag you about the Workshop folder you haven't got.

### 🧪 Prove it without the game

Everything above is a claim about what happens when a line appears in a log file. The **Test Bench** — the eighth and last tab — is where you check it, no XCOM required.

Its own description says the point better than I can: *every button here writes a real line into a fake log, and the app reads it exactly the way it reads XCOM's.* Not a shortcut into the director, not a bus event published by hand — an actual line, written to an actual file, tailed by the actual watcher. If it works there it works in the game.

Press **Arm test mode** and the tab turns red, the app stops reading XCOM's log, and the buttons wake up. The sections are Transitions, Screens, *What the game and MMS write*, Cinematics, Cues, Console verbs — *"the same wire the game console writes"* — *Verbs that take a value*, Scenarios, *Replay a real session*, and a Speed control for the last two.

It ships visible in every build and it is always disarmed on startup. Disarmed, it writes nothing and the app tails your real log as normal — there's nothing to hide, and a feature with no way to switch it on is a feature nobody ever finds.

The one part that's source-only is *Replay a real session*: the captured logs live in `helpers/test_logs/` and aren't bundled into the exe, so that section is empty in a release build and says so.

### 🪟 The overlay is a second window, not a second mod

The in-game overlay (`Ctrl+Alt+R`) looks like it's part of XCOM. It isn't. It's a second window belonging to **our exe**, drawn over the top of the game — which is also why the app says, plainly: *the overlay only shows over XCOM in borderless-windowed mode. In exclusive fullscreen the game covers it.*

That distinction is the entire argument for it, in the owner's words: *"the mod works great because crashes are basically non-existent with the game. If the game crashes we know for certain it's not our mod."*

It's held to that in code rather than in good intentions. `src/gui/overlay.py` imports the engine, the director, the player and the library **exactly nowhere** — everything in and out goes over the bus, and `tests/test_overlay.py` walks the file's imports to make sure it stays that way. One convenient `from audio_engine import ...` would quietly cost the property with no symptom until somebody's campaign died for it.

---

## 🐍 Running from source

You need **Python 3.10+** (built and tested on 3.13). That's the whole requirement. **No ffmpeg install** — the decoder ships bundled inside the `av` package.

### The lazy way

1. Install [Python](https://www.python.org/downloads/). **Tick "Add Python to PATH"** on the very first screen. Skipping that box is a rite of passage nobody actually enjoys.
2. Grab the repo:
   ```bash
   # the source folder
   ```
3. Run **`launch.bat`**.

First run sets up a virtual environment, installs what it needs, and opens the app. Every run after that just launches straight in.

### By hand

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python src/main.py
```

Console only, no window:

```bash
python src/main.py --cli
```

Want to build the `.exe` yourself instead? **[Building the exe](Building-the-exe)**.

---

## 🧭 Setting it up

There is no setup wizard any more, and there are no settings windows. Everything lives in **one panel down the right-hand side of the main window**, always open, as eight tabs: **Options, Local Files, Effects, Addons, Stations, Updater, Comms Log, Test Bench**.

It opens on **Options** deliberately — so a broken setup is the first thing you see rather than something you go looking for. A path that's wrong or missing turns **red in the box itself**, and the title bar carries a plain "Settings incomplete, app won't work" line until it isn't.

New install? Set your **Game Launcher / AML** first, then press **Find my paths** — most of the rest can be worked out from it, and it never overwrites a path you've already set yourself.

**There is no Save button on Options**, and there isn't meant to be: a path is written the moment you finish typing it.

Under the music folder box sit the two controls that aren't paths, and a line saying which of them you need:

| | |
|---|---|
| **Create JSON File** | Makes the `STATE_` folders and writes a starter `xipod_settings.json` into your music folder. It never overwrites one that's already there, so pressing it twice is harmless |
| **Reset JSON File** | Starts that file over from the shipped one. Your current file is moved aside with the date on the end of its name rather than deleted |

> Your music plays perfectly well with no `xipod_settings.json` at all — the app reads the folders as it finds them. What you can't do without one is **rename a station or name a DJ**. The line above the buttons says which of the two situations you're in.
>
> **Reset is the only route in.** A settings file scaffolded before a change to the shipped one keeps the old wording for ever, by design: nothing else ever overwrites a file you might have edited.

### Must have paths

| Thing | Why |
|---|---|
| **Music Library Folder** | Wherever you want your tracks living. It builds every `STATE_*` folder inside it for you. |
| **Game Launcher / AML** | `XCom2.exe` or a mod launcher like AML. Used by the **Launch Game** button — and it's how the app knows whether it can add `-forcelogflush` itself. |
| **XCOM 2 Log File** | The file this whole app reads. Pick the *Logs folder* — `Launch.log` doesn't exist until XCOM has run once, and a file picker can't select a file that isn't there. |
| **Workshop Folder** | How the app finds the installed mod, which is where the MMS silencing settings have to be written. Also how community packs get found. Usually auto-detected. |
| **Game Config Folder** | Where XCOM stores user settings. Usually worked out from your log file. |

### Optional paths

Empty is a perfectly good answer to both of these and nothing will complain.

| Thing | Why |
|---|---|
| **XiPod Folder Override** | Where *our mod* lives, if it's somewhere the Workshop folder can't describe — a ModBuddy build, or a copy dropped in by hand. Setting it also satisfies the Workshop folder requirement. |
| **Addon Testing / Offline Mod Folder** | Two jobs, one box, because it's nearly always the same folder. An in-progress **music pack** dropped in here plays in-game as if you'd subscribed to it — and if you're running a local build of the **mod**, this finds its Config folder too. |

> 💡 `--setup` still exists but no longer opens anything. It just tells you setup lives on the Options tab, which it does.

### Where your settings actually live

Three files, and they don't hold the same kinds of thing. This trips people up, so:

| File | Where | What's in it |
|---|---|---|
| `xipod_config.json` | Next to the exe | Your **paths**, and how the app behaves — crossfade length, transition style, hotkeys, interface size, shuffle, and your VST and impulse response. Git-ignored; `xipod_config.example.json` shows the shape of it. |
| `XComXiPod.ini` | Your game config folder | Your on/off switches, volumes and effects **for each part of the game** — none of these are in the JSON — plus the track manifest the game reads. |
| `xipod_presets.json` | Next to the exe | Every preset you have saved, by the name you gave it. Empty on a fresh install; the owner's own presets are no longer shipped. |

`XComXiPod.ini` is the odd one out, and it's worth knowing why it's still an `.ini` at all: it is a **contract with the mod's UnrealScript**. The app is the only thing that writes it and reads it back at startup, which is how your choices for each part of the game survive a restart. The half XCOM reads is the `TrackList` manifest — `XiPodStates`, `XiPodTracks` and `XiPodStations` all walk it, which is how the console can list your tracks by where they play or by pack.

Two things worth knowing:

* XCOM reads that list **once, at launch**, and cannot be made to re-read it. Start the app first, then the game.
* It is no longer shared with anything else. The old in-game Mod Config Menu was **deleted** on 2026-08-22, and its controls live in the overlay now.

### Settings with no control at all

A handful of keys are deliberately config-file-only. They're not secret, they're just not worth a widget:

| Key | Default | What it does |
|---|---|---|
| `overlay_hotkey` | `Ctrl+Alt+R` | Summons the overlay. |
| `hotkey_play_pause` / `hotkey_next` / `hotkey_prev` | `Ctrl+Alt+P` / `N` / `B` | Global transport keys, registered by the app itself. Media keys work as values but aren't the default, because Windows would then hand us that key for the whole desktop — along with whatever else you had bound to it. Blank means "don't register this one". |

---

## 📦 What's in the box

| Path | What it is |
|------|-----------|
| `src/` | The app — audio engine, log watcher, GUI, overlay, addons, updater, setup, MMS config writer |
| `helpers/` | Data the app reads, and the reason so little is hardcoded: the list of places in the game, **every user-facing string in the app**, the cue vocabulary, filename tag roles, every line the station says on air, and six captured `Launch.log`s the Test Bench can replay — those last ones aren't bundled into the exe, so replays are a from-source thing |
| `audio/` | The tuning sting, plus the descriptor that declares it. It used to ship inside the Steam mod; it lives with the app now, because the mod is UnrealScript that never plays a sound and Steam overwrites the Workshop folder on every update |
| `impulses/` | Your own impulse responses for the convolution reverb. Git-ignored on purpose — an empty folder is the ordinary case |
| `modbuddy/` | The in-game Workshop mod (UnrealScript) — the watchers that spot where you are in the game, the cinematic watcher, the tactical watcher, and the developer-console commands |
| `modbuddy/Template/` | The old ModBuddy project template for music packs. Still on disk for the packs already built from it; **not** how you make one now — see the row below |
| `releases/_addon_template/` | The music pack template, shipped in the download as `Music Pack Template/`. A folder you copy: no SDK, no ModBuddy, nothing to compile |
| `addon_projects/` | The music packs authored in this repo, and the test packs the suite uses. Folders, not projects — there is nothing here to build |
| `tests/` | Unit + integration tests (`python -m unittest discover -s tests`) |
| `tools/` | Log-wrangling scripts — build a test log, scrub a real one, spool it back at the app, dry-run it |
| `music/` | Your library — ships as a set of empty `STATE_*` folders, waiting to be filled |
| `assets/` | Artwork, and the screenshots these wiki pages lean on |
| `non-steam/` | Mod zips for people who don't use the Workshop. These are cut by hand and can lag the mod source in `modbuddy/` — check the version on the zip before assuming it has the newest console commands |
| `launch.bat` | One-click launcher (builds the venv on its first run) |
| `make_release.py` | Builds a proper release. **Don't go calling Nuitka directly** — it regenerates the manual, refuses to package your own config, and names everything the updater expects. |
| `update_test.bat` | Test the updater against an old install without publishing a thing |
| `xipod_defaults.json` | The shipped presets, the INI defaults, and the cinematic timing data |

> 🎙️ **Want to rewrite SHEN, JAX and SILO from scratch?** `helpers/dialogue.json`. Every line the three of them say lives in that one file, with enough variants that they don't repeat themselves constantly. Edit it, restart the app, and the crew says whatever you like from then on. No code required.
