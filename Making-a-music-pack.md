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
<summary><b>Click to expand legal notes and upload advice</b> — avoid getting your Steam account slapped</summary>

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

<details open>
<summary><b>The Core Steps (1 to 4)</b> — click to collapse</summary>

### 1. Copy the template
1. Copy the `xipod_addon_name` folder to a working directory of your choice.
2. Rename the folder to your pack's name using letters, numbers, and underscores (no spaces): e.g. `Lost_Sectors_Radio`, `Advent_Buster_OST`.
3. Rename the two project files inside so they match your folder name:
   ```
   Lost_Sectors_Radio/
     Lost_Sectors_Radio.XComMod     <- was xipod_addon_name.XComMod
     Lost_Sectors_Radio.x2proj      <- was xipod_addon_name.x2proj
   ```

### 2. Drop your audio in
Inside `Content/`, you'll find folders mapped to game states. Drop your audio files directly into the states you want to score:
```
Content/STATE_AVENGER/          <- music for the Avenger ship
Content/STATE_GEOSCAPE/         <- music for the world map
Content/STATE_MISSION_COMBAT/   <- music for firefights
Content/STATE_MISSION_EXPLORE/  <- music for stealth / concealed exploration
```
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
The template includes three running-order files:
- `xipod_clock_soundtrack.json` — changes music as the player moves around the game (Avenger, Geoscape, Combat). **Most packs use this.**
- `xipod_clock_station.json` — custom radio station tuned via the dial.
- `xipod_clock_dj.json` — a voice host who talks between records.

Keep the one you need and delete the other two, or write everything directly into `xipod_settings.json`!

</details>

---

## 🎛️ The Big Three: Soundtrack, Station, or DJ?

Your pack can be one of three primary flavors:

| Type | What it does | How to declare it |
|---|---|---|
| **Soundtrack** | Context-sensitive music that changes automatically with the game screen (ship, map, battle). Player never has to manually tune to it. | Default behavior! Just fill `folders` in `xipod_settings.json` or keep `xipod_clock_soundtrack.json`. |
| **Station** | A radio station that sits on the in-game overlay dial (`Ctrl+Alt+R`). The player tunes in deliberately, and it stays playing across screens. | Add `"type": "radio"` or list station entries under `"dial"` in `xipod_settings.json`. |
| **DJ / Host** | A personality pack with **no music of their own**. Jingles, idents, banter, and adverts that host the listener's own music library! | Add `"type": "host"` in `xipod_settings.json` and use `"yours": true` in the clock. |

---

## 💥 The Powerhouse: Combining Clock, Soundtrack, DJ, and Stations

Here is where Anarchy Music Engine truly shines. You are not forced to pick just *one* type. **You can combine all of them into a single, cohesive mod pack!**

Because you can do that! Imagine a single pack that provides:
1. **Atmospheric Background Soundtrack:** Moody synth on the Avenger and tense ambient music during stealth exploration.
2. **Dedicated In-Game Radio Station:** A dial station ("Resistance FM 101.4") that players can tune to whenever they want.
3. **Charismatic Radio DJ:** A presenter who pops in between songs on that station to crack jokes about Advent Burgers and whine about missing 99% hit chance shots.
4. **Adaptive Battlefield Combat:** Special combat music that automatically kicks in when fighting in sewers (`TUN`) or facing down the Chosen Assassin.
5. **Dynamic Event Interruptions:** Custom voice lines that duck the music when a soldier bleeds out or when the squad pulls off a flawless area wipe!

