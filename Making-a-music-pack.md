# 📦 Start your own station

A music pack is a folder carrying audio files and one small settings file. Anyone who gets hold of it has your tracks turned up in their library alongside their own, with a simple on/off switch in the **Addons** tab.

**No UnrealScript. No coding.** A pack is made of music files, not code, and the template handles every fiddly part for you. Realistically: *name it, drop your music in, fill in a few lines, build.*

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
- [Reference: the folder names](#reference-the-folder-names)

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
> none of the optional extras this page describes. That is deliberate — a
> starter file you add to rather than one you cut down. Everything below
> explains what each line does and what happens if you leave it out.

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

Fill in the top four lines. `name`, `author`, `description` and `genres` are
what people see in the Addons tab, and `genres` is what the genre filter there
sorts by.

Then **`folders`**, which is the only part that really matters. Each line has
two halves. On the left is the name of a part of the game. On the right is the
folder your music for it lives in, written **starting from where this settings
file sits**. Point them at wherever your audio ended up, and delete the lines
for parts of the game you aren't writing music for — a line you leave out is a
part of the game your pack doesn't touch.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_05.png" alt="Editing xipod_settings.json down to the parts of the game you're using" width="720">
</p>

<p align="center"><em>One way of laying it out — one folder per part of the game. Pointing several lines at the same folder works just as well.</em></p>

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

Several parts of the game can share one folder, exactly as above — that's the
whole of it for most packs. The full list of names you can use on the left is in
[the reference](#reference-the-folder-names) at the bottom of this page. Type a
name that isn't on that list and the app skips it and says so in the comms log.

> **⚠️ The app reads the folder you name, and no folders inside it.** Point
> `STATE_AVENGER` at `Content/` and it plays everything sitting directly in
> `Content/`. It does **not** go on into `Content/somesubfolder/`. If you want
> your music sorted into subfolders, either give each subfolder its own line in
> `folders`, or write a running order — see
> [The format clock](The-format-clock), which is the app's name for one. A
> running order's `pool` *does* go all the way down, and that difference is
> what trips people up.

> **Use forward slashes.** A single backslash means something special inside
> this kind of file, and one in a path breaks the whole thing.

> Lost the file entirely? Open Notepad, paste the example above in, and save it
> in your mod's main folder as `xipod_settings.json`. Watch that Notepad
> doesn't quietly tack `.txt` onto the end without asking.

---

## 6. Make your music folder

Right-click **Content → Add → New Folder**.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_04a.png" alt="Adding a new folder under Content" width="720">
</p>

**Easiest option:** don't make one at all. Drop your audio straight into
`Content/` and leave every line in `folders` pointing at `"Content/"`. One pile
of music, every part of the game you named playing from it, nothing to keep in
step.

**Or name a folder to match the line** — `STATE_RESISTANCE_RADIO` here, for
example — and point that line at it.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_04b.png" alt="Folder named to match the STATE_ name" width="720">
</p>

**Or name it whatever you like** — `podcast`, `bangers`, anything at all — as
long as you point `xipod_settings.json` at it in return:

```json
"STATE_RESISTANCE_RADIO": "Content/podcast/"
```

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/addon_instructions/img_addon_04c.png" alt="Folder with a custom name, with the settings file pointing at it" width="720">
</p>

Whichever you pick, remember the rule from step 5: the folder you name is the
folder that's read, and nothing below it.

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
parts of the game it plays in.

**There's no Save button any more.** Ticking or unticking a pack writes the
setting and rescans the library on its own, a beat after your last click — so
the change is audible without restarting anything.

**Not there?** Hit **Refresh**. The list is built when the panel is, so a pack
you've only just subscribed to or dropped in is invisible until something goes
and looks again — that's what Refresh is. It re-reads every pack's settings file
*and* rescans the music behind it.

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
- Which parts of the game it covers, so people know what they're subscribing to.
- Where the music came from and under what licence, especially if it's your own work.

Then tell me about it — I'd genuinely like to see what people build with this.

---

## Soundtrack or station?

Your pack is one of two things, and by default it's the first.

**A soundtrack** plays in the background and changes with where the player is
in the game — on the Avenger, on the Geoscape, in a firefight. The player never
picks it and never sees it in a list. This is what you get by doing nothing,
and for most packs it's the right answer: you wrote music for the game, and the
game plays it at the right moments.

**A station** sits on the dial in the in-game overlay. The player can flick
through the stations, tune to yours on purpose, and it stays on as they move
around the game. You have to ask for this one.

Ask for it in one of two ways.

**The whole pack is one station** — the common case. One line:

```json
{
  "name": "The Sundown Frequency 89.3",
  "type": "radio"
}
```

**Or only part of it is** — for a pack that carries background music *and* a
station. List the stations under `dial`. Anything you don't list there stays
background music:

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

`folders` is your soundtrack half — parts of the game pointed at folders,
exactly as before. `dial` is your station half. The two don't affect each other,
and a pack can have either, both, or neither.

Leave `"name"` off a `dial` entry and the station borrows the pack's own name.
That's fine for one station and confusing for four, so name them if you have
more than one.

> **Why you have to ask.** Every pack used to land on the dial automatically,
> which meant a pack of forty combat tracks showed up as forty things to tune
> to. Nobody tunes to Combat Music on purpose. Asking keeps the dial down to
> the things somebody actually built as stations.

---

## The optional bits

Everything above is a complete pack. These are the extras, and every one of them
is optional — leave them out and nothing changes.

### More you can put in `xipod_settings.json`

| Add this line | What it does |
|---|---|
| `"id": "my-radio"` | A name your pack gives itself, so the listener's on/off switch still finds it after the folder gets renamed. **Only used for a pack sitting in the listener's music folder** — Workshop and testing packs already have a name that doesn't move. 1–64 letters, digits, `-` or `_`; anything else is turned down flat, with a line in the comms log saying so. |
| `"track_names": { … }` | What your files are called **on air**, rather than what they're called on disk. On the left, just the filename — capital letters don't matter. On the right, the name you want people to see. Write nothing here and your filenames show, which is what every published pack does today. |
| `"fx": "none"` | **Leave my audio alone.** No filter, no reverb, no crusher — what you mastered is what plays. |
| `"fx": { … }` | These exact settings, for everything in this pack. Same words the app's own presets use. |
| `"fx": { "folders": { … }, … }` | One pack, two kinds of audio. |

**About `fx`, because it's the one worth understanding.** Normally the *listener*
owns the sound: they pick a preset for each part of the game and everything
plays through it. That's right when your pack is ordinary music. It's wrong when
you've already dressed it up — if you mastered your tracks to sound like a
radio, their radio filter goes on top of yours, and two radios stacked is not a
stronger one.

Anything you don't mention falls back to the app's own starting value, not to
the listener's sliders, so your pack sounds the same for everyone. That's the
whole point of writing `fx` at all.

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

The songs play untouched. **A folder you leave out is left alone too** — the
DJ's folders aren't listed, so his lines go through whatever the listener has
set for wherever they are in the game. That's what makes him sound like he's on
the same radio as the music instead of standing in the room next to it. A path
that points outside your pack is ignored, and the rest of your `fx` settings
still apply.

**`fx.roles` says the same thing by what a file *is*, rather than where it
sits.** If your music is spread across a dozen folders — or mixed in beside the
DJ — one line covers all of it:

```json
"fx": {
    "roles": { "music": "none" }
}
```

Every music track plays untouched — files ending `_music`, and files with no
tag at all, since an untagged file counts as music — whatever folder it's in.
The jingles and the DJ still go through the listener's settings. When two of
your rules cover the same file, the narrower one wins: a **folder** rule beats
a **role** rule, and a **role** rule beats the setting you gave the whole pack.

**Naming your stations.** Each entry under `stations` takes a `"name"`, and
that name is what the listener sees. Leave `name` off and the entry borrows the
pack's own name — which is why four stations in one pack all reading "Test
Pack" means you've forgotten one.

> **Naming one doesn't put it on the dial.** The `name` is only what it's
> *called*. Whether a listener can tune to it at all is a separate question,
> answered by `type` or `dial` — see
> [Soundtrack or station?](#soundtrack-or-station). Name a station and skip
> that step and you've named something nobody can pick.

> `"station_names"` is **not** for you. It's a setting in the *listener's* own
> `xipod_settings.json`, sitting beside their music, and it renames *their*
> `STATE_` folders on the dial. Put it in a pack and nothing happens at all —
> we tried it in the real app and confirmed that. Use `name` on your station
> entries instead.

### Naming your files

You don't have to name files anything in particular. A file with no tag on it
counts as music, which is what most files are. But end the name with a word
saying what the file is — a **role** — and the app knows what it's holding:

```
blues_jingle_01.mp3        ->  jingle
blues_stationid_id_04.mp3  ->  id
blues_daytoday_dj_12.mp3   ->  dj
```

The roles are `music`, `jingle`, `dj`, `transition`, `ad`, `news`, `id`, `intro`,
`outro`, `bed`, `time` and `weather`, and most have synonyms — `sweeper` is a
`transition`, `host` is a `dj`, `advert` is an `ad`.

**Only the last two parts of a name are read**, and that's on purpose: it's what
stops a song called `The_DJ_Song.mp3` being treated as host chatter. Tag a
folder this way and you get a sensible rotation for free, without writing a
running order at all.

### A running order, and its own sound effects

> The setting below is called `stations`, and it is **not** what puts your pack
> on the in-game dial. It sets a running order. The dial is `dial`, described in
> [Soundtrack or station?](#soundtrack-or-station) above. Two different jobs
> that both got called "station" for a long time.

Add `stations` to your `xipod_settings.json` and your pack stops being a folder
to shuffle and becomes a **running order** — jingle, the host says one line,
four songs, round again. That has [a page of its own](The-format-clock), where
it's called a format clock; everything on it applies to a pack unchanged.

That includes **[scoring the battlefield](The-format-clock#-scoring-the-battlefield)** —
different music in the sewers than downtown, a theme for the Assassin, something
ominous for a Retaliation. There is **no folder naming trick for any of that**: a
`STATE_MISSION_COMBAT_CHOSEN` folder is a folder the app ignores. Those extra
conditions only exist inside a running order, so if you want them, this is the
setting to write. (Read the honesty section on that page before you build a pack
around a Chosen theme — spotting which enemy you're facing is very experimental
and can be missed.)

An `sfx` setting in the same file swaps out the tuning sting for your pack. Which
one wins, in the app's own words: *"Nearest the listener wins: a station's own
`sfx` block, then the `sfx` block in the music folder's `xipod_settings.json`,
then an enabled addon's, then the installed mod's."*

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
- Is the file named exactly `xipod_settings.json`? That filename is the only
  thing marking a folder as a pack. Check Notepad hasn't saved it as
  `xipod_settings.json.txt` — turn file extensions on in Explorer if you can't
  tell at a glance.
- Can the app still read the file? One comma in the wrong place is enough to
  break the whole thing. When the app can't read one it names the file and the
  problem in the comms log, so look there before you look anywhere else.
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
- Does the part of the game you filled in match where you're actually testing? A
  pack that only covers `STATE_AVENGER` will stay dead quiet on the Geoscape.
- Does the path in `xipod_settings.json` match the folder you actually made?
- **Is your audio in a subfolder of the folder you named?** Only the folder you
  name is read. That's the most common version of this.
- Have you switched that part of the game off in the app? Those switches take
  effect immediately, so flip it and listen — no restart needed.
- Is your own music folder covering the same part of the game? Yours always wins
  when two files share a filename.

**Two packs, one part of the game.**
Their tracks go into one pile and get shuffled together, so airtime works out
roughly in proportion to how many tracks each one brought — a forty-track pack
will be heard more than a four-track one, and that's arithmetic rather than a
bug. Untick one in the Addons tab if you'd rather hear the other.

---

## Reference: the folder names

| Name | When it plays |
|---|---|
| `STATE_SHELL_MENU` | Main menu |
| `STATE_AVENGER` | On board the Avenger |
| `STATE_GEOSCAPE` | Geoscape |
| `STATE_SQUADSELECT` | Squad select |
| `STATE_MISSION_EXPLORE` | In a mission, concealed / calm |
| `STATE_MISSION_COMBAT` | In a mission, fighting |
| `STATE_VICTORY` | Mission won |
| `STATE_DEFEAT` | Mission lost |
| `STATE_RESISTANCE_RADIO` | Whatever Radio Mode plays |

Each of the first six also comes in a `_LOOP` version — `STATE_AVENGER_LOOP` and
so on. The app uses the `_LOOP` folder when the player has turned looping on for
that part of the game: one track, repeated, instead of cycling through the lot.
It borrows from the other folder in either direction, so a pack that fills only
the `_LOOP` folders still plays with looping off, and one that fills only the
plain folders still plays with it on.

`STATE_RESISTANCE_RADIO` is the interesting one: it feeds **Radio Mode**, where
every track starts at a random point, as though you'd tuned into a broadcast
that was already well underway. Long stuff — DJ banter, fake adverts, hour-long
station rips — is precisely what it's built for.

---

## Getting help

Stuck? Get in touch through the Steam Workshop page and say
which step you're on. Include the build output if it's a build problem — the
whole thing, not just the last line that happens to say `FAILED`.
