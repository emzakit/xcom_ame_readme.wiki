# 🕐 Programme your own station

**How to give a station a running order instead of a shuffle.** This page is for you if you want an ident, then the host saying something, then a couple of tracks, then an advert — rather than your music just cycling round.

It involves editing one small text file by hand. If that isn't your thing, you don't need any of it: the app plays your folders perfectly well without it, and the **Stations** tab makes stations with no typing at all — that's [Stations](Stations).

Radio people call a written running order a **format clock**. That's all the name means, and it's what the app calls one too.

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

The app writes a starter one there the first time it sets your music folder up. Open it and add a `stations` section.

**There is one file and there always will be.** Station names, hosts, what they play, the events they react to, the sound they make — all of it lives here. Nothing else is read.

```
music/
    xipod_settings.json         <- here
    STATE_AVENGER/
    STATE_RESISTANCE_RADIO/
        jingles/
        chatter/
        music/
```

**Don't have one? Nothing changes.** No file means the app behaves exactly as it always has — your `STATE_*` folders play the way they always did. You only get a running order if you ask for one, and deleting the file puts everything back.

---

## Your first station

**1 · Make three folders inside `STATE_RESISTANCE_RADIO` and put something in each.**

```
STATE_RESISTANCE_RADIO/
    jingles/        <- three-second station idents
    chatter/        <- your DJ, talking
    music/          <- the actual songs
```

**2 · Write this into `xipod_settings.json`.**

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

That's a working station. Ident, three songs, the host says something, three more songs, back to the top. Every trip round the loop draws fresh tracks.

**`pool` is the folder to pick from**, and folder paths start at your music folder. So `"pool": "jingles"` looks for a folder called `jingles` sitting right next to your `STATE_*` folders.

To reach the one inside `STATE_RESISTANCE_RADIO`, write the whole way down:

```json
{ "pool": "STATE_RESISTANCE_RADIO/jingles" }
```

You can also point at music somewhere else entirely, with a full path. Your music folder is yours; the app won't argue.

```json
{ "pool": "D:/Music/Soundtracks/Ambient" }
```

> ⚠️ **Use forward slashes.** `D:/Music` is right, `D:\Music` breaks the file — the same trap as `xipod_config.json`. A single backslash means something special in this kind of file, and the file won't load.

---

## `state`: where in the game your station plays

**This is the line that makes a station play, and it is easy to leave out.**

A station names the part of the game it is tuned to. Without one it is tuned to nothing — it loads without a single complaint, warns about nothing, appears in no list, and is never heard.

```json
"My Station": { "state": "state_avenger", "clock": [ … ] }
```

The nine names, which are the same ones your `STATE_*` folders use:

`state_shell_menu` · `state_avenger` · `state_geoscape` · `state_squadselect` ·
`state_mission_explore` · `state_mission_combat` · `state_victory` ·
`state_defeat` · `state_resistance_radio`

Two stations may claim the same one. Yours is read before any pack's, so yours wins.

---

<a id="scoring-the-battlefield"></a>

## 🗺️ Scoring the battlefield

**This is the one nobody finds on their own, so here it is in full.**

A station can add an **extra condition** on top of `state`. That narrows it from "any mission" down to *some* missions. Different music in the sewers than downtown. A theme for the Assassin. Something ominous for a Retaliation.

There are six of them, they all work the same way, and there is **no folder trick for any of it** — you cannot make a `STATE_MISSION_COMBAT_CHOSEN` folder and have it picked up. These conditions only exist inside a running order, which is why this section lives on this page.

### The six extra conditions

