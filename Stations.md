# 📻 Stations

**A station is a thing you make.** Give it a name, point it at your music, say where in the game it plays — and if you want a voice on it, give it a DJ.

> 📦 **Full Music Pack & Station Guide:** This entire page is wrapped and expanded inside the master handbook: **[Making a music pack](Making-a-music-pack#-stations--the-in-game-dial)**. If you want to combine stations with custom soundtracks, format clocks, and live battle events in a single mod, head over there!

This page covers setting up your own dial on the **Stations** tab inside the app: one station for the ship, one for the Geoscape, and one for whatever you've got on the D: drive that only makes sense at 2am.

---

## The five-minute version

1. Open the app and click the **Stations** tab.
2. Type a name into the box at the top and press **Create station**. The button stays dead until you've named it — a station with no name is a row you can't tell from the next one.
3. A card appears. Find **Plays**, and point it at a folder of your own music. **Browse…** is there because a folder is easier to pick than to type.
4. Find **Plays on**, and tick where in the game it should play. The Avenger, the Geoscape, combat, wherever.
5. That's a working station. Go and play the game.

Want a voice on it? On the same card, pick a presenter from the **DJ** dropdown. Press **Preview** to hear them first, and they'll host it.

Nothing to restart. Nothing to rescan by hand.

> ⚠️ **A station needs both a folder of music and somewhere to play it.** A name on its own does nothing. A folder with nothing ticked does nothing. A tick with an empty music box does nothing. The card tells you which half is missing rather than leaving you to guess.

---

## What's on a card

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_stations.png" alt="The Stations tab: a name box and Create station button at the top, one folded row per station, and below them one station opened out into its full set of controls" width="720">
</p>

<details open>
<summary><b>Click to inspect controls & card headers</b></summary>

| Control | What it does |
|---|---|
| **Name** | What you call it. Yours entirely — the app never invents one. |
| **Plays** | A folder on this machine. Everything underneath it counts. |
| **Browse…** | Picks the folder without typing it. |
| **Plays on** | Where in the game this station takes over. |
| **Default station** | Which station plays there first. See [below](#several-stations-in-one-place). |
| **DJ** | Who presents it, or *Nobody — just the music*. |
| **Preview Jingle** · **Preview DJ** | Hear that presenter before you commit to them — the two halves on separate buttons, so you can audition one without the other. |
| **Remove** | Forgets the station. Your music and the DJ pack are untouched. |

### What the header says

Folded up, a card still tells you where it stands:
| The header says | It means |
|---|---|
| **on Avenger now** | This is the station playing on the Avenger. |
| **also on Avenger** | Ready to go, but another station has the Avenger. |
| **nothing to play yet** | Named, and not pointed at anything. |
| **no screen yet — pick one** | It has music. It has nowhere to play it. |

</details>

---

## Plays: where the records live

<details>
<summary><b>Folder path rules & missing folder handling</b></summary>

**Plays** points at **a folder on this machine**, and everything underneath it counts. Aim it at your music folder, let the artist folders sort themselves out, and think about it no further. **Browse…** is there for when you'd rather point than type.

The line under the box then says what it found — *"217 tracks found."*, or that the folder is empty, or that it isn't there any more.

**Type something that isn't a folder you have** — a mistyped path, a drive letter that moved — and the card says so and stores nothing:
```
That is not a folder I can find on this machine.
Check the path, or use Browse.
```
What you typed stays in the box so you can fix the one wrong character rather than start again, and nothing is saved until it's a folder that's really there.

</details>

---

## Several stations in one place

You can make as many stations as you like, and **more than one of them can tick the same part of the game**. Three stations on the Avenger is a perfectly ordinary thing to build.

**One of them plays.** The **Default station** button is how you say which: press it on a card and that's the station you'll get there when the game launches. The others sit ready, reading *also on Avenger*.

Never press it and you still get music — with no default set, the first station that ticked that part of the game plays. So the button changes *which* one you get, rather than switching anything on.

> ⚠️ **Right now the default is the one you get, for the whole session.** Making a second station for the same place doesn't yet give you a way to flip between them mid-game. If you want a different one on the Avenger tonight, press **Default station** on it before you launch.

---

## Giving a station a DJ

<details>
<summary><b>Auditioning DJs, link intervals, and break categories</b></summary>

Some packs don't ship music. They ship a **person** — the jingles, the station idents, the links between records, the ad reads — and leave the records to you.

You get a DJ with patter. The DJ gets four thousand of your MP3s. Everybody wins, and nobody has to post four gigabytes of somebody else's music around to make it happen.

> 🎁 **8 Bundled DJs:** All eight official DJ packs (Roy Hollis, Boom-Bap Steele, Roxy, Valentine Sable, Jetpack Jimmy, Duke Van Halen, Sister Don Daddy Cool, and DJ Donk On It) ship bundled directly inside the Steam Workshop binaries item (`3801304028` under `DJs/`). When you subscribe to the app, they're discovered automatically!
>
> 📻 **Automatic booth assignment:** Station packs like **Resistance Radio Remade** declare their own hosts. When both the station pack and DJs are present, the app automatically pairs each presenter to their booth without you lifting a finger.

To use one manually:
1. Install the pack — subscribe on the Workshop, use the bundled DJs, or drop a pack into your music folder.
2. Switch it on in the **Addons** tab.
3. It turns up in the **DJ** dropdown on every station card. Pick it there.

### Track names on the dial
When a station plays audio from an addon pack whose `xipod_settings.json` includes custom `track_names`, the overlay shows clean, formatted song titles and artist names rather than raw file names on disk.

### Preview — hear them first
Two buttons, one per half of what a presenter brings. **Preview Jingle** plays the station ident. **Preview DJ** plays them talking.

Up to eight seconds each — a shorter clip plays right through, a long one is cut and faded — and both are drawn at random from what the pack ships, so pressing either twice gets you two different clips. It plays through your speakers on its own without touching whatever the app is already playing.

### Songs between links
How many of your records play before the jingle and the DJ come back. It starts at whatever the pack's author set in their own running order, or 5 if they set nothing. Your number beats both.

### "Also play" — the tick boxes
The boxes on each card are built **from what that pack actually ships**. Depending on the pack you might see *Jingles*, *Station idents*, *Ads*, *News*, *Time checks*, *Weather*, *Stings*, *Intro*, *Outro* and *Backing beds*.

There's a **DJ breaks** group too, for packs that sort their talking into kinds: *Introductions*, *Into the music*, *Out of the music*, *Station IDs* and *Stories*. Untick anything you're bored of.

</details>

---

## A DJ nobody has given a station to

Install a personality pack and it appears at the **bottom of the Stations tab** on a card of its own, with its name, its description and a **Preview** button. One button — **Make a station for {DJ}** — turns it into a station named after them, ready for you to point at your music.

---

## When a station is on air and playing nothing

<details>
<summary><b>Diagnosing silence and duplicate track dropping</b></summary>

If a station is on air with nothing to play, the comms log tells you which of three things it is:
```
Assign DJ: bluesfm is on avenger and has nothing to play — that folder is not there (D:\Music\Blues).
Assign DJ: bluesfm is on avenger and has nothing to play — that folder holds no music (D:\Music\Blues).
Assign DJ: bluesfm is on avenger and has nothing to play — none of the 43 records in it reached that screen — another folder already has those filenames (D:\Music\Blues).
```

**The app only ever plays one copy of a song.** If the same filename turns up twice — once in your `STATE_AVENGER` folder and once in the "DJ music" folder you copied it into — the app keeps one and quietly drops the other, so you don't hear that track twice as often as everything else.

The one it keeps is the copy in your `STATE_AVENGER` folder. Which leaves the station's folder holding nothing at all.

**The fix takes ten seconds: point the station at your `STATE_AVENGER` folder**, or at a folder of *different* music.

</details>

---

## Want to *ship* a DJ?

Building a DJ pack to host other people's music is covered in detail in **[Making a music pack → The Format Clock](Making-a-music-pack#-the-format-clock-deep-dive)**.
Short version: use `"yours": true` on your music slots, ship only the voice and idents, and enjoy zero copyright headaches!
