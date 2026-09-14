# 📦 Start your own station

**How to build a music pack and share it.** A pack is a folder holding audio files and one small settings file. Anyone who gets hold of it has your tracks turn up in their library alongside their own, with a simple on/off switch in the **Addons** tab.

This page is for you if you want to publish music for other people. If you only want a favourite album scoring your own campaign, you don't need a pack at all — drop the files straight into your own `STATE_*` folders and you're done.

**No SDK. No ModBuddy. No code.** A pack is music and a few lines of settings. There is nothing in it to compile, so there is nothing to build. You copy a folder, drop your audio in, fill in a few lines, and you're done. In the owner's words: *"Since Anarchy Music Engine doesn't care about doing things via the SDK, creating packs is very, very easy!"*

Think of it as handing someone else a copy of your tape.

> **And nobody has to enable it in a mod launcher.** Not the Alternative Mod Launcher, not XCOM's own. The app reads the files off disk itself — *"just go to the addon tab in the music engine and enable it there."*

> **The Workshop is no longer the only route.** The app looks for packs in three places: the Steam Workshop folder, your **Addon Testing / Offline Mod Folder**, and the listener's own music folder. That last one means a pack you zip up and send a friend has somewhere legitimate to go without either of you touching Steam — see [Handing a pack to a friend](#handing-a-pack-to-a-friend).

---

## Contents

