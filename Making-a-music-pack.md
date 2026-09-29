# 📦 The Complete Music Pack & Station Handbook

**How to build music packs, run radio stations, script format clocks, and host DJ personalities in Anarchy Music Engine.**

Whether you want to drop three favourite songs into the Avenger, build a full 24/7 radio station with custom jingles and adverts, or script dynamic combat music that reacts when a rookie panics and takes a dirt nap — you can do all of it right here.

**No SDK. No ModBuddy. No compiling UnrealScript.** Since Anarchy Music Engine reads files directly off the disk and hooks into game logs without injecting into the executable, creating packs is dead simple. You copy a folder, drop your audio in, fill in a few lines of JSON, and you're broadcast-ready.

> 🛸 **No mod launcher faff.** Listeners don't need to enable your pack in the Alternative Mod Launcher or the default 2K launcher. The app spots packs automatically on disk — players just flick the on/off switch in the **Addons** tab.

> 🌐 **Workshop, local folder, or a zip sent to a mate.** The engine searches three places: the Steam Workshop, your **Addon Testing / Offline Mod Folder**, and the listener's own music folder. That means you can zip up a pack and hand it to a friend without touching Steam — see [Handing a pack to a friend](#handing-a-pack-to-a-friend).

---

## Contents

- [⚖️ What you're allowed to upload](#-what-youre-allowed-to-upload)
- [🧰 What you'll need](#what-youll-need)
- [⚡ Quickstart: Build a pack in 5 minutes](#-quickstart-build-a-pack-in-5-minutes)
- [🎛️ The Big Three: Soundtrack, Station, or DJ?](#-the-big-three-soundtrack-station-or-dj)
- [💥 The Powerhouse: Combining Clock, Soundtrack, DJ, and Stations](#-the-powerhouse-combining-clock-soundtrack-dj-and-stations)
- [🕐 The Format Clock Deep-Dive](#-the-format-clock-deep-dive)
- [🗺️ Scoring the Battlefield](#-scoring-the-battlefield)
- [📻 Stations & The In-Game Dial](#-stations--the-in-game-dial)
- [🎚️ The Optional Bits & Audio FX](#-the-optional-bits--audio-fx)
- [🧪 Testing Your Pack](#5-test-it)
- [🚀 Uploading to Steam Workshop](#6-upload-it)
- [🔄 Updating an Existing Pack](#7-updating-a-pack-you-already-published)
- [🤝 Handing a Pack to a Friend](#handing-a-pack-to-a-friend)
- [🔧 Troubleshooting](#troubleshooting)
- [📚 Reference: Game States, Roles & Template Files](#-reference-tables)

---

## ⚖️ What you're allowed to upload

<details>
<summary><b>Click to expand legal notes and upload advice</b></summary>

Publishing audio to the Steam Workshop happens **under your own Steam account**, which makes it entirely your responsibility. Not ours. Not Valve's.

> **Just want your own tunes scoring your own campaign?** Drop your audio straight into your own `STATE_*` folders in your music directory and enjoy. Nothing leaves your PC, nothing touches Steam, and copyright concerns don't apply. That only kicks in when you publish something for the public to download.

*Not legal advice — we build mods, we don't wear powdered wigs. If you're genuinely unsure about a track, don't publish it.*

Realistically, people upload custom music packs all the time — that's how modding goes. But if you're going to share music, be smart about it:
- Radio station mixes (like custom GTA-style broadcasts), original music, DJ sets, podcasts, or game/film scores tend to sit in friendlier territory than ripping a Top 40 chart album straight off a streaming platform.
- **Applying audio effects** (radio filter, light vinyl crackle, slight room reverb, simulated shortwave interference) helps protect you. It fits the in-game resistance broadcast vibe, alters the master, and renders it useless as a pirated music download outside of XCOM.

You're broadcasting under the Anarchy Music Engine banner now. ADVENT's not the only authority that can pull your plug — so broadcast clever.
</details>

---

## What you'll need

1. **The template folder** — it ships with the engine. Look in your unzipped Anarchy Music Engine folder:
   ```
   AnarchyME_v<version>/
     Music Pack Template/
       xipod_addon_name/      <- copy this folder
   ```
2. **Your audio files** in any standard format: `.mp3`, `.ogg`, `.wav`, `.flac`, `.m4a`, `.opus`, `.wma`. No transcoding or re-encoding required.
3. **The Alternative Mod Uploader** (only needed if publishing to Steam Workshop):
   [Steam Workshop Link](https://steamcommunity.com/sharedfiles/filedetails/?id=1134322341). A standalone tool that handles uploads with zero SDK clutter.

> 🔄 **Converting from Music Modding System (MMS)?**
> If you already have MMS mods, you don't need to rebuild them from scratch or unpack `.upk` files by hand. The **MMS Converter** tab in the app discovers your installed MMS mods and extracts their audio into ready-to-use Anarchy Music Engine packs automatically!

---

## ⚡ Quickstart: Build a pack in 5 minutes

### 1. Copy the template
1. Copy the `xipod_addon_name` folder to a working directory of your choice.
2. Rename the folder to your pack's name using letters, numbers, and underscores (no spaces): e.g. `Lost_Sectors_Radio`, `Advent_Buster_OST`.
3. Rename the two project files inside so they match your folder name:
   ```
   Lost_Sectors_Radio/
     Lost_Sectors_Radio.XComMod     <- was xipod_addon_name.XComMod
     Lost_Sectors_Radio.x2proj      <- was xipod_addon_name.x2proj
   ```

| File | Purpose |
|---|---|
| `xipod_settings.json` | Master pack declaration (identity, folders, stations, fx, force). |
| `xipod_clock_soundtrack.json` | Running order for soundtrack packs. |
| `xipod_clock_station.json` | Running order for radio station packs. |
| `xipod_clock_dj.json` | Running order for DJ host packs. |
| `ModPreview.jpg` | Steam preview image and in-game overlay album art. |
| `<name>.XComMod` | Mod metadata file read by the uploader. |
| `<name>.x2proj` | Linking file for the uploader. |

### 2. Drop your audio in
Inside `Content/`, you'll find folders mapped to game states. Drop your audio files directly into the states you want to score:

| Name | When it plays |
|---|---|
| `STATE_SHELL_MENU` | Main menu |
| `STATE_AVENGER` | Avenger strategy deck |
| `STATE_GEOSCAPE` | Geoscape holographic map |
| `STATE_SQUADSELECT` | Squad loadout screen |
| `STATE_MISSION_EXPLORE` | In mission, concealed / stealth |
| `STATE_MISSION_COMBAT` | In mission, active combat firefight |
| `STATE_VICTORY` | Mission accomplished |
| `STATE_DEFEAT` | Squad wiped / mission failed |
| `STATE_RESISTANCE_RADIO` | Radio mode broadcast |

*Each of the first six states also supports a `_LOOP` variant (e.g. `STATE_AVENGER_LOOP`) for repeated track playback.*

- **Empty folders are safely skipped.** If you don't put music in a state, the game's default soundtrack keeps playing there.
- **No nested subfolders without a clock.** The app reads the files directly inside each folder. If you want deep genre trees or subfolders, use a format clock (explained below).

### 3. Say who your pack is
Open `xipod_settings.json` in Notepad. This file declares identity:
```json
{
  "name": "Lost Sectors Radio",
  "author": "Commander",
  "description": "Lo-fi beats and gritty post-invasion resistance synth.",
  "genres": ["synthwave", "lo-fi"]
}
```
*Never rename `xipod_settings.json` — that exact filename is how the engine discovers your pack.*

### 4. Say what it plays

Your pack can be one of three primary flavors:

| Type | What it does | How to declare it |
|---|---|---|
| **Soundtrack** | `xipod_clock_soundtrack.json` | Context-sensitive music that changes automatically with the game screen (ship, map, battle). Player never has to manually tune to it. | Default behavior! Just fill `folders` in `xipod_settings.json` or keep `xipod_clock_soundtrack.json`. |
| **Station** | `xipod_clock_station.json` | A radio station that sits on the in-game overlay dial (`Ctrl+Alt+R`). The player tunes in deliberately, and it stays playing across screens. | Add `"type": "radio"` or list station entries under `"dial"` in `xipod_settings.json`. |
| **DJ / Host** | xipod_clock_dj.json` | A personality pack with **no music of their own**. Jingles, idents, banter, and adverts that host the listener's own music library! | Add `"type": "host"` in `xipod_settings.json` and use `"yours": true` in the clock. |

Keep the one you need and delete the other two, or write everything directly into `xipod_settings.json`!

## 🎚️ The Optional Bits & Audio FX

### Protecting Your Audio: `fx`
Normally, players apply audio effect presets (reverb, radio EQ) to the game. If you have already mastered your tracks to sound like a vintage radio, double filtering sounds muddy. Override it in `xipod_settings.json`:
```json
"fx": "none"
```
Or apply overrides selectively by folder or role:
```json
"fx": {
  "folders": {
    "Content/radio_music": "none"
  },
  "roles": {
    "dj": "none"
  }
}
```
*(Folder rules beat role rules; role rules beat pack-wide rules.)*

### Forcing Loops: `force.loop`
For ambient background beds that should loop indefinitely on a screen rather than shuffling to another track:
```json
"force": {
  "loop": ["STATE_AVENGER", "STATE_GEOSCAPE"]
}
```

### Random Starting Points: `force.random_start`
For hour-long DJ mix sets or full radio rips where starting at 0:00 every time would mean never hearing the second half:
```json
"force": {
  "random_start": ["Content/long_mixes"]
}
```
Files in these folders drop in at a random point when tuned, exactly like catching a real broadcast in progress. Jingles and DJ speech always start cleanly at 0:00.

### Custom Tuning SFX: `sfx`
Customize the shortwave static heard when tuning into your station:
```json
"sfx": {
  "radio_switch": { "folder": "Content/sfx/static", "max_ms": 1500 }
}
```
*Tuning audio resolution order: Station's own SFX -> Music folder's SFX -> Addon pack SFX -> Base mod default SFX.*

### Custom Track Titles: `track_names`
Instead of having filenames like `combat_01.mp3` or `track_14.ogg` show up in the in-game overlay, map filenames to clean, readable song titles:
```json
"track_names": {
  "combat_01.mp3": "Viper's Nest - Tactical Mix",
  "track_14.ogg": "Resistance Underground (feat. Mox)"
}
```
*Mapped titles display cleanly in the overlay and console. Any track not mapped safely falls back to its filename on disk.*

## 5. Test it

**You don't need to launch XCOM to test your pack.**

1. In Anarchy Music Engine, open **Options** and set your **Addon Testing / Offline Mod Folder** to any working directory.
2. Place your pack folder inside it.
3. Head to the **Addons** tab and click **Refresh**. Your pack appears with a **TEST** badge and total track count. Tick it ON.
4. Switch to the **Test Bench** tab, click **Arm test mode**, and click each game state button to audition transitions and playback.
5. Click **Disarm** when finished.

*Cards display badges indicating pack origin: **TEST** (testing folder), **Workshop Folder** (Steam subscribed), or **Music Library Folder** (local music folder).*

---

## 6. Upload it

Upload using the [Alternative Mod Uploader](https://steamcommunity.com/sharedfiles/filedetails/?id=1134322341):

1. Launch Steam, then launch the Alternative Mod Uploader.
2. Click **Upload…** (top right) — **use this button once per new pack**.
3. Browse to your pack folder and select your `.XComMod` file.
4. Fill in details:
   - **Put `(XIPOD)` in your Steam Workshop title** (e.g. `Synthwave Resistance Radio (XIPOD)`). This makes your pack discoverable in the Workshop collection.
   - Replace `ModPreview.jpg` in your folder with custom cover art (keep under 1,000,000 bytes; 512×512 recommended). This also displays in the in-game overlay!
5. Click **Upload**, then select your `.x2proj` file when prompted.

---

## 7. Updating a pack you already published

> ⚠️ **DO NOT click the main "Upload…" button to update!**
> That creates an entirely new duplicate Workshop item and burns a fresh ID.

To update an existing pack:
1. In the Alternative Mod Uploader's item list, find your pack.
2. Click the **item row**.
3. Click **Upload a new version** or **Edit Item**.

**And you're done! Easy, right? Keep reading if you want to get even more creative with this...**

---

# I WANNA DO MORE!!!!

You are not forced to pick just *one* type. **You can combine all of them into a single, cohesive mod pack!**

Because you can do that! Imagine a single pack that provides:
1. **Atmospheric Background Soundtrack:** Moody synth on the Avenger and tense ambient music during stealth exploration.
2. **Dedicated In-Game Radio Station:** A dial station ("Resistance FM 101.4") that players can tune to whenever they want.
3. **Charismatic Radio DJ:** A presenter who pops in between songs on that station to crack jokes about Advent Burgers and whine about missing 99% hit chance shots.
4. **Adaptive Battlefield Combat:** Special combat music that automatically kicks in when facing down the Chosen.

Published examples collection:

https://steamcommunity.com/workshop/filedetails/?id=3785517540

Subscribe to these and have a look at the files to see how they're wired up:

* [Resistance Radio Remade](https://steamcommunity.com/sharedfiles/filedetails/?id=3803922248) - Radio station wiring with DJs
* [Absolute Cinema](https://steamcommunity.com/sharedfiles/filedetails/?id=3801229186) - Complete soundtrack replacement, including radio stations
* [XCOM: The Musical](https://steamcommunity.com/sharedfiles/filedetails/?id=3798400919) - Similar to the above, but a bit sillier

<details open>
<summary><b>Example JSON config for `xipod_settings.json` approach</b> — click to view</summary>

Here is how you wire the entire hybrid beast in `xipod_settings.json`:

```json
{
  "name": "Anarchy All-Stars Resistance Radio",
  "author": "Radio Free Earth",
  "description": "Full campaign soundtrack + Resistance dial radio with DJ Jax & reactive battle commentary.",
  "genres": ["synthwave", "rock", "talk"],

  "folders": {
    "STATE_AVENGER": "Content/soundtrack/avenger",
    "STATE_GEOSCAPE": "Content/soundtrack/geoscape",
    "STATE_MISSION_EXPLORE": "Content/soundtrack/explore",
    "STATE_MISSION_COMBAT": "Content/soundtrack/combat_default"
  },

  "dial": {
    "resistance_fm": {
      "name": "Resistance FM 101.4",
      "folder": "Content/radio_music"
    }
  },

  "stations": {
    "Resistance FM 101.4": {
      "host": "DJ Jax",
      "host_note": "Former skyranger pilot with questionable music taste and zero filter.",
      "state": "state_resistance_radio",
      "sfx": {
        "radio_switch": { "folder": "Content/sfx/shortwave", "max_ms": 1200 }
      },
      "clock": [
        { "pool": "Content/radio/jingles" },
        { "one_of": [
            { "pool": "Content/radio/dj_banter", "weight": 60, "pick": "sequential" },
            { "pool": "Content/radio/fake_ads", "weight": 40 }
          ],
          "name": "Station Break"
        },
        { "pool": "Content/radio_music", "count": 2 },
        { "role": "ident", "chance": 0.5 },
        { "pool": "Content/radio_music", "count": 2 }
      ]
    },

    "Combat In The Sewers": {
      "state": "state_mission_combat",
      "biome": "TUN",
      "clock": [
        { "pool": "Content/soundtrack/combat_sewers" }
      ]
    },

    "Chosen Assassin Encounter": {
      "state": "state_mission_combat",
      "chosen": "ChosenAssassin",
      "clock": [
        { "pool": "Content/soundtrack/combat_assassin" }
      ]
    }
  },

  "events": {
    "soldier_bleeding_out": {
      "clock": [
        { "pool": "Content/events/medic_urgent" }
      ]
    },
    "squad_wipe": {
      "clock": [
        { "pool": "Content/events/dj_eulogy", "pick": "once" },
        { "track": "Content/events/sad_bugle.mp3" }
      ]
    },
    "area_clear": {
      "clock": [
        { "pool": "Content/events/all_clear_chime", "chance": 0.4 }
      ]
    }
  },

  "fx": {
    "folders": {
      "Content/soundtrack/avenger": "none"
    },
    "roles": {
      "dj": "none"
    }
  },

  "force": {
    "loop": ["STATE_AVENGER", "STATE_GEOSCAPE"]
  }
}
```
</details>

---

## 🕐 The Format Clock Quick Rundown

A format clock is what radio stations use to schedule programming: e.g. *ident -> presenter -> 2 songs -> advert -> 3 songs*.

```json
{
  "version": 1,
  "stations": {
    "Wilderness Radio": {
      "state": "state_avenger",
      "clock": [
        { "pool": "jingles" },
        { "pool": "chatter/hosts", "pick": "sequential" },
        { "pool": "music/punk", "count": 2 },
        { "pool": "jingles" },
        { "pool": "chatter/adverts", "chance": 0.5 },
        { "pool": "music", "count": 3 }
      ]
    }
  }
}
```

Read that top to bottom and you can *hear* it. That's the entire idea.

---

## Your first station

<details open>
<summary><b>Quick 2-step setup</b></summary>

**1 · Make three folders inside `STATE_RESISTANCE_RADIO` and put something in each:**
```
STATE_RESISTANCE_RADIO/
    jingles/        <- three-second station idents
    chatter/        <- your DJ, talking
    music/          <- the actual songs
```

**2 · Write this into `xipod_settings.json`:**
```json
{
  "version": 1,
  "stations": {
    "My Station": {
      "state": "state_resistance_radio",
      "clock": [
        { "pool": "jingles" },
        { "pool": "music", "count": 3 },
        { "pool": "chatter" },
        { "pool": "music", "count": 3 }
      ]
    }
  }
}
```

> ⚠️ **Use forward slashes.** `D:/Music` is right, `D:\Music` breaks the file. A single backslash is an escape character in JSON and will prevent the file from loading.

</details>

---

## `state`: where in the game your station plays

A station names the part of the game it is tuned to:
```json
"My Station": { "state": "state_avenger", "clock": [ … ] }
```
The nine state names:
`state_shell_menu` · `state_avenger` · `state_geoscape` · `state_squadselect` ·
`state_mission_explore` · `state_mission_combat` · `state_victory` ·
`state_defeat` · `state_resistance_radio`

---

<a id="scoring-the-battlefield"></a>

## 🗺️ Scoring the battlefield

<details open>
<summary><b>Scoring by Biome, Mission Type, Chosen & Rulers</b> — click to inspect</summary>

A station can add an **extra condition** on top of `state`. That narrows it from "any mission" down to *some* missions. Different music in the sewers than downtown. A theme for the Assassin. Something ominous for a Retaliation.

### The six extra conditions

| Field | What it is | Where the value comes from | Example values |
|---|---|---|---|
| `biome` | The **kind of map**. Three letters out of the plot name the game loaded (`Plot_TUN_Sewer...` is `TUN`). | The game's own `LoadMap:` line. Free, no mod needed. | `ABN`, `CTY`, `TUN`, `TWN`, `RFT`, `RVS`, `SHN`, `SLM`, `WLD`. |
| `map` | The **exact map**, spelled the way the game loads it. | The game's own `LoadMap:` line. | `Plot_TUN_Sewer_Guerilla_02`, `Plot_ABN_LostAndAbandonedB` |
| `mission` | The **kind of mission**, by XCOM's own name for it. | Our mod's `XIPOD: FACT mission=…` line. | `MissionSource_GuerillaOp`, `MissionSource_Council`, `MissionSource_Retaliation`, `MissionSource_SupplyRaid`, `MissionSource_AvengerDefense`, `MissionSource_ChosenStronghold` |
| `chosen` | **Which Chosen** is on the field. | Our mod's `XIPOD: FACT chosen=…` line. | `ChosenAssassin`, `ChosenSniper`, `ChosenWarlock` |
| `ruler` | **Which Alien Ruler** is on the field. | Our mod's `XIPOD: FACT ruler=…` line. | `ViperKing`, `ArchonKing`, `BerserkerQueen` |
| `boss` | **Which mission boss** is on the field. | Our mod's `XIPOD: FACT boss=…` line. | `Sectopod_Markov` (Julian in Shen's Last Gift) |

<details>
<summary><b>All 22 mission sources XCOM 2 + WOTC ship</b></summary>

```
MissionSource_AlienNetwork          MissionSource_Multiplayer
MissionSource_AvengerDefense        MissionSource_PsiGate
MissionSource_BlackSite             MissionSource_RecoverFlightDevice
MissionSource_Broadcast             MissionSource_RescueSoldier
MissionSource_ChallengeMode         MissionSource_ResistanceOp
MissionSource_ChosenAmbush          MissionSource_Retaliation
MissionSource_ChosenAvengerAssault  MissionSource_Start
MissionSource_ChosenStronghold      MissionSource_SupplyRaid
MissionSource_Council
MissionSource_Final
MissionSource_Forge
MissionSource_GuerillaOp
MissionSource_LandedUFO
MissionSource_LostAndAbandoned
```

</details>

### The rule: the more you write, the more you win
> **Every extra condition a station writes must match. Among the stations that survive that, the one with the most conditions wins.**
- A station with no extra conditions matches everything as a general combat fallback.
- A station that has a condition and doesn't match is invisible.
- The most specific matching station wins.

</details>

---

## `pool`: the folder tree is your genre tree

A `pool` is a folder, **and everything underneath it**:
```
music/
    punk/
        1977/
        modern/
    calm/
```
- `"pool": "music"` plays punk, calm, and everything else.
- `"pool": "music/punk"` plays both punk folders.
- `"pool": "music/punk/1977"` plays just the old stuff.

---

## Or name your files instead: `role`

<details>
<summary><b>Tagging filenames and supported roles</b></summary>

Put a tag on the end of a filename and a line in your running order can ask for it by name:
```
anarchy_ident_jingle.mp3        <- a jingle
jax_on_advent_curfew_dj.mp3     <- the host talking
fake_ad_energy_drink_ad.mp3     <- an advert
Slipknot - Duality.mp3          <- no tag, so it is music
```

| Role | Also accepts |
|---|---|
| `music` | `track`, `song` — **the default**, so an untagged file is this |
| `jingle` | `ident`, `sting` |
| `dj` | `talk`, `chatter` |
| `transition` | `sweeper`, `stab`, `bump` |
| `ad` | `advert`, `spot`, `commercial` |
| `news` | `bulletin`, `report` |
| `id` | `legal`, `station` |
| `intro` | `open`, `signon` |
| `outro` | `close`, `signoff` |
| `bed` | `under` |
| `time` | `timecheck` |
| `weather` | `forecast` |

</details>

---

## Every setting a line can take

<details>
<summary><b>Table of all line settings</b></summary>

| Field | Default | What it does |
|---|---|---|
| `pool` | — | A folder to pick from, including everything under it. |
| `track` | — | One exact file, when only one thing will do. |
| `role` | — | Pick only files carrying this filename tag. Narrows a `pool`, or stands alone. |
| `one_of` | — | A list of choices. Plays exactly **one** of them. |
| `weight` | `1` | How often this choice wins inside a `one_of`. |
| `pick` | `random` | `random`, `sequential`, or `once`. |
| `count` | `1` | How many to play here before moving on. |
| `chance` | `1.0` | Play this line only some of the time. `0.5` is a coin flip. |
| `optional` | `true` | Leave it `true` and an empty line is silent. Set `false` for comms log warning. |
| `name` | folder name | What to call this line in the comms log. |
| `yours` | `false` | `true` — the listener's own records go here. |

</details>

---

## `one_of`: one line per break, never two

<details>
<summary><b>Clean presenter choices & weighted dice</b></summary>

`one_of` plays exactly one item from a list of choices:
```json
{ "one_of": [
    { "pool": "dj/stationid",    "weight": 34 },
    { "pool": "dj/introduction", "weight": 33 },
    { "pool": "dj/intomusic",    "weight": 33 }
  ],
  "name": "The host comes in" }
```
Make the weights add up to 100 and they read as clear percentages. An empty choice is automatically dropped and the shares are recalculated from the remaining items.

</details>

---

## Picking: rotation, in order, or once

| `pick` | Behaviour | Use it for |
|---|---|---|
| `random` *(default)* | Shuffle rotation — nothing repeats until everything in the folder has played. | Music, jingles, adverts |
| `sequential` | Plays in filename order (`01_`, `02_`) and remembers position. | Serialised stories, podcast episodes, numbered sets |
| `once` | Plays each file at most once per session. When used up, it stops. | One-off plot announcements, escalating funeral eulogies |

---

## EXPERIMENTAL! Events: making the station talk back

<details open>
<summary><b>12 Reactive Battle Triggers & Music Ducking</b></summary>

An **event** is a running order that fires when something happens in battle:
```json
{
  "version": 1,
  "events": {
    "soldier_bleeding_out": {
      "clock": [ { "role": "transition", "chance": 0.5 },
                 { "pool": "chatter/urgent" } ]
    },
    "squad_wipe": {
      "clock": [ { "pool": "chatter/eulogy" } ]
    },
    "area_clear": {
      "clock": [ { "role": "jingle", "chance": 0.25 } ]
    }
  }
}
```

The twelve triggers:
`soldier_bleeding_out` · `soldier_stabilised` · `soldier_down` · `soldier_unconscious` · `soldier_critical` ·
`last_soldier_standing` · `squad_wipe` · `enemies_sighted` · `enemy_killed` · `area_clear` ·
`chosen_appeared` · `ruler_appeared`

Music ducks by 12 dB automatically during events.

</details>

---

> **A line that finds nothing is skipped, and the running order moves on.**

An empty folder, missing file, or typo never halts the station. To receive a notice in the comms log when an important slot resolves to nothing, set `"optional": false`.

---

## A station's own sound

Customize the shortwave tuning sound:
```json
"Pirate FM": {
  "state": "state_avenger",
  "sfx": {
    "radio_switch": { "folder": "Content/sfx/shortwave", "max_ms": 1500 }
  },
  "clock": [ { "role": "jingle" }, { "role": "music", "count": 3 } ]
}
```

---

## How your DJ ends up in the game

A DJ is heard when:
- The listener assigns them to a station on the **Stations** tab.
- They press **Default station** on it.
- Or the listener tunes to your station on the overlay dial (`Ctrl+Alt+R`).

---

## Shipping a DJ with no music

Ship voice, jingles, and idents without music using `"yours": true`:
```json
{
  "stations": {
    "Boom-Bap Insurgency": {
      "host": "Valentine",
      "host_note": "Talks over the intro every single time. Sorry.",
      "clock": [
        { "pool": "Content/jingles" },
        { "role": "dj", "pool": "Content/links", "pick": "sequential" },
        { "yours": true, "count": 2 },
        { "role": "dj", "pool": "Content/links" },
        { "yours": true, "count": 1 }
      ]
    }
  }
}
```

---

## Shipping a station as a pack

Put the same `stations` section in your pack's `xipod_settings.json`.
- Folder paths start at your pack (e.g. `"pool": "Content/jingles"`).
- Pack stations appear on the listener's dial under your pack's name.

---

## A full worked example

<details open>
<summary><b>Complete Wilderness Radio Clock & Events (JSON)</b></summary>

```json
{
  "version": 1,

  "stations": {
    "Wilderness Radio": {
      "state": "state_resistance_radio",
      "clock": [
        { "pool": "STATE_RESISTANCE_RADIO/jingles" },
        { "one_of": [
            { "pool": "STATE_RESISTANCE_RADIO/chatter/hosts", "weight": 70,
              "pick": "sequential" },
            { "pool": "STATE_RESISTANCE_RADIO/chatter/adverts", "weight": 30 }
          ],
          "name": "the break" },
        { "pool": "STATE_RESISTANCE_RADIO/music/punk", "count": 2 },
        { "pool": "STATE_RESISTANCE_RADIO/jingles" },
        { "role": "news", "chance": 0.2 },
        { "pool": "STATE_RESISTANCE_RADIO/music", "count": 3 }
      ]
    }
  },

  "events": {
    "squad_wipe": {
      "clock": [
        { "pool": "STATE_RESISTANCE_RADIO/jingles/static" },
        { "pool": "STATE_RESISTANCE_RADIO/chatter/grim", "pick": "once" },
        { "track": "STATE_RESISTANCE_RADIO/music/requiem/Adagio.mp3" }
      ]
    },
    "area_clear": {
      "clock": [ { "role": "jingle", "chance": 0.25 } ]
    }
  }
}
```
</details>

---

## Troubleshooting

- **Pack doesn't appear in Addons:** Click **Refresh**. Verify the file is named `xipod_settings.json` (not `xipod_settings.json.txt`). Verify JSON syntax with no stray commas or unescaped backslashes.
- **Pack appears with 0 tracks:** Ensure audio files sit directly in the state folders, not buried in sub-subfolders (unless specified via format clock).
- **Pack has tracks but nothing plays:** Check that the game state you're on has audio assigned. Make sure forward slashes (`/`) are used in JSON paths.
- **Station not appearing on dial:** Verify `"type": "radio"` is set, or that the station is declared in `"dial": { ... }` in `xipod_settings.json`. Remember that `type` cannot be set from a clock file.
- **DJ has no music:** A DJ pack requires the listener to assign it to a station pointing at their music library. Check that the station card has a valid music folder selected.

Alright, that covers just about everything. Have fun!