| Field | What it is | Where the value comes from | Example values |
|---|---|---|---|
| `biome` | The **kind of map**. Three letters out of the plot name the game loaded — `Plot_TUN_Sewer_Guerilla_02` is `TUN`. | The **game's own** `LoadMap:` line. Free, no mod needed. | `ABN` `CTY` `TUN` `TWN` — the four that turn up in our real captures. XCOM ships more (`RFT`, `RVS`, `SHN`, `SLM`, `WLD` all appear in logs here) and a plot pack may add its own. |
| `map` | The **exact map**, spelled the way the game loads it. Use it where `biome` is too broad — Shen's Last Gift and Lost and Abandoned each load several maps in a row and all the parts share one biome. | The **game's own** `LoadMap:` line. Free, no mod needed. | `Plot_TUN_Sewer_Guerilla_02` `Plot_ABN_LostAndAbandonedB` `Plot_RFT_LostTowersB_01` |
| `mission` | The **kind of mission**, by XCOM's own name for it. | Our mod's `XIPOD: FACT mission=…` line, written once when the mission screen comes up. | `MissionSource_GuerillaOp` `MissionSource_Council` `MissionSource_Retaliation` `MissionSource_SupplyRaid` `MissionSource_AvengerDefense` `MissionSource_BlackSite` `MissionSource_Forge` `MissionSource_PsiGate` `MissionSource_LostAndAbandoned` `MissionSource_ChosenAmbush` `MissionSource_ChosenStronghold` `MissionSource_Final` — and ten more, listed below |
| `chosen` | **Which Chosen** is on the field. | Our mod's `XIPOD: FACT chosen=…` line. | `ChosenAssassin` `ChosenSniper` `ChosenWarlock` — and their `M2` / `M3` / `M4` upgrades, e.g. `ChosenAssassinM3` |
| `ruler` | **Which Alien Ruler** is on the field. | Our mod's `XIPOD: FACT ruler=…` line. | `ViperKing` `ArchonKing` `BerserkerQueen` |
| `boss` | **Which mission boss** is on the field. | Our mod's `XIPOD: FACT boss=…` line. | `Sectopod_Markov` — Julian, at the end of Shen's Last Gift. Not `Julian`: that is the voice on the intercom, not the machine. |

<details>
<summary><b>All 22 mission sources XCOM 2 + WOTC ship</b> — click to expand</summary>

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

Overhaul mods ship their own, and those work too — nothing checks this list.
A mission source we've never heard of just becomes a condition nothing matches,
which is the same nothing as a biome you didn't write a station for.

⚠️ **Three game modes report nothing at all**: Tactical Quick Launch,
Challenge Mode and Skirmish have no mission site behind them, so the mod writes
no line and the condition is simply absent. Whatever `mission` was last set
stays set until a mission that does report one comes along.

</details>

**Write the game's own spelling.** We never turn these into friendlier words. A tidier name invented by us would be a second name for something XCOM already named, and a mod adding a 23rd mission source would then need *us* to rebuild before you could use it. Whatever the game calls it is what you write.

**Capital letters don't matter.** `"biome": "tun"` matches `TUN`, and `"mission": "missionsource_council"` matches the game's spelling. A field that only works when you guessed the capitals right is the worst kind of bug — it works sometimes.

### 🔍 How to find out what yours are called

Don't guess. **The app tells you, in the Comms Log tab, every mission you play:**

```
>> Mission map: Plot_TUN_Sewer_Guerilla_02 (TUN)
   Battlefield: mission source MissionSource_GuerillaOp
   Battlefield: ChosenAssassin is on the field
```

Play a mission, read those three lines, copy the words. That is the whole method, and it beats any list this page could print — including a modded Chosen or a plot pack's own biome code, which no list here could know about.

### The rule: the more you write, the more you win

One sentence, and everything else follows from it:

> **Every extra condition a station writes must match. Among the stations that survive that, the one with the most conditions wins.**

Three behaviours follow:

- **A station with no extra conditions matches everything**, and sits at the bottom. That is your general-purpose combat station, and it is what you already have.
- **A station that has a condition and doesn't match is invisible** — not a fallback, *gone*. Your sewer station will never play downtown. "My sewer station playing on a rooftop" is worse than not having written it.
- **The most specific one wins.** So you can ship a general station and an Assassin-specific one side by side and they don't fight.

If two stations have the same number of conditions, **yours beats a pack's** — your own file is read first, and first in wins a tie.

### ⏱️ They don't all last the same length of time, and you'll notice

| | When it becomes true | When it stops |
|---|---|---|
| `biome` / `map` | The map load, before the mission has even drawn | Replaced by the next map load |
| `mission` | The moment the mission screen comes up | The next mission that reports one |
| `chosen` / `ruler` / `boss` | **Mid-mission, when they show up** | The next map load — i.e. "for the rest of this mission" |