- [Before you start: what you're allowed to upload](#-before-you-start-what-youre-allowed-to-upload)
- [What you'll need](#what-youll-need)
- [1. Copy the template](#1-copy-the-template)
- [2. Drop your audio in](#2-drop-your-audio-in)
- [3. Say who your pack is](#3-say-who-your-pack-is)
- [4. Say what it plays](#4-say-what-it-plays)
- [5. Test it](#5-test-it)
- [6. Upload it](#6-upload-it)
- [7. Updating a pack you already published](#7-updating-a-pack-you-already-published)
- [Soundtrack, station or DJ?](#soundtrack-station-or-dj)
- [The optional bits](#the-optional-bits)
- [Handing a pack to a friend](#handing-a-pack-to-a-friend)
- [Troubleshooting](#troubleshooting)
- [Reference: the folder names](#reference-the-folder-names)
- [Reference: what's in the template](#reference-whats-in-the-template)

---

## ⚖️ Before you start: what you're allowed to upload

**This is the section that can get your Steam account slapped**, so it earns a few paragraphs before we get to the fun part.

You'd be publishing audio to Steam **under your own account**, which makes it entirely your responsibility. Not mine. Not Valve's.

The actual rules, no dressing up:

- **Music you don't hold the rights to doesn't belong on the Workshop.** Ripping a commercial album, a film score or a radio station into a pack and publishing it is copyright infringement, however routine it looks across modding communities generally.
- Valve acts on takedown notices. The realistic outcome is your item pulled and a strike landing on **your** account, not a stern warning.
- Safe ground: **your own compositions**, music you have **explicit permission** to redistribute, or tracks under a licence that clearly allows it — Creative Commons, public domain, royalty-free libraries. Check the actual licence, and honour any credit it asks for.

> **Just want a favourite album scoring your own Avenger? You don't need a pack for that.** Drop the files straight into your own `STATE_*` folders and enjoy them there. Nothing leaves your machine, and none of the above applies — that concern only kicks in the moment you publish something for other people to download.

*Not legal advice — I'm a modder, not a lawyer. If you're genuinely unsure about a track, the safe answer is don't publish it.*

Realistically, some of you will publish it anyway — that's just how this hobby goes, and I'm not pretending otherwise. So if you're going to gamble, gamble smart: things like radio station rips (GTA and friends), DJ sets, podcasts, or film and game scores tend to sit in much friendlier territory than a chart album ripped straight off a streaming service. A scraped mp3 collection is a far easier target for an automated takedown than most other content on here. Keep the risky stuff on your own desktop, where it's just for you.

You're broadcasting under the Anarchy Music Engine banner now. ADVENT's not the only one who can end a station's run — so be smart about it.

---

## What you'll need

**The template — it ships with the app.** Look in the folder you unzipped Anarchy Music Engine into:

```
AnarchyME_v<version>/
  Music Pack Template/
    xipod_addon_name/      <- this is the one you copy
```

That folder is an empty music pack: the folders already made, the settings files already written and commented. You copy it and fill it in.

**Your audio**, in a format Anarchy Music Engine actually reads: `.mp3`, `.ogg`, `.wav`, `.flac`, `.m4a`, `.opus`, `.wma`. No conversion required.

**The Alternative Mod Uploader**, and only if you're putting the pack on the Steam Workshop. It's a small free tool, it's the whole toolchain, and it needs nothing but a running Steam client:

**https://steamcommunity.com/sharedfiles/filedetails/?id=1134322341**

That's the list. There is no SDK on it, no ModBuddy, and nothing to install beyond that one tool.

> **This used to be much worse.** The old route ran through the XCOM 2 SDK and a ModBuddy project template, which grew out of E3245's [mammoth modding guide](https://docs.google.com/document/d/1qWKWoiinOu-A4u4W6L9g7gUdWPabb5_vkd0zHO6egSw/edit?tab=t.0) — yes, it was every bit as fiddly as it looks. It turned out that for a pack with no code in it, that whole build was a file copy and a four-line text file, so it's gone. Without robojumper, E3245 and the rest of the XCOM modding crowd this mod wouldn't exist at all; they're rockstars, and the route being easy now doesn't change that.

---

## 1. Copy the template

1. Copy the `xipod_addon_name` folder somewhere of your own.
2. Rename it to your pack — letters, digits and underscores, no spaces. `Sea_Shanties`, `GTA_Radio`, `Nordic_Doom`.
3. Rename the two files inside that carry the old name, so all three agree.

```
Sea_Shanties/
  Sea_Shanties.XComMod     <- was xipod_addon_name.XComMod
  Sea_Shanties.x2proj      <- was xipod_addon_name.x2proj
```

> This is the *folder* name, not what people will see. The public title comes later, at [step 6](#6-upload-it), and that one wants **(XIPOD)** on the end.

---

## 2. Drop your audio in

`Content/` already holds one folder per part of the game. Put your files **directly** in the folder you want them to play in — not in another folder tucked inside it:

```
Content/STATE_AVENGER/          music for the Avenger
Content/STATE_GEOSCAPE/         music for the Geoscape
Content/STATE_MISSION_COMBAT/   music for a fight
...
```

The full list of folder names, and when each one plays, is in [the reference](#reference-the-folder-names) at the bottom of this page.

**Fill only the folders you care about.** An empty folder isn't played, and the game's own music carries on there. A pack with three tracks in one folder is a perfectly good pack.

**The six `_LOOP` folders are optional.** They play for a listener who has turned looping on for that part of the game. Fill them only if you want *different* music then — the two borrow from each other in both directions, so a pack that fills only the plain folders still plays with looping on, and one that fills only the `_LOOP` folders still plays with it off.

> **⚠️ The app reads the folder you name, and no folders inside it.** Point a screen at `Content/` and it plays everything sitting directly in `Content/`. It does **not** go on into `Content/somesubfolder/`.
>
> If you want your music sorted into subfolders, either give each subfolder its own line, or write a running order — see [The format clock](The-format-clock), which is the app's name for one. A running order's `pool` *does* go all the way down, and that difference is what trips people up.

---

## 3. Say who your pack is

Open `xipod_settings.json`. It's a small text file you can edit in Notepad, and it's short on purpose: it says **who** your pack is and nothing else.

```json
{
  "name": "Sea Shanties",
  "author": "your name",
  "description": "One line players read on the card.",
  "genres": ["folk", "shanty"]
}
```

That's the whole required file. `name`, `author` and `description` are what people read in the Addons tab; `genres` is what the genre filter there sorts by.

**Don't rename the file.** That exact filename is how Anarchy Music Engine recognises a pack, and it's identical for every pack anyone's ever made.

> **A line that starts with `_` is switched off.** The template uses that to ship examples you can see without them doing anything — `_type` is off, `type` is on. Delete the underscore to switch a line on, and the note above it says what it does.

> **Use forward slashes** in any folder path you write. A single backslash means something special inside this kind of file, and one in a path breaks the whole thing.

> Lost the file entirely? Open Notepad, paste the example above in, and save it in your pack's main folder as `xipod_settings.json`. Watch that Notepad doesn't quietly tack `.txt` onto the end without asking.

---

## 4. Say what it plays

Three more files sit beside it, one per kind of pack. **They hold what your pack plays**, which is the half that actually differs between a soundtrack, a DJ and a station:

| File | For |
|---|---|
| `xipod_clock_soundtrack.json` | Music that follows the screen: the Avenger, the Geoscape, a mission. **Most packs are this.** |
| `xipod_clock_dj.json` | A presenter who talks between records. |
| `xipod_clock_station.json` | Something a listener tunes to from the dial. |

**Open the one you're making and delete the other two.** Leaving them does no harm — a running-order file pointing at folders you never made finds nothing and stays quiet — so delete them for your own sake rather than the app's.

For a plain soundtrack you may not have to change anything at all: every screen in `xipod_clock_soundtrack.json` is already pointed at the folder it's named after, so filling `Content/STATE_AVENGER` is the entire job.

> **Prefer one file?** Write the whole pack in `xipod_settings.json` and delete all three running-order files. That's how every published pack works today and it still works exactly the same. Everything described on the rest of this page can go in either place.

### When the same thing is written in two files

The rule, in one sentence: **`xipod_settings.json` wins, and the running-order files fill in what it didn't say.**

Spelled out, because a rule nobody can predict is worse than no rule:

| The situation | What happens |
|---|---|
| A line only a running-order file has | that file's value |
| A line `xipod_settings.json` has | `xipod_settings.json` wins, always |
| Both hold a `{ … }` block | merged line by line, `xipod_settings.json`'s entries winning |
| Two running-order files both set it | merged in filename order |

**And the lines that say what a pack *is* are refused in a running-order file.** `name`, `author`, `description`, `genres`, `id`, `type`, `test` and `template` only count in `xipod_settings.json`.

Write one in a running-order file and it's ignored, with a line in the comms log naming the file and the setting — because a leftover running-order file that could rename your pack, or quietly turn it into a DJ, is exactly the trap the split was meant to avoid.

---

## 5. Test it

**Nothing here needs uploading to try it, and you don't need to start XCOM.**

1. In Anarchy Music Engine open **Options** and set the **Addon Testing / Offline Mod Folder** to any folder you like.
2. Put your pack folder in it.
3. On the **Addons** tab press **Refresh**. Your pack is listed with a **TEST** badge and its track count showing. Tick it on.
4. On the **Test Bench** tab press **Arm test mode**, press each screen button, and listen.
5. Press **Disarm** when you're done.

The Test Bench writes real log lines into a fake log and the app reads them exactly the way it reads XCOM's, so a pack that behaves there behaves in the game. Load the game afterwards if you like, but you don't need to for this.

**There's no Save button.** Ticking or unticking a pack writes the setting and rescans the library on its own, a beat after your last click — so the change is audible without restarting anything.

**Not there?** Hit **Refresh** again. The list is built when the panel is, so a pack you've only just dropped in is invisible until something goes and looks again — that's what Refresh is. It re-reads every pack's settings file *and* rescans the music behind it.

Every card carries a badge saying which folder its pack came out of, so you can always tell your in-progress copy from a subscribed one:

| Badge | Means |
|---|---|
| **TEST** | Found in your Addon Testing / Offline Mod Folder |
| **Music Library Folder** | Someone dropped it in beside your own tracks |
| **Workshop Folder** | An ordinary subscribed pack |

And a second badge says what kind of pack the app decided it is — **SOUNDTRACK**, **STATION** or **DJ** — which is the quickest way to find out that your `type` line didn't take. The list is grouped under those three headings too.

Working somewhere else? Copy the folder into `\SteamLibrary\steamapps\workshop\content\268500` instead. Either works — but a pack placed by hand is only searched for **three folders deep**, so don't bury it.

---

## 6. Upload it

Subscribe to the [Alternative Mod Uploader](https://steamcommunity.com/sharedfiles/filedetails/?id=1134322341), then run it from wherever Steam put it. Steam has to be running; nothing else does.

### Step 1 — Begin

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_upload_instructions/amu_step_01.png" alt="The uploader's opening screen, with a single Begin button" width="480">
</p>

### Step 2 — Upload…

**Click Upload… — top right, under *Open Workshop*. This is for a *new* pack.**

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_upload_instructions/amu_step_02.png" alt="The uploader's list of your Workshop items, with Upload... at the top right" width="720">
</p>

> ### ⚠️ **Upload…** always creates a *brand new* Workshop item
>
> Every time. It doesn't matter what id is sitting in your `.XComMod` file — the uploader discards it and makes a new one, then writes the new id back over your file. Use this button **once per pack, ever.**
>
> To update a pack you've already published, use [step 2b](#7-updating-a-pack-you-already-published) below instead. Getting this wrong is how you end up with three copies of your own pack on the Workshop and no idea which one your subscribers have.

### Step 2b — updating one you've already published

Click the pack's row in the list. Two links appear across it: **Edit Item** on the left and **Upload a new version** on the right. Either one keeps the item you already have.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_upload_instructions/amu_step_02b.png" alt="A selected row showing the Edit Item and Upload a new version links" width="720">
</p>

### Step 3 — choose your `.XComMod` file

Browse to your pack folder and pick the `.XComMod` file you renamed in [step 1](#1-copy-the-template). **The uploader ships whatever sits in that file's folder**, so picking the file is how you choose the pack.

Five green bars confirm it's happy: the mod info exists, the title is under 128 characters, the description is under 8,000, and there's no leftover code in the folder. A music pack has no code in it at all, so those last two are free.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_upload_instructions/amu_step_03.png" alt="Select Mod Package, with the file browser open on a pack's .XComMod" width="720">
</p>

### Step 4 — fill in the details, then **Next**

Title, description, preview image, visibility and tags, all on one page.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_upload_instructions/amu_step_04.png" alt="Additional Details: title, description, preview image, visibility and tags" width="720">
</p>

> ### 📛 Put **(XIPOD)** in the Workshop title
>
> ```
> GTA Radio Rock (XIPOD)
> Synthwave Avenger Pack (XIPOD)
> ```
>
> **Please do this.** The Workshop has no category for "music pack that needs Anarchy Music Engine", so the tag in the title is the only thing making these findable — searching **XIPOD** brings up the lot, yours included.
>
> It also saves someone subscribing to a pack, hearing nothing, and assuming it's broken. It isn't; they just don't have the app. The tag is a hint before that happens rather than an explanation afterwards.
>
> Only the **Workshop title** needs it. Your folder name from [step 1](#1-copy-the-template) stays short and punctuation-free.
>
> **Published examples to copy from:** the [**addon collection**](https://steamcommunity.com/workshop/filedetails/?id=3785517540) — every pack in it has its title, description and preview image laid out the way this section describes. Worth a look before you write your own.

Worth putting in the Workshop description itself:

- That it needs **Anarchy Music Engine** — the pack alone makes no sound whatsoever.
- That nobody has to enable it in a mod launcher; the Addons tab is the switch.
- Which parts of the game it covers, so people know what they're subscribing to.
- Where the music came from and under what licence, especially if it's your own work.

> **The preview picture has a hard size limit: 1,000,000 bytes.** Replace `ModPreview.jpg` in your pack folder with your own picture, under the same name, and keep it under that. The uploader drops a bigger one without a word — you find out when the Workshop page has no image on it. 512 × 512 is the recommended shape.
>
> It's worth doing well for a second reason: Anarchy Music Engine uses that same `ModPreview.jpg` as your pack's **cover art** on the in-game overlay, for free, without you declaring anything.

> **New items start as Friends Only.** That's Steam's default, not a mistake. Change the visibility on the item's own Workshop page when you're ready.

### Step 5 — upload

A change summary box, then **Upload**.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_upload_instructions/amu_step_05.png" alt="The What's changed page, with a change summary box and the Upload button" width="720">
</p>

### Step 6 — choose your `.x2proj` file

Partway through the upload it asks to *Select Mod Project to link with upload*. Point it at the `.x2proj` file in your pack folder.

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/mod_upload_instructions/amu_step_06.png" alt="Uploading, with the Select Mod Project dialog open on the pack's .x2proj" width="720">
</p>

> **That file is a formality and the template ships one.** Open it and it says *"This has been left purposely empty. Leave it empty."* — and it means it. Nothing reads it. The dialog only needs a file with that extension to exist, and all it does is write an id file down beside whichever one you pick.

Watch the Status panel while it works. **"Creating a new item."** is the line that tells you which route you took — if you meant to update an existing pack and you see that, you've just made a duplicate, and [step 2b](#7-updating-a-pack-you-already-published) is the fix for next time.

Then check your Steam Workshop page to confirm it arrived. And tell me about it — I'd genuinely like to see what people build with this.

---

## 7. Updating a pack you already published

**This is the one that catches people out**, so it gets its own heading rather than a footnote.

The **Upload…** button at step 2 *always creates a brand new Workshop item*. It throws away whatever id your `.XComMod` file is carrying and mints a fresh one. Use it once, for a pack that has never been published, and never again for that pack.

To update a pack you've already published:

1. Find it in the uploader's list.
2. Click its **row** — not the Upload… button.
3. Use **Upload a new version** or **Edit item**.

Your existing item is updated, your subscribers get the new version, and you don't end up with three copies of your own pack on the Workshop competing for the same audience.

---

## Soundtrack, station or DJ?

Your pack is one of three things, and by default it's the first. It's the same three the running-order files are named after, and the same three the Addons tab groups by.

**A soundtrack** plays in the background and changes with where the player is in the game — on the Avenger, on the Geoscape, in a firefight. The player never picks it and never sees it in a list. This is what you get by doing nothing, and for most packs it's the right answer: you wrote music for the game, and the game plays it at the right moments.

**A station** sits on the dial in the in-game overlay. The player can flick through the stations, tune to yours on purpose, and it stays on as they move around the game. You have to ask for this one.

**A DJ** is a presenter rather than a station. The listener assigns it to one of *their* stations on the **Stations** tab, and it talks between the records — its jingles, idents and chatter over their music or yours. It deliberately does **not** get a dial row of its own, because a DJ with nothing to play was an empty station nobody could tune out of.

Ask for a station in one of two ways.

**The whole pack is one station** — the common case. One line:

```json
{
  "name": "The Sundown Frequency 89.3",
  "type": "radio"
}
```

**Or only part of it is** — for a pack that carries background music *and* a station. List the stations under `dial`. Anything you don't list there stays background music:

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

`folders` is your soundtrack half — parts of the game pointed at folders. `dial` is your station half. The two don't affect each other, and a pack can have either, both, or neither.

A `dial` entry's `folder` is a **`STATE_` name**, not a path — the same name you used on the left in `folders`. Write a path there and you get a station that matches no track and quietly never appears.

Leave `"name"` off a `dial` entry and the station borrows the pack's own name. That's fine for one station and confusing for four, so name them if you have more than one.

For a DJ, the line is `"type": "host"`, and the template's `xipod_clock_dj.json` has the rest of it already written: which folder holds which kind of line, how often each kind comes up, and how many records play between two breaks.

> **`type` only counts in `xipod_settings.json`.** A running-order file that sets it is refused out loud, and that refusal is the whole reason the rule exists — a leftover `xipod_clock_dj.json` in a soundtrack pack would otherwise relabel it as a presenter and take it off the screens it was written for.

> **Why you have to ask for a station at all.** Every pack used to land on the dial automatically, which meant a pack of forty combat tracks showed up as forty things to tune to. Nobody tunes to Combat Music on purpose. Asking keeps the dial down to the things somebody actually built as stations.

---

## The optional bits

Everything above is a complete pack. These are the extras, and every one of them is optional — leave them out and nothing changes. They go in `xipod_settings.json` or in your running-order file; either works.

### More you can write

| Add this line | What it does |
|---|---|
| `"id": "my-radio"` | A name your pack gives itself, so the listener's on/off switch still finds it after the folder gets renamed. **Only used for a pack sitting in the listener's music folder** — Workshop and testing packs already have a name that doesn't move. 1–64 letters, digits, `-` or `_`; anything else is turned down flat, with a line in the comms log saying so. |
| `"track_names": { … }` | What your files are called **on air**, rather than what they're called on disk. On the left, just the filename — capital letters don't matter. On the right, the name you want people to see. Write nothing here and your filenames show, which is what every published pack does today. |
| `"fx": "none"` | **Leave my audio alone.** No filter, no room, no crusher — what you mastered is what plays. |
| `"fx": { … }` | These exact settings, for everything in this pack. Same words the app's own presets use. |
| `"fx": { "folders": { … }, … }` | One pack, two kinds of audio. |
| `"force": { "loop": [ … ] }` | **This music goes round.** The screens where *your* tracks should play again instead of moving on, whether or not the listener has that screen's Loop Track box ticked. |
| `"force": { "random_start": [ … ] }` | **This recording is too long to start at the top.** Folders whose files drop in at a random point, the way you tune into something already playing. |

**About `fx`, because it's the one worth understanding.** Normally the *listener* owns the sound: they pick a preset for each part of the game and everything plays through it. That's right when your pack is ordinary music.

It's wrong when you've already dressed it up — if you mastered your tracks to sound like a radio, their radio filter goes on top of yours, and two radios stacked is not a stronger one.

Anything you don't mention falls back to the app's own starting value, not to the listener's sliders, so your pack sounds the same for everyone. That's the whole point of writing `fx` at all.

`fx.folders` exists because a pack can be both. Resistance Radio Redux is what it was built for: its songs were mastered with the radio sound already on them, and its DJ was voiced dry.

```json
"fx": {
    "folders": {
        "RRM_Blues/music_blues": "none",
        "RRM_Rock/music_rock": "none"
    }
}
```

The songs play untouched. **A folder you leave out is left alone too** — the DJ's folders aren't listed, so his lines go through whatever the listener has set for wherever they are in the game. That's what makes him sound like he's on the same radio as the music instead of standing in the room next to it. A path that points outside your pack is ignored, and the rest of your `fx` settings still apply.

**`fx.roles` says the same thing by what a file *is*, rather than where it sits.** If your music is spread across a dozen folders — or mixed in beside the DJ — one line covers all of it:

```json
"fx": {
    "roles": { "music": "none" }
}
```

Every music track plays untouched — files ending `_music`, and files with no tag at all, since an untagged file counts as music — whatever folder it's in. The jingles and the DJ still go through the listener's settings.

When two of your rules cover the same file, the narrower one wins: a **folder** rule beats a **role** rule, and a **role** rule beats the setting you gave the whole pack.

**About `force`, for music with no ending.** A Geoscape bed written to run under the screen is spoiled by shuffling to something else halfway through. Looping is normally the listener's switch — one box per screen, and it starts off — so a bed like that only loops for the people who go and find it. Name the screen instead:

```json
"force": {
    "loop": ["STATE_GEOSCAPE", "STATE_SQUADSELECT"]
}
```

**It covers your tracks and nobody else's.** On the same screen, on the same evening, a track from another pack or from the listener's own folder plays the way *they* set it. Nothing of theirs is changed or remembered: their boxes still say what they chose, and the comms log says whose pack looped a track each time it happens.

Name screens the way they're named in `folders` — a screen and its `_LOOP` twin mean the same screen here, so `STATE_GEOSCAPE` and `STATE_GEOSCAPE_LOOP` both say "the Geoscape". The six that can loop are main menu, Avenger, Geoscape, squad select, mission explore and mission combat; victory and defeat play once and stop, so naming one gets you a line in the log and nothing else. There's no way to force looping *off* — if you don't name a screen, the listener decides.

**One thing to get right: name the plain screen in `folders` too.** If your looping music sits in a folder you called `STATE_GEOSCAPE_LOOP`, point `STATE_GEOSCAPE` at that same folder as well:

```json
"folders": {
    "STATE_GEOSCAPE":      "Content/geoscape_loop",
    "STATE_GEOSCAPE_LOOP": "Content/geoscape_loop"
}
```

A screen plays out of the **plain** pool while the listener's Loop Track box is off — and that pool has their own Geoscape folder in it. Name only the `_LOOP` one and, for anybody who has music there already, yours never comes up at all, so there's nothing of yours for `force` to loop. Name both and they share one pool, which is where "mine loops, theirs doesn't" happens. The app warns you by name if you force a screen you haven't named.

**About `random_start`, for mixes and long sets.** A two-hour DJ mix is not a track, it's a broadcast. Start it at 0:00 every time and nobody ever hears past the first few minutes — the app rebuilds the playlist whenever the screen changes, so a station someone tuned to begins its file again each time they move. Name the folder and it drops in somewhere at random instead:

```json
"force": {
    "random_start": ["Content/resistance_radio"]
}
```

This one names **folders** where `loop` names screens, and it has to: a station someone tuned to plays over every screen, so there's no screen to name it by.

**It's not Radio Mode.** Radio Mode drops in at random *and* re-tunes to something else five minutes later. This moves the start and nothing else — your recording plays on from where it came in, right to the end. Only music is ever cut into: a jingle, an ident or a DJ line always starts at the top, whatever folder it's in. A folder outside your pack is refused, and the log says which.

**Watch it near a station.** Looping one track means a running order never reaches its next slot, so if you wrote one for that screen, only name it if you meant it.

**Naming your stations.** Each entry under `stations` takes a `"name"`, and that name is what the listener sees. Leave `name` off and the entry borrows the pack's own name — which is why four stations in one pack all reading "Test Pack" means you've forgotten one.

> **Naming one doesn't put it on the dial.** The `name` is only what it's *called*. Whether a listener can tune to it at all is a separate question, answered by `type` or `dial` — see [Soundtrack, station or DJ?](#soundtrack-station-or-dj). Name a station and skip that step and you've named something nobody can pick.

> `"station_names"` is **not** for you. It's a setting in the *listener's* own `xipod_settings.json`, sitting beside their music, and it renames *their* `STATE_` folders on the dial. Put it in a pack and nothing happens at all — we tried it in the real app and confirmed that. Use `name` on your station entries instead.

### Naming your files

You don't have to name files anything in particular. A file with no tag on it counts as music, which is what most files are.

But end the name with a word saying what the file is — a **role** — and the app knows what it's holding:

```
blues_jingle_01.mp3        ->  jingle
blues_stationid_id_04.mp3  ->  id
blues_daytoday_dj_12.mp3   ->  dj
```

The roles are `music`, `jingle`, `dj`, `transition`, `ad`, `news`, `id`, `intro`, `outro`, `bed`, `time` and `weather`, and most have alternatives — `sweeper` is a `transition`, `host` is a `dj`, `advert` is an `ad`.

**Only the last two parts of a name are read**, and that's on purpose: it's what stops a song called `The_DJ_Song.mp3` being treated as host chatter. Tag a folder this way and you get a sensible rotation for free, without writing a running order at all.

### A running order, and its own sound effects

> The setting below is called `stations`, and it is **not** what puts your pack on the in-game dial. It sets a running order. The dial is `dial`, described in [Soundtrack, station or DJ?](#soundtrack-station-or-dj) above. Two different jobs that both got called "station" for a long time.

Add `stations` and your pack stops being a folder to shuffle and becomes a **running order** — jingle, the host says one line, four songs, round again. `xipod_clock_station.json` in the template is one already written, with three lines in it you can add to.

That has [a page of its own](The-format-clock), where it's called a format clock; everything on it applies to a pack unchanged.

That includes **[scoring the battlefield](The-format-clock#-scoring-the-battlefield)** — different music in the sewers than downtown, a theme for the Assassin, something ominous for a Retaliation. There is **no folder naming trick for any of that**: a `STATE_MISSION_COMBAT_CHOSEN` folder is a folder the app ignores. Those extra conditions only exist inside a running order, so if you want them, this is the setting to write.

*(Read the honesty section on that page before you build a pack around a Chosen theme — pointing music at a particular enemy is very experimental and can be missed.)*

An `sfx` setting in the same file swaps out the tuning sound for your pack. Which one wins, in the app's own words: *"Nearest the listener wins: a station's own `sfx` block, then the `sfx` block in the music folder's `xipod_settings.json`, then an enabled addon's, then the installed mod's."*

---

## Handing a pack to a friend

The Workshop isn't the only way out. Zip your pack folder up, send it, and they unzip it into their music folder — whichever one their **Music Library Folder** setting points at. It'll show up in the Addons tab with a **Music Library Folder** badge, and it plays exactly as a subscribed pack does.

Two things make this worth doing properly:

- **Give it an `"id"`.** A pack in the music folder is identified by whatever the folder is called, and folder names don't survive travel — unzip it as `RadioPack (1)` because there was already one, and it's a different pack as far as the app is concerned, so a pack they'd switched off comes back on. An `"id"` travels with the pack. The app tells them off in the comms log if you didn't write one.
- **Give it a folder of its own.** Unzip it *beside* their `STATE_*` folders, not *into* one. A pack found inside one gets named and skipped: *"STATE_AVENGER looks like a music pack, but it is one of your own music folders — move the pack into a folder of its own beside it."*

---

## Troubleshooting

**Pack doesn't appear in the Addons tab.**
- Press **Refresh** first. The list doesn't check on its own, and a pack that arrived after the app started isn't in it.
- Is the file named exactly `xipod_settings.json`? That filename is the only thing marking a folder as a pack. Check Notepad hasn't saved it as `xipod_settings.json.txt` — turn file extensions on in Explorer if you can't tell at a glance.
- Can the app still read the file? One comma in the wrong place is enough to break the whole thing. When the app can't read one it names the file and the problem in the comms log, so look there before you look anywhere else.
- Is it buried? A pack placed by hand is searched **three folders deep** and no further. In the Workshop folder, a folder Steam made (the numeric one) is searched at its root only.
- Changed a folder in **Options** just now? Refresh reads the *saved* settings. Options commits when a box loses focus, so click somewhere else first.

**Pack appears but shows 0 tracks.**
The folder's genuinely empty. That count is every audio file anywhere under your pack, so if it reads 0 the audio isn't in the folder you think it is — open the folder you handed over and look.

**Pack appears with tracks but nothing plays.**
- **Is your audio in a folder inside the folder you named?** Only the folder you name is read. That's the most common version of this by a distance.
- Does the part of the game you filled in match where you're actually testing? A pack that only covers `STATE_AVENGER` will stay dead quiet on the Geoscape.
- Does the path in your settings match the folder you actually made? A name the app doesn't recognise on the left is skipped, and it says so in the comms log.
- Have you switched that part of the game off in the app? Those switches take effect immediately, so flip it and listen — no restart needed.
- Is your own music folder covering the same part of the game? Yours always wins when two files share a filename.

**It's on the dial when it shouldn't be, or missing when it should.**
Check the kind badge on its card — **SOUNDTRACK**, **STATION** or **DJ**. If it's not the one you meant, your `type` line didn't take: check it's in `xipod_settings.json` and not in a running-order file, and check the comms log for a refusal naming it.

**Two packs, one part of the game.**
Their tracks go into one pile and get shuffled together, so airtime works out roughly in proportion to how many tracks each one brought — a forty-track pack will be heard more than a four-track one, and that's arithmetic rather than a bug. Untick one in the Addons tab if you'd rather hear the other.

**I uploaded an update and got a second Workshop item.**
You used **Upload…** instead of the row. See [step 7](#7-updating-a-pack-you-already-published). Delete the duplicate from your own Workshop page and use the row route from now on.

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

Each of the first six also comes in a `_LOOP` version — `STATE_AVENGER_LOOP` and so on. The app uses the `_LOOP` folder when the player has turned looping on for that part of the game: one track, repeated, instead of cycling through the lot.

It borrows from the other folder in either direction, so a pack that fills only the `_LOOP` folders still plays with looping off, and one that fills only the plain folders still plays with it on.

`STATE_RESISTANCE_RADIO` is the interesting one: it feeds **Radio Mode**, where every track starts at a random point, as though you'd tuned into a broadcast that was already well underway. Long stuff — DJ banter, fake adverts, hour-long station rips — is precisely what it's built for.

Type a name that isn't on this list and the app skips it and says so in the comms log.

---

## Reference: what's in the template

| | |
|---|---|
| `xipod_settings.json` | Who your pack is. **Required** — it's how the app finds you. |
| `xipod_clock_soundtrack.json` | What a soundtrack plays. Keep this one, or delete it. |
| `xipod_clock_dj.json` | What a DJ pack plays. |
| `xipod_clock_station.json` | What a station plays. |
| `Content/STATE_*` | One folder per part of the game. |
| `Content/dj`, `Content/jingle`, `Content/music` | For a DJ pack. |
| `ModPreview.jpg` | Your Workshop picture, and your cover art in the overlay. Replace it, same name, under 1,000,000 bytes. |
| `<name>.XComMod` | What Steam reads. This is the file you pick partway through [uploading](#6-upload-it), and picking it is how you choose which folder goes up. |
| `<name>.x2proj` | What the uploader asks for at the end. Deliberately empty — nothing reads it, it only has to exist. |
| `Readme.txt` | Scratch paper for your Workshop description. |
| `README.md` | The template's own full guide, kept beside the files: every setting a pack can have, and both ways of writing one. You never have to come back here mid-job. Rewrite it for your players or delete it — a pack doesn't need it. |

---

## Getting help

Stuck? Get in touch through the Steam Workshop page and say which step you're on. If it's an upload problem, say which button you pressed — nearly all of them come down to **Upload…** versus the row.