> 📻 **Real-World Showcase: [Resistance Radio Remade (XIPOD)](https://steamcommunity.com/sharedfiles/filedetails/?id=3803922248)**
>
> <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3803922248">
>   <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_covers/mod_resistance_radio_remade.jpg" alt="Resistance Radio Remade" align="left" width="130" hspace="14">
> </a>
>
> Rebuilt from the ground up for Anarchy Music Engine from the original [Resistance Radio mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2863096697). It features eight full radio stations across blues, hip-hop, dance, classic rock, rock, metal, pop, and electro with baked reverb, exact track selection from the overlay, and auto-assigned DJ packs (Roy Hollis, Boom-Bap Steele, Roxy, Valentine Sable, Jetpack Jimmy, Duke Van Halen, Sister Don Daddy Cool, and DJ Donk On It)!
>
> <br clear="left">

<details open>
<summary><b>🔥 Full Multi-Layer Hybrid Recipe (JSON)</b> — click to view</summary>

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

### Why this setup is legendary:
- **Zero collisions:** Background soundtrack handles normal gameplay seamlessly.
- **Dial station:** Players can open the overlay and switch over to Resistance FM at any time.
- **Context-aware combat:** If the mission is in the sewers, "Combat In The Sewers" overrides the default combat music. If the Assassin appears, her boss theme takes top priority!
- **Battlefield reactivity:** When a soldier goes down, the game ducks music by 12 dB and plays your panic transmission.

</details>

---

## 🕐 The Format Clock Deep-Dive

<details>
<summary><b>Click to expand Format Clock mechanics</b> — pools, roles, picking rules, and weighted breaks</summary>

A format clock is what radio stations use to schedule programming: e.g. *ident -> presenter -> 2 songs -> advert -> 3 songs*.

### 1. `pool`: Folder Tree is Your Genre Tree
`pool` points to a folder, and picks from **everything underneath it**:
```json
{ "pool": "Content/music/rock" }
```
- Pointing at `Content/music` plays everything in all rock, punk, and metal subfolders.
- Pointing at `Content/music/rock/grunge` narrows it down strictly to grunge.

### 2. `role`: Tagging Filenames
Instead of making folders for every single bumper or jingle, append a tag to your filename:
```
station_ident_jingle.mp3      -> jingle
dj_morning_rant_dj.mp3        -> dj
fake_gene_therapy_ad.mp3      -> ad
CombatTrack01.mp3             -> no tag, defaults to music
```
Supported roles: `music`, `jingle`, `dj`, `transition`, `ad`, `news`, `id`, `intro`, `outro`, `bed`, `time`, `weather`.
*(Only the last two parts of the filename separated by `_` or `-` are inspected, so `The_DJ_Song.mp3` stays music!)*

### 3. Slot Parameters
Every slot inside `"clock": [ ... ]` can take:
| Key | Default | What it does |
|---|---|---|
| `pool` | — | Folder path to draw tracks from. |
| `track` | — | One exact audio file path. |
| `role` | — | Filter by filename tag (e.g. `"role": "jingle"`). |
| `count` | `1` | Number of tracks to play before advancing. |
| `chance` | `1.0` | Probability of playing this slot (`0.5` = 50% coin flip). |
| `pick` | `random` | Selection mode: `random` (shuffle rotation), `sequential` (plays 01, 02 in order and remembers position), or `once` (plays each file once per campaign, then stops). |
| `one_of` | — | Weighted list of choices. Exactly **one** choice plays. |
| `yours` | `false` | If `true`, plays from the **listener's personal music library**! |
| `optional` | `true` | If `false`, logs a warning in the comms log if the folder is empty. |

### 4. `one_of`: Smooth Presenter Breaks
Don't use `chance` on multiple consecutive DJ lines — you'll end up with awkward silence 30% of the time and the DJ talking twice 20% of the time. Use `one_of`:
```json
{ "one_of": [
    { "pool": "Content/dj/idents", "weight": 50 },
    { "pool": "Content/dj/stories", "weight": 30, "pick": "sequential" },
    { "pool": "Content/dj/rants", "weight": 20 }
  ],
  "name": "Host Break"
}
```
Weights represent percentage shares. If one folder is empty, its share is automatically redistributed among the remaining choices so the station never stalls or falls silent.

### 5. `yours: true` — Shipping a DJ with No Music
Want to create a personality pack without copyright worries? Ship the DJ chatter, jingles, and idents, but use `"yours": true` for music slots:
```json
{
  "stations": {
    "Guerilla DJ": {
      "host": "Echo",
      "host_note": "Broadcasting from somewhere in Sector 4.",
      "clock": [
        { "pool": "Content/jingles" },
        { "role": "dj", "pool": "Content/chatter" },
        { "yours": true, "count": 3 }
      ]
    }
  }
}
```
The listener assigns Echo to their own station, points it at 4,000 of their own songs, and your DJ hosts their library!

</details>

---

## 🗺️ Scoring the Battlefield

<details>
<summary><b>Click to expand battlefield conditions & reactive events</b> — scoring biomes, missions, and Chosen</summary>

You can set up custom tactical stations that take over during missions based on exact battlefield conditions.

### The Six Match Conditions
Inside a station definition, combine `state: "state_mission_combat"` with:
| Condition | Detects | Examples |
|---|---|---|
| `biome` | Three-letter biome prefix from the map plot | `TUN` (Tunnels/Sewers), `CTY` (City Center), `ABN` (Abandoned), `TWN` (Small Town), `SLM` (Slums), `WLD` (Wilderness) |
| `map` | Exact map name loaded | `Plot_TUN_Sewer_Guerilla_02`, `Plot_ABN_LostAndAbandonedB` |
| `mission` | Specific mission source | `MissionSource_GuerillaOp`, `MissionSource_Retaliation`, `MissionSource_SupplyRaid`, `MissionSource_Council`, `MissionSource_AvengerDefense`, `MissionSource_ChosenStronghold` |
| `chosen` | Which Chosen is active | `ChosenAssassin`, `ChosenSniper`, `ChosenWarlock` |
| `ruler` | Which Alien Ruler is active | `ViperKing`, `ArchonKing`, `BerserkerQueen` |
| `boss` | Named mission boss | `Sectopod_Markov` (Julian in Shen's Last Gift) |

### Specificity Rule
> **Every condition a station specifies must match. The matching station with the most conditions wins.**
- A station with 0 conditions (`state_mission_combat`) is your general combat fallback.
- A station with `biome: "TUN"` wins in sewers over the general station.
- A station with `biome: "TUN"` AND `chosen: "ChosenAssassin"` beats everything when facing the Assassin underground!

### 💥 Reactive Battlefield Events
Events trigger in real time when combat situations unfold, immediately ducking the music by 12 dB:
```json
"events": {
  "soldier_bleeding_out": {
    "clock": [ { "pool": "Content/events/medic_call" } ]
  },
  "squad_wipe": {
    "clock": [ { "pool": "Content/events/funeral_march", "pick": "once" } ]
  }
}
```
Supported event triggers:
- `soldier_bleeding_out` · `soldier_stabilised` · `soldier_down` · `soldier_unconscious` · `soldier_critical`
- `last_soldier_standing` · `squad_wipe`
- `enemies_sighted` · `enemy_killed` · `area_clear`
- `chosen_appeared` · `ruler_appeared`

*Events have built-in cooldowns and priority arbitration so multiple clips never talk over each other.*

</details>

---

## 📻 Stations & The In-Game Dial

<details>
<summary><b>Click to expand Station UI controls & configuration</b></summary>

Stations can be built by pack authors or crafted directly by players in the app's **Stations** tab:

1. **Creating a station in GUI:** Type a name, hit **Create station**, choose a music folder with **Browse…**, and tick the game screens it plays on.
2. **Default Station:** When multiple stations claim the same screen (e.g. two stations claiming the Avenger), the **Default station** button decides which one starts on launch.
3. **Assigning a DJ:** Pick any installed DJ pack from the dropdown. Audition them beforehand using **Preview Jingle** and **Preview DJ**.
4. **Songs between links:** Controls how many tracks play between DJ appearances (starts at 5 by default).
5. **Break filters:** Toggle check boxes for *Jingles*, *Station idents*, *Ads*, *News*, *Weather*, or specific DJ banter styles (*Stories*, *Rants*).
6. **In-game dial (`Ctrl+Alt+R`):** Shows active stations and allows immediate manual tuning while in-game.

</details>

---

## 🎚️ The Optional Bits & Audio FX

<details>
<summary><b>Click to expand FX overrides, looping, and random start</b></summary>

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

</details>

---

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

---

## Handing a pack to a friend

Share packs directly without Steam:
1. Zip up your pack folder.
2. Give your pack an `"id"` in `xipod_settings.json`:
   ```json
   {
     "name": "My Pack",
     "id": "my-unique-pack-id"
   }
   ```
   *(The `"id"` preserves enabled/disabled states across folder renames).*
3. Have your friend unzip the folder directly into their **Music Library Folder** (beside their `STATE_*` folders, never inside one).
4. Click **Refresh** in the **Addons** tab and enable it!

---

## Troubleshooting

<details>
<summary><b>Click to expand common issues & fixes</b></summary>

- **Pack doesn't appear in Addons:** Click **Refresh**. Verify the file is named `xipod_settings.json` (not `xipod_settings.json.txt`). Verify JSON syntax with no stray commas or unescaped backslashes.
- **Pack appears with 0 tracks:** Ensure audio files sit directly in the state folders, not buried in sub-subfolders (unless specified via format clock).
- **Pack has tracks but nothing plays:** Check that the game state you're on has audio assigned. Make sure forward slashes (`/`) are used in JSON paths.
- **Station not appearing on dial:** Verify `"type": "radio"` is set, or that the station is declared in `"dial": { ... }` in `xipod_settings.json`. Remember that `type` cannot be set from a clock file.
- **DJ has no music:** A DJ pack requires the listener to assign it to a station pointing at their music library. Check that the station card has a valid music folder selected.

</details>

---

## 📚 Reference Tables

<details>
<summary><b>Folder Names (Game States)</b></summary>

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

</details>

<details>
<summary><b>Template Files Reference</b></summary>

| File | Purpose |
|---|---|
| `xipod_settings.json` | Master pack declaration (identity, folders, stations, fx, force). |
| `xipod_clock_soundtrack.json` | Running order for soundtrack packs. |
| `xipod_clock_station.json` | Running order for radio station packs. |
| `xipod_clock_dj.json` | Running order for DJ host packs. |
| `ModPreview.jpg` | Steam preview image and in-game overlay album art. |
| `<name>.XComMod` | Mod metadata file read by the uploader. |
| `<name>.x2proj` | Linking file for the uploader. |

</details>