The map and the mission type are decided before the first shot and cannot change. **An enemy arrives**, minutes in, and once it has arrived it stays set even if the thing retreats. That is deliberate — the Assassin having shown up is a fact about this mission from then on.

> ### ⚠️ And the catch, stated up front
>
> **A Chosen appearing during a firefight will not change the music until you move somewhere else in the game.** The station is picked again only when the app notices you are somewhere new, and a mission that stays in combat all the way through never gives it that. Move to explore and back, or finish the mission, and you will hear it.
>
> Picking again on the spot would mean the track changing mid-fight because of something you cannot see arriving, which is a bigger decision than anyone wanted to make quietly. So it is written down instead of hidden.

### 🧪 …and enemy detection is genuinely experimental

Be honest with yourself about this before you spend a weekend on Chosen themes.

`biome` is solid — it comes off a line the **game itself** writes for every map it loads, and it needs nothing from us. `mission` is nearly as good; it is one line from our mod, written once, when the mission starts.

**`chosen` and `ruler` are the shaky ones, and here is exactly why.** We cannot plug into XCOM — everything we know, we know because a line appeared in a log file. So the mod **checks the list of everyone on the battlefield twice a second** and compares each one against a **fixed list** of Chosen and Ruler names built into it. When it spots one, it writes one line and hopes.

Which means:

- **A modded Chosen or a fourth Ruler is invisible.** The list is fifteen fixed names baked into the mod.
- **It fires when a Chosen is *on the map*** — not when they switch on and come for you.
- **A detection can simply be missed.** `Launch.log` is shared by every mod you have installed, and the game holds lines back instead of writing them out straight away unless you've set `-forcelogflush`. A line that doesn't reach us doesn't reach us, and nothing anywhere will tell you it happened.

