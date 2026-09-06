# 📦 Start your own station

A music pack is a folder carrying audio files and one small settings file. Anyone who gets hold of it has your tracks turned up in their library alongside their own, with a simple on/off switch in the **Addons** tab.

**No UnrealScript. No coding.** It's a content-only mod, and the template handles every fiddly part for you. Realistically: *name it, drop your music in, fill in a few lines, build.*

Think of it as handing someone else a copy of your tape.

> **The Workshop is no longer the only route.** The app looks for packs in three
> places: the Steam Workshop folder, your **Addon Testing / Offline Mod Folder**,
> and the listener's own music folder. That last one means a pack you zip up and
> send a friend has somewhere legitimate to go without either of you touching
> Steam — see [Handing a pack to a friend](#handing-a-pack-to-a-friend).

---

## Contents

- [Before you start: what you're allowed to upload](#-before-you-start-what-youre-allowed-to-upload)
- [What you'll need](#what-youll-need)
- [1. Set up the SDK](#1-set-up-the-sdk)
- [2. Install the template](#2-install-the-template)
- [3. Create your mod](#3-create-your-mod)
- [4. Check the names took](#4-check-the-names-took)
- [5. Fill in xipod_settings.json](#5-fill-in-xipod_settingsjson)
- [6. Make your music folder](#6-make-your-music-folder)
- [7. Add your audio](#7-add-your-audio)
- [8. Build](#8-build)
- [9. Test it](#9-test-it)
- [10. Publish](#10-publish)
- [Soundtrack or station?](#soundtrack-or-station)
- [The optional bits](#the-optional-bits)
- [Handing a pack to a friend](#handing-a-pack-to-a-friend)
- [Troubleshooting](#troubleshooting)
- [Reference: the state folders](#reference-the-state-folders)

---

## ⚖️ Before you start: what you're allowed to upload

**This is the section that can get your Steam account slapped**, so it earns a few paragraphs before we get to the fun part.

You'd be publishing audio to Steam **under your own account**, which makes it entirely your responsibility. Not mine. Not Valve's.

The actual rules, no dressing up:

- **Music you don't hold the rights to doesn't belong on the Workshop.** Ripping
  a commercial album, a film score or a radio station into a pack and publishing
  it is copyright infringement, however routine it looks across modding
  communities generally.
- Valve acts on DMCA notices. The realistic outcome is your item pulled and a
  strike landing on **your** account, not a stern warning.
- Safe ground: **your own compositions**, music you have **explicit permission**
  to redistribute, or tracks under a licence that clearly allows it — Creative
  Commons, public domain, royalty-free libraries. Check the actual licence, and
  honour any attribution it asks for.

> **Just want a favourite album scoring your own Avenger? You don't need a pack
> for that.** Drop the files straight into your own `STATE_*` folders and enjoy
> them there. Nothing leaves your machine, and none of the above applies — that
> concern only kicks in the moment you publish something for other people to
> download.

*Not legal advice — I'm a modder, not a lawyer. If you're genuinely unsure about
a track, the safe answer is don't publish it.*

Realistically, some of you will publish it anyway — that's just how this hobby
goes, and I'm not pretending otherwise. So if you're going to gamble, gamble
smart: things like radio station rips (GTA and friends), DJ sets, podcasts, or
film and game scores tend to sit in much friendlier territory than a chart
album ripped straight off a streaming service. A scraped mp3 collection is a
far easier target for an automated takedown than most other content on here.
Keep the risky stuff on your own desktop, where it's just for you.

You're broadcasting under the Anarchy Music Engine banner now. ADVENT's not the only one
who can end a station's run — so be smart about it.

---

## What you'll need

**The XCOM 2 SDK** — free in your Steam library under Tools. Get it set up with
[this guide](https://steamcommunity.com/sharedfiles/filedetails/?id=956935800).

> **"But I only play War of the Chosen!"**
>
> That's fine. Use the **plain XCOM 2 SDK, not the WOTC one.** Packs built with
> it work in both, and the XCOM 2 SDK is considerably less painful to set up.
> Save yourself the headache.

**The template — it ships with the app.** Look in the folder you unzipped
Anarchy Music Engine into:

```
AnarchyME_v<version>/
  Music Pack Template/
    AnarchyFMTemplate.zip   <- the ModBuddy project template
    how_to.txt              <- where to put it, in three lines
```

| File | What it's for |
|---|---|
| **AnarchyFMTemplate.zip** | The ModBuddy project template — everything pre-built for you |
| **how_to.txt** | The same instructions as the next two steps, kept beside the file |

**Your audio**, in a format Anarchy Music Engine actually reads: `.mp3`, `.ogg`,
`.wav`, `.flac`, `.m4a`, `.opus`, `.wma`. No conversion required.

> The original project template grew out of E3245's
> [mammoth modding guide](https://docs.google.com/document/d/1qWKWoiinOu-A4u4W6L9g7gUdWPabb5_vkd0zHO6egSw/edit?tab=t.0) —
> yes, it's every bit as fiddly as it looks. Without robojumper, E3245 and the
> rest of the XCOM modding crowd, this mod wouldn't exist at all. They're
> rockstars. All I've done here is smooth off a few of the sharper edges.

---

## 1. Set up the SDK

Install it, then in ModBuddy go to **Tools → Options** and set your paths.

**Projects and Solutions** → wherever you'd like your solutions to live. Anarchy
Radio FM makes an `addon_projects` folder next to itself that you can point
straight at.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_01a.png" alt="ModBuddy Tools > Options, project location" width="720">
</p>

**XCOM 2 → General → user path** → leave it at ModBuddy's default:

```
\steamapps\common\XCOM 2 SDK\Binaries\Win32\ModBuddy\Mods
```

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_01b.png" alt="ModBuddy XCOM 2 user path, where builds land" width="720">
</p>

That's the same folder Anarchy Music Engine watches for packs by default, so a
finished build is testable the moment it's done — nothing to copy anywhere. If
you'd rather keep the two apart, point the app's **Addon Testing / Offline Mod
Folder** (in Options) somewhere else and copy each build across by hand instead.

---

## 2. Install the template

Drop **AnarchyFMTemplate.zip** — from the `Music Pack Template` folder beside
the app, still zipped, don't extract it — into:

```
\SteamLibrary\steamapps\common\XCOM 2 SDK\Binaries\Win32\ModBuddy\Extensions\Application\ProjectTemplates\XCOM2Mod\1033
```

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_02a.png" alt="The template zip sitting alongside the stock XCOM 2 templates" width="720">
</p>

ModBuddy picks it up the next time it starts.

> **The `xipod_settings.json` the template creates is the plain one**, with
> none of the optional blocks this page describes. That is deliberate — a
> starter file you add to rather than one you cut down. Everything below
> explains what each key does and what happens if you leave it out.

---

## 3. Create your mod

**File → New → Project**, and pick the **AnarchyFMTemplate** template.

Give it a short name with **no spaces and no punctuation** — `GTARadio`,
`SynthwavePack`. Unreal uses this as the mod package name, and it has no
patience for anything fancier.

> This is the *package* name, not what people will see. The public title comes
> later, at [step 10](#10-publish), and that one wants **(XIPOD)** on the end.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_02b.png" alt="Creating a new project from the template" width="720">
</p>

---

## 4. Check the names took

**Don't skip this step.** The template's meant to fill your project name in
everywhere automatically, and mostly it does — but it has a mind of its own on
occasion, so it's worth thirty seconds of checking now rather than an hour of
confusion later.

Right-click the project → **Properties**, and confirm **Mod Name** and
**Description** are actually yours.

**For safety, click the "new" button to generate a fresh mod ID.**

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_03a.png" alt="Project properties with the mod name and description filled in" width="720">
</p>

Then check the same thing in `Config/`:

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_03b.png" alt="Checking the config files use the project name" width="720">
</p>

**This is what you're checking for** — the template's placeholders left sitting
there untouched:

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_03c.png" alt="Mod properties still showing the literal $Name$ and $Description$ placeholders" width="720">
</p>

If you spot `$Name$` or `$Description$` anywhere, type over them. Everything
downstream assumes these names agree with each other, and a mismatch fails the
build in a genuinely confusing way — `0 error(s)` and `FAILED` sitting on
consecutive lines, taunting you.

---

## 5. Fill in xipod_settings.json

This is the file that turns your mod into a music pack. **Don't rename it** —
that exact filename is how Anarchy Music Engine recognises one, and it's identical
for every pack anyone's ever made.

Fill in the top four lines: `name`, `author`, `description` and `genres` are
what people see in the Addons tab, and `genres` drives the genre filter there.

Then **`folders`**, which is the only part that actually matters. Each key is a
screen name; each value is a folder **path relative to this file**. Point them
wherever your audio ended up, and delete every screen you aren't scoring — a
screen you leave out is a screen your pack doesn't claim.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_05.png" alt="Editing xipod_settings.json down to the screens you're using" width="720">
</p>

<p align="center"><em>One way of laying it out — a folder per screen. Pointing several screens at one folder works just as well.</em></p>

A complete, working file, in case you need to start fresh:

```json
{
    "name": "Name of your addon",
    "author": "Your name",
    "description": "what kind of addon is it",
    "genres": ["separate", "genres", "with", "commas"],
    "folders": {
        "STATE_AVENGER": "Content/",
        "STATE_GEOSCAPE": "Content/",
        "STATE_RESISTANCE_RADIO": "Content/"
    }
}
```

Several screens can share a single folder, exactly as above — that's the whole
of it for most packs. The full list of screen names is in
[the reference](#reference-the-state-folders) at the bottom of this page. A name
that isn't on that list is skipped with a note in the app's comms log.

> **⚠️ A screen folder is read ONE LEVEL DEEP.** Point `STATE_AVENGER` at
> `Content/` and it plays everything sitting directly in `Content/`. It does
> **not** go into `Content/somesubfolder/`. If you want your audio organised in
> subfolders, either give each subfolder its own line in `folders`, or write a
> [format clock](The-format-clock) — a station's `pool` *does* search all the way
> down, which is the difference people trip over.

> **Use forward slashes.** A single backslash is a JSON escape character and
> makes the whole file unreadable.

> Lost the file entirely? Open Notepad, paste the block above in, and save it
> in your mod's root folder as `xipod_settings.json`. Watch that Notepad
> doesn't quietly tack `.txt` onto the end without asking.

---

## 6. Make your music folder

Right-click **Content → Add → New Folder**.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_04a.png" alt="Adding a new folder under Content" width="720">
</p>

**Easiest option:** don't make one at all. Drop your audio straight into
`Content/` and leave every line in `folders` pointing at `"Content/"`. One pile
of music, every screen you named playing from it, nothing to keep in step.

**Or name a folder to match the screen** — `STATE_RESISTANCE_RADIO` here, for
example — and point that screen's line at it.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_04b.png" alt="Folder named to match the state" width="720">
</p>

**Or name it whatever you like** — `podcast`, `bangers`, anything at all — as
long as you point `xipod_settings.json` at it in return:

```json
"STATE_RESISTANCE_RADIO": "Content/podcast/"
```

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_04c.png" alt="Folder with a custom name, with the settings file pointing at it" width="720">
</p>

Whichever you pick, remember the one-level rule from step 5: the folder you name
is the folder that's read, and nothing below it.

---

## 7. Add your audio

Drop your files into the folder, then — and **this is the step people skip** —
right-click that folder → **Add → Existing Item**, and select your tracks.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_04d.png" alt="Audio files added to the project" width="720">
</p>

Files just sitting in the folder without being added to the project **will not
be copied when you build.** The build reports success, the finished pack turns
up completely empty, and absolutely nothing tells you why.

---

## 8. Build

**Build → Clean Solution**, then **Build → Build Solution.**

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_06.png" alt="Clean and build the solution in ModBuddy" width="720">
</p>

> **Clean before every rebuild.** Stale output is a remarkably reliable source
> of confusing results that have nothing to do with your actual changes.

Your built pack lands here:

```
\steamapps\common\XCOM 2 SDK\Binaries\Win32\ModBuddy\Mods\<YourModName>
```

---

## 9. Test it

If you left the paths at their defaults back in [step 1](#1-set-up-the-sdk), it's
already sitting exactly where Anarchy Music Engine is looking. Nothing to copy anywhere.

Open the app and go to the **Addons** tab, down the right-hand side of the main
window. Your pack should be listed and ticked, with its track count showing.
Click the card header to unfold it and see the author, description and which
screens it scores.

**There's no Save button any more.** Ticking or unticking a pack writes the
setting and rescans the library on its own, a beat after your last click — so
the change is audible without restarting anything.

**Not there?** Hit **Refresh**. The list is built when the panel is, so a pack
you've only just subscribed to or dropped in is invisible until something goes
and looks again — that's what Refresh is. It re-reads the descriptors *and*
rescans the audio behind them.

Every card carries a badge saying which folder its pack came out of, so you can
always tell your in-progress build from a subscribed one:

| Badge | Means |
|---|---|
| **TEST** | Found in your Addon Testing / Offline Mod Folder |
| **Music Library Folder** | Someone dropped it in beside your own tracks |
| **Workshop Folder** | An ordinary subscribed pack |

Heads up: you do **not** need to enable it inside the Alternative Mod Launcher
for any addon to work. The app reads the files off disk itself; its
own switch is all it needs.

Then load the game and listen. If it plays, you're done.

Working somewhere else? Copy the built folder into whichever folder you've set
as your **Addon Testing / Offline Mod Folder**, or straight into
`\SteamLibrary\steamapps\workshop\content\268500`. Either works — but a pack
placed by hand is only searched for **three folders deep**, so don't bury it.

---

## 10. Publish

Back in ModBuddy: **Tools → Publish Mod**. Fill in the title, description and
preview image, and upload.

> ### 📛 Put **(XIPOD)** in the Workshop title
>
> ```
> GTA Radio Rock (XIPOD)
> Synthwave Avenger Pack (XIPOD)
> ```
>
> **Please do this.** The Workshop has no category for "music pack that needs
> Anarchy Music Engine", so the tag in the title is the only thing making these
> findable — searching **XIPOD** brings up the lot, yours included.
>
> It also saves someone subscribing to a pack, hearing nothing, and assuming
> it's broken. It isn't; they just don't have the app. The tag is a hint before
> that happens rather than an explanation afterwards.
>
> Only the **Workshop title** needs it. Your project name from
> [step 3](#3-create-your-mod) stays short and punctuation-free — Unreal has no
> patience for brackets.
>
> **A published example to copy from:**
> [Resistance Podcast](https://steamcommunity.com/sharedfiles/filedetails/?id=3775888357)
> — title, description and preview image all laid out the way this section
> describes. Worth a look before you write your own.
> [**Full collection of addons -->**](https://steamcommunity.com/workshop/filedetails/?id=3785517540)

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_08.png" alt="Publishing the mod from ModBuddy" width="720">
</p>

Worth putting in the Workshop description itself:

- That it needs **Anarchy Music Engine** — the pack alone makes no sound whatsoever.
- Which screens it scores, so people know exactly what they're subscribing to.
- Where the music came from and under what licence, especially if it's your own work.

Then tell me about it — I'd genuinely like to see what people build with this.

---

## Soundtrack or station?

Your pack is one of two things, and by default it's the first.

**A soundtrack** plays in the background and changes with whatever screen the
player is on — the Avenger, the Geoscape, a firefight. The player never picks
it and never sees it listed. This is what you get by doing nothing, and for
most packs it's the right answer: you wrote music for the game, and the game
plays it at the right moments.

**A station** sits on the dial in the in-game overlay. The player can flick
through the stations, tune to yours on purpose, and the app remembers the one
they chose. You have to ask for this.

Ask for it in one of two ways.

**The whole pack is one station** — the common case. One line:

```json
{
  "name": "The Sundown Frequency 89.3",
  "type": "radio"
}
```

**Or some of it is** — for a pack that ships background music *and* a station.
Name the stations under `dial`, and everything you don't name stays soundtrack:

```json
{
  "name": "Big Pack",
  "folders": {
    "STATE_AVENGER": "Content/ambient"
  },
  "dial": {
    "sundown": {
      "name": "The Sundown Frequency 89.3",
      "folder": "Content/sundown"
    }
  }
}
```

`folders` is your soundtrack half — screens to folders, exactly as before.
`dial` is your station half. They're independent; a pack can have either, both,
or neither.

Leave `"name"` off a `dial` entry and the station takes the pack's own name.
That's fine for one station and confusing for four, so name them if you have
more than one.

> **Why you have to ask.** Every pack used to land on the dial automatically,
> which meant a pack of forty combat cues showed up as forty things to tune to.
> Nobody tunes to Combat Music on purpose. Declaring keeps the dial to the
> things somebody actually built as stations.

---

## The optional bits

Everything above is a complete pack. These are the extras, and every one of them
is optional — leave them out and nothing changes.

### More keys in `xipod_settings.json`

| Key | What it does |
|---|---|
| `"id": "my-radio"` | A name your pack calls itself, so its on/off setting survives the folder being renamed. **Only read for a pack in the listener's music folder** — Workshop and testing packs get a stable id for free. 1–64 letters, digits, `-` or `_`; anything else is refused outright with a line in the comms log. |
| `"track_names": { … }` | What your files are called **on air**, as opposed to on disk. Key is the bare filename, matched case-insensitively; the value is what shows on screen. Ship nothing here and your filenames show, which is what every published pack does today. |
| `"fx": "none"` | **Leave my audio alone.** No filter, no reverb, no crusher — what you mastered is what plays. |
| `"fx": { … }` | These exact values, for everything in this pack. Same vocabulary as the app's own presets. |
| `"fx": { "folders": { … }, … }` | One pack, two kinds of audio. |

**About `fx`, because it's the one worth understanding.** Normally the *listener*
owns the sound: they pick a preset per screen and everything plays through it.
That's right when your pack is ordinary music. It's wrong when you've already
dressed it — if you mastered your tracks to sound like a radio, their radio
filter goes on top of yours, and two radios stacked is not a stronger one.

Anything you don't name goes to its **default**, not to the listener's sliders,
so your pack sounds the same for everyone. That's the whole point of writing the
block.

`fx.folders` exists because a pack can be both. Resistance Radio Redux is what it
was built for: its songs were mastered with the radio sound already on them, and
its DJ was voiced dry.

```json
"fx": {
    "folders": {
        "RRM_Blues/music_blues": "none",
        "RRM_Rock/music_rock": "none"
    }
}
```

The songs play untouched. **A folder you leave out is not touched either** — the
DJ's folders aren't listed, so his lines go through whatever the listener has set
for the screen they're on, which is what makes him sound like he's on the same
radio as the music instead of standing in the room next to it. A path that climbs
out of your pack is refused, and the rest of your block still applies.

**`fx.roles` says the same thing by what a file *is*, not where it sits.** If
your music is spread across a dozen folders — or mixed in beside the DJ — one
line covers all of it:

```json
"fx": {
    "roles": { "music": "none" }
}
```

Every music track plays untouched, tagged `_music` or untagged (untagged *is*
music), whatever folder it's in; the jingles and the DJ keep the listener's
chain. When rules overlap, the most specific wins: a **folder** rule beats a
**role** rule beats the pack-wide setting.

**Naming your stations.** Each entry in your `stations` block takes a `"name"`,
and that name is what the listener tunes to. An entry with no `name` falls back
to the pack's own name, which is why four stations in one pack all reading
"Test Pack" is a sign you've forgotten one.

> `"station_names"` is **not** yours. It's a key in the *listener's* own
> `xipod_settings.json`, sitting beside their music, and it renames *their*
> `STATE_` folders on the dial. A pack that writes it changes nothing at all —
> we drove that and confirmed it. Use `name` on your station entries.

### Naming your files

You don't have to name files anything in particular. An untagged file is music,
which is what most files are. But put a **role** in the last part of the name and
the app knows what it's holding:

```
blues_jingle_01.mp3        ->  jingle
blues_stationid_id_04.mp3  ->  id
blues_daytoday_dj_12.mp3   ->  dj
```

The roles are `music`, `jingle`, `dj`, `transition`, `ad`, `news`, `id`, `intro`,
`outro`, `bed`, `time` and `weather`, and most have synonyms — `sweeper` is a
`transition`, `host` is a `dj`, `advert` is an `ad`.

**Only the last two parts of a name are read**, which is deliberate: it's what
stops a song called `The_DJ_Song.mp3` becoming host chatter. Tag a folder and you
get a sensible rotation for free, with no format clock at all.

### A running order, and its own sound effects

> The block below is called `stations`, and it is **not** what puts your pack
> on the in-game dial. It is a running order. The dial is the `dial` block,
> described in [Soundtrack or station?](#soundtrack-or-station) above. Two
> different jobs that both got called "station" for a long time.

Add a `stations` block to your `xipod_settings.json` and your pack stops being
a folder to shuffle and becomes a **running order** — jingle, the host says one
line, four songs, round again. That has [a page of its own](The-format-clock);
everything on it applies to a pack unchanged.

That includes **[scoring the battlefield](The-format-clock#-scoring-the-battlefield)** —
different music in the sewers than downtown, a theme for the Assassin, something
ominous for a Retaliation. There is **no folder convention for any of that**: a
`STATE_MISSION_COMBAT_CHOSEN` folder is a folder the app ignores. Qualifiers only
exist inside a format clock, so if you want them, this is the block. (Read the
honesty section on that page before you build a pack around a Chosen theme — the
enemy detection is very experimental and can be missed.)

An `sfx` block in the same file replaces the tuning sting and the vinyl
crackle for your pack. Precedence, in the app's own words: *"Nearest the listener
wins: a station's own `sfx` block, then the `sfx` block in the music folder's
`xipod_settings.json`, then an enabled addon's, then the installed mod's."*

---

## Handing a pack to a friend

The Workshop isn't the only way out. Zip your **built** folder up, send it, and
they unzip it into their music folder — whichever one their **Music Library
Folder** setting points at. It'll show up in the Addons tab with a **Music
Library Folder** badge, and it plays exactly as a subscribed pack does.

Two things make this worth doing properly:

- **Give it an `"id"`.** A pack in the music folder is identified by whatever
  the folder is called, and folder names don't survive travel — unzip it as
  `RadioPack (1)` because there was already one, and it's a different pack as far
  as the app is concerned, so a pack they'd switched off comes back on. An `"id"`
  travels with the pack. The app tells them off in the comms log if you didn't
  write one.
- **Give it a folder of its own.** Unzip it *beside* their `STATE_*` folders, not
  *into* one. A pack found inside one gets named and skipped:
  *"STATE_AVENGER looks like a music pack, but it is one of your own music folders
  — move the pack into a folder of its own beside it."*

---

## Troubleshooting

**Build says `Success - 0 error(s)` then `FAILED`.**
A name mismatch. See [step 4](#4-check-the-names-took) — the project properties
and the files in `Config/` all have to agree, with no `$Name$` placeholders
left anywhere. Clean the solution and build again.

**Pack doesn't appear in the Addons tab.**
- Press **Refresh** first. The list doesn't poll on its own, and a pack that
  arrived after the app started isn't in it.
- Is the file named exactly `xipod_settings.json`? That filename is the entire
  identifier. Check Notepad hasn't saved it as `xipod_settings.json.txt` — turn
  file extensions on in Explorer if you can't tell at a glance.
- Is it valid JSON? A stray trailing comma is enough to break the whole thing.
  The app names the file and the problem in the comms log when it can't read
  one, so look there before you look anywhere else.
- Did you point at the **built** folder, not the project folder?
- Is it buried? A pack placed by hand is searched **three folders deep** and no
  further. In the Workshop folder, a folder Steam made (the numeric one) is
  searched at its root only.
- Changed a path in **Options** just now? Refresh reads the *saved* config.
  Options commits when a box loses focus, so click somewhere else first.

**Pack appears but shows 0 tracks.**
Almost always [step 7](#7-add-your-audio): the audio's in the folder but was
never added to the project, so the build never copied it. Open the built
folder and check your files are actually in there.

**Pack appears with tracks but nothing plays.**
- Does the screen you filled match the screen you're actually testing on? A
  pack scoring `STATE_AVENGER` will stay dead quiet on the Geoscape.
- Does the path in `xipod_settings.json` match the folder you actually made?
- **Is your audio in a subfolder of the folder you named?** A screen folder is
  read one level deep. That's the most common version of this.
- Is that screen switched off in the app? State toggles take effect immediately,
  so flip it and listen — no restart needed.
- Is your own music folder also scoring that same screen? Yours always wins a
  filename clash.

**Two packs, one screen.**
Their tracks are folded into one pile for that screen and shuffled together, so
airtime is roughly proportional to how many tracks each one brought — a
forty-track pack will be heard more than a four-track one, and that's arithmetic
rather than a bug. Untick one in the Addons tab if you'd rather hear the other.

---

## Reference: the state folders

| State | When it plays |
|---|---|
| `STATE_SHELL_MENU` | Main menu |
| `STATE_AVENGER` | On board the Avenger |
| `STATE_GEOSCAPE` | Geoscape |
| `STATE_SQUADSELECT` | Squad select |
| `STATE_MISSION_EXPLORE` | In a mission, concealed / calm |
| `STATE_MISSION_COMBAT` | In a mission, fighting |
| `STATE_VICTORY` | Mission won |
| `STATE_DEFEAT` | Mission lost |
| `STATE_RESISTANCE_RADIO` | Radio Mode's station pool |

Each of the first six also has a `_LOOP` variant — `STATE_AVENGER_LOOP` and so
on. A `_LOOP` folder is used when the player has looping switched on for that
screen: one track, repeated, instead of cycling through the lot. The fallback
runs both ways, so a pack that fills only the `_LOOP` folders still plays with
looping off, and one that fills only the plain folders still plays with it on.

`STATE_RESISTANCE_RADIO` is the interesting one: it feeds **Radio Mode**, where
every track starts at a random point, as though you'd tuned into a broadcast
that was already well underway. Long-form content — DJ banter, fake adverts,
hour-long station rips — is precisely what it's built for.

---

## Getting help

Stuck? Get in touch through the Steam Workshop page and say
which step you're on. Include the build output if it's a build problem — the
whole thing, not just the last line that happens to say `FAILED`.
