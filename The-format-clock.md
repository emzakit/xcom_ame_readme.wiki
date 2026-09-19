# 🕐 Programme your own station: The Format Clock

**How to give a station a running order instead of a shuffle.**

> 📦 **Full Music Pack & Station Guide:** The format clock is now fully integrated into the master guide: **[Making a music pack → The Format Clock Deep-Dive](Making-a-music-pack#-the-format-clock-deep-dive)**. Head over there if you're building a pack that combines format clocks with custom soundtracks, DJs, and live battlefield events!

Radio people call a written running order a **format clock**. That's all the name means: an ident, then the host saying something, then a couple of tracks, then an advert — rather than your music just cycling round.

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

## Contents

- [Where the file goes](#where-the-file-goes)
- [Your first station](#your-first-station)
- [`state`: where in the game your station plays](#state-where-in-the-game-your-station-plays)
- [🗺️ Scoring the battlefield](#-scoring-the-battlefield) — *map, mission type, Chosen and Rulers*
- [`pool`: the folder tree is your genre tree](#pool-the-folder-tree-is-your-genre-tree)
- [Or name your files instead: `role`](#or-name-your-files-instead-role)
- [Every setting a line can take](#every-setting-a-line-can-take)
- [`one_of`: one line per break, never two](#one_of-one-line-per-break-never-two)
- [Picking: rotation, in order, or once](#picking-rotation-in-order-or-once)
- [Events: making the station talk back](#events-making-the-station-talk-back)
- [The rule that stops it breaking](#the-rule-that-stops-it-breaking)
- [A station's own sound](#a-stations-own-sound)
- [How your DJ ends up in the game](#how-your-dj-ends-up-in-the-game)
- [Shipping a DJ with no music](#shipping-a-dj-with-no-music) — *the one that changes what a pack can be*
- [Shipping a station as a pack](#shipping-a-station-as-a-pack)
- [Troubleshooting](#troubleshooting)
- [A full worked example](#a-full-worked-example)

---

## Where the file goes

One file, called exactly `xipod_settings.json`, in the top level of your music folder — the same folder your `STATE_*` folders live in. It's a plain text file you can open in Notepad.

```
music/
    xipod_settings.json         <- here
    STATE_AVENGER/
    STATE_RESISTANCE_RADIO/
        jingles/
        chatter/
        music/
```

**Don't have one? Nothing changes.** No file means the app behaves normally — your `STATE_*` folders play the way they always did.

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

## Events: making the station talk back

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

## The rule that stops it breaking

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
No music in the pack means zero copyright issues and zero bandwidth bloat.

---

## Shipping a station as a pack

Put the same `stations` section in your pack's `xipod_settings.json`.
- Folder paths start at your pack (e.g. `"pool": "Content/jingles"`).
- Pack stations appear on the listener's dial under your pack's name.

---

## Troubleshooting

<details>
<summary><b>Quick fixes for common clock issues</b></summary>

- **Nothing happens:** Verify file is `xipod_settings.json` and has `"state"` specified.
- **Line never plays:** Check folder spelling or role tag. Tag must be in the last two underscore-separated chunks of the filename.
- **Banter restarts every time:** Set `"pick": "sequential"` instead of `random`.
- **Event never fires:** Check trigger spelling against the 12 supported event names above.

</details>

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