None of that is fixable by trying harder at the log — it is the price of not injecting code into a game we would rather not crash. [There's a longer version of this argument on the How it works page](How-it-works#-enemy-type-detection-is-buggy-and-very-experimental).

**So: write the general station first, and treat the specific ones as a delightful extra.** A pack that only makes sense when the Assassin theme fires is a pack that mostly doesn't make sense.

### 📋 A worked example, start to finish

Five stations for one part of the game. Drop this in `xipod_settings.json` in the top level of your music folder:

```json
{
  "version": 1,
  "stations": {
    "Combat FM": {
      "state": "state_mission_combat",
      "clock": [ { "pool": "combat" } ]
    },

    "Sewer FM": {
      "state": "state_mission_combat",
      "biome": "TUN",
      "clock": [ { "pool": "combat/dank" } ]
    },

    "Retaliation FM": {
      "state": "state_mission_combat",
      "mission": "MissionSource_Retaliation",
      "clock": [ { "pool": "combat/desperate" } ]
    },

    "The Assassin": {
      "state": "state_mission_combat",
      "chosen": "ChosenAssassin",
      "clock": [ { "pool": "combat/assassin" } ]
    },

    "Assassin, In The Sewers": {
      "state": "state_mission_combat",
      "biome": "TUN",
      "chosen": "ChosenAssassin",
      "clock": [ { "pool": "combat/assassin_dank" } ]
    }
  }
}
```

...against folders that look like this:

```
music/
    xipod_settings.json
    STATE_MISSION_COMBAT/
        combat/
            (the ordinary stuff)
            dank/
            desperate/
            assassin/
            assassin_dank/
```

And here is what actually plays, which is the bit worth reading twice:

| The mission you're on | What you hear | Why |
|---|---|---|
| A Guerilla Op downtown (`CTY`) | **Combat FM** | Nothing else matches. The four specific stations are invisible here. |
| A Guerilla Op in the sewers (`TUN`) | **Sewer FM** | It has 1 condition and it matches. That beats Combat FM's 0. |
| A Retaliation downtown | **Retaliation FM** | Same, on the other axis. |
| A Retaliation **in the sewers** | **Sewer FM** *or* **Retaliation FM** | Both have 1 condition and both match — a genuine tie, settled by which you wrote first in the file. Add `"mission"` to Sewer FM if you care which. |
| The Assassin turns up downtown | **The Assassin** | 1 condition, matches — from the next time you move somewhere else in the game. |
| The Assassin turns up **in the sewers** | **Assassin, In The Sewers** | 2 conditions, both match. Most specific wins outright. |
| The Warlock turns up anywhere | **Combat FM** | You wrote nothing for the Warlock, so nothing specific matches and the general station takes it. Exactly as if none of this existed. |

That last row is the property the whole design is built around: **writing one specific station never takes anything away.** Everything you haven't scored carries on exactly as it did.

---

## `pool`: the folder tree is your genre tree

A `pool` is a folder, **and everything underneath it**. That one rule is what makes running orders easy to write:

```
music/
    punk/
        1977/
        modern/
    calm/
```

| You write | You get |
|---|---|
| `"pool": "music"` | everything — punk, calm, the lot |
| `"pool": "music/punk"` | both punk folders |
| `"pool": "music/punk/1977"` | just the old stuff |

**Deeper means narrower.** There's no genre system to learn and no tagging to do — you already made the genres when you made the folders.

---

## Or name your files instead: `role`

You don't have to build a folder per kind of thing. Put a tag on the end of a filename and a line in your running order can ask for it by name:

```
anarchy_ident_jingle.mp3        <- a jingle
jax_on_advent_curfew_dj.mp3     <- the host talking
fake_ad_energy_drink_ad.mp3     <- an advert
Slipknot - Duality.mp3          <- no tag, so it is music
```

```json
{ "role": "jingle" }
{ "role": "dj", "pick": "sequential" }
{ "role": "ad", "pool": "music/punk" }
```

The twelve roles, and the other spellings each one answers to:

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

> ⚠️ **The right-hand column is for filenames only.** When you write `role` in your running order, use the main name — the left column. `{ "role": "sting" }` and `{ "role": "chatter" }` both find nothing and say nothing, because the tracks carry `jingle` and `dj`. Name a file `_sting`; ask for `jingle`.

> ⚠️ **`loop` used to be a spelling of `bed` and is not one any more.** It clashed with the app's own `_LOOP` folders: a file called `STATE_GEOSCAPE_LOOP_01.mp3` was read as background noise and vanished out of track listings. `bed` and `under` both still work, and neither is a folder name.

Add a number and files play in that order: `morning_show_dj_1.mp3`, `_dj_2`, `_dj_10`. `_dj_1`, `_dj_01` and `_dj1` all mean the same thing.

**The app only reads the last two parts of a filename**, where parts are split by `_` or `-`. That one restriction is why `The_DJ_Song.mp3` stays music and doesn't become station chatter.

**A role narrows, it doesn't replace.** `{ "role": "ad" }` on its own draws ads from the whole station. `{ "role": "ad", "pool": "music/punk" }` draws ads from that folder only. Naming both is not naming two sources.

> **You can skip the settings file entirely.** Tag some files, write no running order at all, and the app builds a sensible rotation out of whatever roles it finds — music, host, music, sweeper, ad, jingle, round again. A folder with no tagged files shuffles exactly as it always did, so none of this is in your way if you don't want it.

---

## Every setting a line can take

Every line inside `"clock"` is one item in the running order. These are the settings it takes:

| Field | Default | What it does |
|---|---|---|
| `pool` | — | A folder to pick from, including everything under it. |
| `track` | — | One exact file, when only one thing will do. |
| `role` | — | Pick only files carrying this filename tag. Narrows a `pool`, or stands alone. |
| `one_of` | — | A list of choices. Plays exactly **one** of them. [See below.](#one_of-one-line-per-break-never-two) |
| `weight` | `1` | How often this choice wins inside a `one_of`. Means nothing outside one. |
| `pick` | `random` | `random`, `sequential`, or `once`. See [Picking](#picking-rotation-in-order-or-once). |
| `count` | `1` | How many to play here before moving on. |
| `chance` | `1.0` | Play this line only some of the time. `0.5` is a coin flip. |
| `optional` | `true` | Leave it `true` and an empty line is silent. Set it `false` and the comms log tells you, once. |
| `name` | folder name | What to call this line in the comms log. Cosmetic. |
| `yours` | `false` | `true` — **the listener's own records go here.** [See below.](#shipping-a-dj-with-no-music) |

Each line names **one** source: `pool`, `track`, `one_of` or `yours`. `role` is a filter, so it doesn't count as a second one.

**Anything else is ignored, and says so once.** `{ "role": "dj", "loudness": 3 }` gets this in the comms log and then plays normally:

```
slot 1: ignoring unknown key loudness.
```

That's deliberate — a running order written for a later version still runs on an older app, minus the parts that app hasn't got.

### `chance` is what stops it feeling like a loop

A running order with no `chance` anywhere plays the same *shape* every cycle. Sprinkle a few in and the station stops being predictable:

```json
{ "pool": "chatter/adverts", "chance": 0.4 },
{ "pool": "jingles", "chance": 0.7 }
```

Same running order, different every time round.

### One cycle is capped at 500 tracks

`{ "count": 100000 }` is capped, and a cycle that somehow gets past 500 items stops there and says so. Nobody's running order needs more in one pass.

---

## `one_of`: one line per break, never two

`chance` asks a question about **one** line: does this happen? That's the wrong shape for a DJ, who says a station ident **or** reminisces **or** reads a story — one line per break, never two, never none.

Three separate lines at `chance: 0.3` come out like this:

| Lines that break | How often |
|---|---|
| none | 34.3% |
| exactly one | 44.1% |
| two or more | **21.6%** |

A third of the breaks that speak at all speak twice. No amount of tuning the three numbers fixes it — lower them and the silence grows, raise them and the double-talk does.

`one_of` is that choice. A list of ordinary lines, exactly one of which plays:

```json
{ "one_of": [
    { "pool": "dj/stationid",    "weight": 34 },
    { "pool": "dj/introduction", "weight": 33 },
    { "pool": "dj/intomusic",    "weight": 33 }
  ],
  "name": "The host comes in" }
```

**`weight` is a share, so make the column add up to 100 and they read as percentages.** They don't have to — `3`/`1` works exactly like `75`/`25` — but a column adding up to 100 is one you can retune by reading it. Every `one_of` in the shipped pack template and in the four Resistance Radio stations is written that way.

**An empty choice is dropped *before* the dice, and the shares are worked out again from the ones left.** That's the same rule as the rest of the page, read one level down: a station whose `wisdom` folder is empty must not fall silent one break in twenty-five.

Tested over 20,000 cycles on a `20/8/4` set-up with the `4` folder emptied — the other two came back **71.6% and 28.4%**, against 20/28 and 8/28 shared out between them, and **not one cycle of 20,000 was silent**.

A weight of `0` is a choice written down and switched off, which is how you try a line out without losing the path to it. If *every* weight is 0 they fall back to equal shares rather than to silence.

### Which settings go where

`count` and `pick` belong on the **choice that wins**. `chance` and `optional` belong on the **`one_of` around them**. Put one in the wrong place and it does nothing, so the app refuses it out loud rather than quietly ignoring it:

```
slot 1: pick, count on a 'one_of' does nothing — put it on the branch it is meant for.
slot 1: chance on a 'one_of' branch does nothing — `chance` and `optional` belong
        to the slot around it, and `weight` is how a branch is made rarer.
```

Measured, because the difference is invisible otherwise: `count: 5` on the `one_of` itself gave **200 tracks over 200 cycles** — one each. The same `5` written on the choice gave **1000** — five each.

A `one_of` may not also name a `pool`, `track` or `role`; the choices are its source, and it says so if you try. A choice may itself be a `one_of` list, if you want a tree.

---

## Picking: rotation, in order, or once

| `pick` | Behaviour | Use it for |
|---|---|---|
| `random` *(default)* | A **rotation**, not a dice roll — nothing repeats until everything else in the folder has played. | Music, jingles, adverts |
| `sequential` | Plays in filename order, and remembers where it got to **for as long as the app is running**. | A serialised story, podcast episodes, a numbered set |
| `once` | Each file at most once per run. When they're used up, the line quietly stops happening. | One-off announcements, a plot that unfolds across an evening |

Number your files `01_`, `02_`, `03_` and your hosts can tell an actual story across a session, picking up where they left off through a Save & Rescan and every time you move somewhere else in the game.

> ⚠️ **Positions are in memory only.** Close the app and every `sequential` line starts at the top again, and every `once` line is refilled. Writing them to disk is unbuilt rather than broken — it just needs somewhere to go.

Two lines naming the same folder with the same `pick` share a position, which is what you meant by writing the folder twice. Two lines naming it with *different* picks keep their own.

---

## Events: making the station talk back

An **event** is a running order that fires when something happens in the battle, rather than when the rotation reaches it.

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

**These are the twelve names that fire.** Anything else in an `events` section is read, kept, and never called on:

| Event | Carries | Fires when |
|---|---|---|
| `soldier_bleeding_out` | `unit` `hp` `max` | A soldier drops and starts the bleed-out timer |
| `soldier_stabilised` | `unit` `hp` `max` | They were bleeding out and now are not |
| `soldier_down` | `unit` `hp` `max` | A soldier dies |
| `soldier_unconscious` | `unit` `hp` `max` | A soldier is knocked out without bleeding out |
| `soldier_critical` | `unit` `hp` `max` | A soldier drops to a quarter HP or below |
| `last_soldier_standing` | — | The squad is down to one |
| `squad_wipe` | — | The squad is down to none |
| `enemies_sighted` | `count` | Enemies become visible where there were none |
| `enemy_killed` | `count` | Aliens died since the last check |
| `area_clear` | — | No enemies visible where there were some |
| `chosen_appeared` | `unit` `hp` `max` | A Chosen is on the field |
| `ruler_appeared` | `unit` `hp` `max` | An Alien Ruler has noticed you |

> 🚫 **`mission_won`, `mission_failed` and `pre_mission` do nothing.** They were on this page for a long time and nothing in the app fires them. If you have written them, they sit there doing nothing — move the audio to a station with the right `state` instead, or to one of the twelve above.

**The music comes down under every event automatically**, by 12 dB for a six-second window. How far to duck is the app's decision, not a per-event one, and there is no setting for it — a `duck` written on an event line is an unknown setting and says so.

**Two events don't talk over each other.** Each name has a cooldown and an importance, so a squad wipe cuts across an enemy kill and an enemy kill never cuts across a squad wipe. The two appearance cues fire at most once every ten minutes; the five soldier cues are on 20–30 seconds.

**One event, several lines.** An event is a running order like any other, so a sting and then the host saying something is two lines, and both play — in that order, one after the other.

If two packs both ship the same event, the first one found keeps it — yours before any pack's. They are not joined together: two DJs talking over one dead soldier is worse than either alone.

> 💡 **`pick: "once"` plus a grim chatter folder** is the single most effective trick on this page. The first squad wipe gets a specific line. The second gets a different one. By the fifth your hosts have genuinely run out of things to say about it — which is somehow more affecting than a stock clip on a loop.

---

## The rule that stops it breaking

> **A line that finds nothing is skipped, and the running order moves on.**

Empty folder. Folder you haven't made yet. Typo in a path. A pack that names six folders and you only filled two. **None of them stop the station.** The line is quietly passed over and the next one plays.

This is deliberate, and it's why you can write your whole running order on day one and fill the folders over the following month. Your station works the entire time — it just gets richer as you go.

The flip side: **a line doing nothing is not an error message**, and by default it is not a log line either. If you never hear your adverts, it's almost certainly an empty or misspelled folder rather than a broken app.

**When you want to be told, ask:**

```json
{ "pool": "chatter/adverts", "optional": false }
```

and the comms log says so, once per line per station rather than once every rotation:

```
station 'My Station': slot 1 (chatter/adverts) resolved to nothing, and it is not optional.
```

Leave `optional` alone on anything you expect to be empty half the time. Put `false` on the two or three lines you'd want to hear about.

---

## A station's own sound

A station can also set the noise the app makes over the top of the music: the **tuning sound** you hear when a track starts part-way in rather than at 0:00.

```json
"Pirate FM": {
  "state": "state_avenger",
  "sfx": {
    "radio_switch": { "folder": "Content/sfx/shortwave", "max_ms": 1500 }
  },
  "clock": [ { "role": "jingle" }, { "role": "music", "count": 3 } ]
}
```

Two things worth knowing:

- **The listener's own switches beat all of it.** A station cannot switch on a noise somebody turned off in the app.
- **This replaces rather than layers.** A tuning sound is a one-shot, and two of them playing over each other is not a thing.

Same fields as the pack-wide `sfx` section, read by the same code, so there's no second spelling to learn.

---

## How your DJ ends up in the game

**Your DJ is heard by being on a station**, and there are three ways that happens. All of them work:

* **The listener puts you on a station** on the **[Stations](Stations)** tab — a name, a folder, a part of the game, and you in the **DJ** box. Wherever that station plays is where you play.
* **They press Default station on it.** Several stations can claim one part of the game, and this is how the listener says which of them the game starts on. Yours plays; the others wait.
* **They press nothing at all.** With no default, the first station on that part of the game is used — so a listener who made one station and moved on still hears you.

There is a fourth road that isn't about stations at all: **the listener tunes to your pack by hand** in the overlay's station list. That beats everything — somebody turning a dial has said what they want.

---

## Shipping a DJ with no music

This is the one that changes what a pack can be. Ship the jingles, the station idents, the links and the ads — and **no music at all**. Whoever installs it points it at a folder of their own, and your DJ does their whole bit over their records.

You are not shipping four gigabytes of somebody else's music, so the problem that has shaped every music pack until now doesn't apply to yours.

Two settings on the station, and one on the lines:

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

| Field | Where | What it does |
|---|---|---|
| `host` | station | The name the listener sees. **Without it your station never appears on the Stations tab.** Called `dj` before 2026-08-27 — packs that still say that keep working. |
| `host_note` | station | One line of character, under the name. A list of bare names is a list of strangers. |
| `yours` | a line in the running order | The listener's own records play here. |

`host` is what makes you a presenter at all. Alongside it you need **either** a `yours` line **or** `"type": "host"` on the pack — one of the two, saying that this station wants somebody else's records. A `host` with neither is just an ordinary station that happens to name its DJ, and it won't be offered.

**Until somebody gives your DJ a station with music on it, they do nothing — and that is deliberate.** They aren't on the overlay's dial, they don't claim any part of the game, and a `type: "host"` pack produces no running order at all. The only place they appear is the **[Stations](Stations)** tab, on a card with a **Preview** button and one button that makes them a station.

> **This is the opposite of what this page used to say**, and the old sentence was measured doing real harm. A DJ with nothing assigned used to be offered on the dial and would play their links back to back over silence — a personality talking to itself. Tuning to one announced your presenter by name and then played that part of the game's own shuffle underneath, so your DJ appeared to be introducing music you had never heard of. Neither happens now.

**Two `yours` lines share one position.** They're one record box drawn from twice, the same way two lines naming one folder are.

### What the listener sees

The **[Stations](Stations)** tab lists the listener's own stations, and your DJ is something they put **on** one. A station is a name, a source, a part of the game, and optionally a presenter. Your pack supplies the presenter; the records come from whatever they pointed that station at. That source is **one box that takes a folder on their machine**, and your DJ hosts whatever is in it without ever being told what it is.

Their card also carries **Preview** — a jingle of yours and a clip of your DJ talking, drawn at random — so people audition you before they commit. A pack with neither gets a greyed button and a line saying so, which is worth knowing if you were planning to ship only ads.

Then tick boxes for what else you play, built **from what your station actually has**. Ship no ads and no Ads box is drawn; ship twenty station idents and there is a box for those.

**They can switch your DJ off**, along with the jingles and each kind of link. The one thing they can't mute is the music, because the music is their own records. If that sounds like a personality pack with the personality off — yes, and it's theirs to choose.

---

## Shipping a station as a pack

A station can live inside a pack, so other people can have yours.

Put the same `stations` section in your pack's `xipod_settings.json`, beside `name` and `folders`:

```
MyStationPack/
    xipod_settings.json
    Content/
        jingles/
        chatter/
        music/
```

Everything else works the same, with three differences:

- **Folder paths start at your pack**, always. `"pool": "Content/jingles"` means *your* jingles, never the subscriber's.
- **No full paths off a drive letter, and no `../`.** Your pack may only point at its own folder. This isn't personal — it applies to every pack, including the official one. You get told which line did it and the rest of the station plays:
  ```
  station '@Some Pack/P': '../../Windows/Media' escapes the pack folder — skipping it.
  ```
- **Your station is listed under your pack's name**, so two packs can both ship a station called "Pirate FM" without either disappearing. If the subscriber has written their own station with the same name, theirs takes the plain name.

Turning the pack off in the **Addons** tab removes its stations and events immediately.

### It doesn't have to come off the Workshop

Three places are searched for a pack, and the third is the one that makes sharing a station easy:

| Where the folder sits | Who puts it there |
|---|---|
| the Steam Workshop folder | Steam, when you subscribe |
| the addon testing folder | you, while you're still building it |
| **your music folder** | **you, from a zip somebody sent you** |

Zip your pack up, send it to someone, tell them to drop the folder into their music folder beside their own `STATE_*` folders, and it plays. No Steam, no upload, nothing to build.

**Two rules for a pack that lives there**, and both announce themselves in the comms log if you get them wrong:

- **Give it a folder of its own.** Not `STATE_GEOSCAPE`, not `assets` — those names belong to the music folder itself, and a pack unzipped into one of them is stepped over.
- **Give it an `"id"`.** One line in `xipod_settings.json`, beside `name`:
  ```json
  { "name": "Some Guys Radio Pack", "id": "someguys-radio", "folders": { … } }
  ```
  Letters, digits, `-` and `_`, up to 64 of them. That id is what remembers whether the pack is switched on, and it **travels with the pack** — so the day somebody unzips you as `RadioPack (1)`, a pack they'd switched off doesn't come back on.

See [Make a music pack](Making-a-music-pack) for the rest — building, testing and publishing is identical whether or not there's a running order in it.

---

## Troubleshooting

**Nothing happens at all.**
Check the file is called exactly `xipod_settings.json` and sits in the top level of your music folder, and that your stations are inside a `stations` section. Then check it has a `state` — a station with no `state` is tuned to nothing and never plays anywhere. Then check the app's comms log; a file the app can't read says so plainly there.

**The app says my file isn't valid.**
Nine times out of ten it's a backslash in a path (`D:\Music`) or a spare comma after the last item in a list. Paste it into any online JSON validator; it'll point at the line.

**One line in my running order never plays.**
The folder is empty, doesn't exist, or is spelled differently to what you wrote. Put `"optional": false` on it and the comms log will tell you which. Remember folder paths start at your music folder, so `"jingles"` and `"STATE_RESISTANCE_RADIO/jingles"` are different places.

**A `role` line never plays.**
Two causes, and both are silent. Either you used one of the other spellings — `{ "role": "sting" }` finds nothing, because the file carries `jingle`; write the main name. Or the tag isn't in the **last two** underscore-separated parts of the filename, so it was never read: `sting_thing.mp3` is music, `thing_sting.mp3` is a jingle.

**My chatter always starts from the beginning.**
That's `pick: "random"`, the default. You want `"pick": "sequential"` — and note it starts from the top again after a restart.

**My `once` line stopped playing.**
Working as intended — it's used everything in the folder. Add more files, or switch to `sequential` if you want it to wrap round. Restarting the app refills it.

**My `one_of` choice never comes up.**
Check its `weight` isn't `0`, and check the folder isn't empty — an empty choice is dropped from the roll entirely.

**My event never fires.**
Check the spelling against [the twelve names above](#events-making-the-station-talk-back). `mission_won`, `mission_failed` and `pre_mission` are not among them and never were, whatever an older copy of this page said.

---

## A full worked example

The station folder:

```
STATE_RESISTANCE_RADIO/
    jingles/
        static/
    chatter/
        hosts/          <- numbered, played in order
        adverts/
        grim/
    music/
        punk/
        requiem/
            Adagio.mp3
```

The running order that drives it:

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

One tree, asked for at whatever depth you feel like.

---

*Now go make the Avenger sound like a station somebody actually runs.*
