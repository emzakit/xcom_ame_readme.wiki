# 📻 Stations

A **station** is a thing you make. Give it a name, point it at your music, say
which screen it plays on — and if you want a voice on it, give it a DJ.

That's the whole idea. The **Stations** tab is where you build your own dial:
one station for the ship, one for the Geoscape, one for whatever you've got on
the D: drive that only makes sense at 2am.

> **This used to work the other way round.** The tab was **Assign DJ**, and a
> DJ pack was the thing you owned — you handed *it* a folder. That worked
> right up until you wanted a station with no DJ on it, or two stations on one
> screen, or one folder of music with a name of its own. So it turned over: you
> make the station, and a presenter is something you give *to* one. If you
> knew the old tab, everything you did on it is still here — it's just filed
> under the station now instead of under the person.

---

## The five-minute version

1. Open the app, click **Stations**, type a name into the box at the top and
   press **Create station**. (The button stays dead until you've named it —
   a station with no name is a row you can't tell from the next one.)
2. A card appears. **Plays** — point it at a folder of your own music.
   **Browse…** is there because a folder is easier to pick than to type.
3. **Plays on** — tick the screen. The Avenger, the Geoscape, combat, wherever.
4. That's a working station. Play the game.
5. Want a voice on it? **DJ** — pick a presenter from the dropdown, press
   **Preview** to hear them first, and they'll host it.

Nothing to restart. Nothing to rescan by hand.

> ⚠️ **Nothing plays until a station has both a source and a screen.** A name
> on its own does nothing, a folder with no screen ticked does nothing, and a
> ticked screen with an empty box does nothing. The card says which half is
> missing rather than leaving you to guess.

---

## What's on a card

<p align="center">
  <img src="https://raw.githubusercontent.com/emzakit/xcom_ame_readme/main/assets/img_stations.png" alt="The Stations tab: a name box and Create station button at the top, one folded row per station, and below them one station opened out into its full set of controls" width="720">
</p>

<p align="center"><em>Two stations. <strong>Blues</strong> is folded up — the header alone tells you it has a DJ and nothing to play yet. <strong>Rock</strong> is open, showing every control a card has.</em></p>

Each station folds open into the same set of controls.

| Control | What it does |
|---|---|
| **Name** | What you call it. Yours entirely — the app never invents one. |
| **Plays** | A folder on this machine. Everything underneath it counts. |
| **Browse…** | Picks the folder without typing it. |
| **Plays on** | Which of the game's screens this station takes. |
| **Default station** | Which station that screen starts on. See [below](#several-stations-on-one-screen). |
| **DJ** | Who presents it, or *Nobody — just the music*. |
| **Preview Jingle** · **Preview DJ** | Hear that presenter before you commit to them — the two halves on separate buttons, so you can audition one without the other. |
| **Remove** | Forgets the station. Your music and the DJ pack are untouched. |

A station with a DJ on it grows two more rows: **Songs between links**, and
the tick boxes for what else that presenter plays.

### What the header says

Folded up, a card still tells you where it stands — read down the page, the
headers are the dial.

| The header says | It means |
|---|---|
| **on Avenger now** | This is the station playing on the Avenger. |
| **also on Avenger** | Ready to go, but another station has that screen. |
| **nothing to play yet** | Named, and not pointed at anything. |
| **no screen yet — pick one** | It has music. It has nowhere to play it. |

The last two are two halves of doing nothing, and they're two different
sentences because the fix is different. Neither of them says *on Avenger*,
because a screen ticked with no music is a station that plays nothing, and a
page that claimed otherwise would be lying about the one rule it exists to
teach.

---

## Plays: where the records live

**Plays** points at **a folder on this machine**, and everything underneath it
counts — so aim it at `E:\Music`, let the artist folders sort themselves out,
and think about it no further. **Browse…** is there for when you'd rather point
than type. The line under the box then says what it found — *"217 tracks
found."*, or that the folder is empty, or that it isn't there any more.

**Type something that isn't a folder you have** — a mistyped path, a drive
letter that moved — and the card says so and stores nothing:

```
That is not a folder I can find on this machine.
Check the path, or use Browse.
```

What you typed stays in the box so you can fix the one wrong character rather
than start again, and nothing is stored until it's a folder that's really
there. That matters more than it sounds: the moment a station claims a screen,
the game's own music is switched off to make room for it — so one that claims
a screen and then can't fill it leaves you with silence rather than a fallback.
Silence with the fallback already stood down is worse than a complaint.

---

## Several stations on one screen

You can make as many stations as you like, and **more than one of them can
name the same screen**. Three stations on the Avenger is a perfectly ordinary
thing to build.

**One of them plays.** The **Default station** button is how you say which:
press it on a card and that's the station its screen starts on when the game
launches. The others sit there ready, reading *also on Avenger*.

Never press it and you still get music — a screen with no default falls back to
the first station on it, so the button changes *which* one rather than
switching the screen on.

> ⚠️ **Right now the default is the one you get, for the whole session.**
> Making a second station on a screen doesn't give you a way to flip between
> them mid-game yet — the machinery to remember a mid-session change is built
> and there's nothing wired to it, so what actually plays is whatever
> **Default station** says. If you want a different one on the Avenger
> tonight, press **Default station** on it before you launch.
>
> The app's own **Stations** page says the overlay dial does this. It doesn't,
> not yet. We'd rather tell you that here than have you hunt for a control
> that isn't there.

**The overlay's station list is a different dial.** It lists your *packs* and
your `STATE_` folders, and tuning to one of those plays it directly, over the
top of whatever the screen was doing. That still works exactly as it always
has — it just isn't the thing that picks between two stations you made.

---

## Giving a station a DJ

Some packs don't ship music. They ship a **person** — the jingles, the station
idents, the links between records, the ad reads — and leave the records to you.

You get a DJ with patter. The DJ gets four thousand of your MP3s. Everybody
wins, and nobody has to post four gigabytes of somebody else's music around to
make it happen.

Install one the way you'd install any pack — subscribe on the Workshop, or drop
the folder into your music folder — switch it on in the **Addons** tab, and it
turns up in the **DJ** dropdown on every station card. *Nobody — just the
music* sits at the top, which is where a station starts.

### Preview — hear them first

Two buttons, one per half of what a presenter brings: **Preview Jingle** plays
the station ident, **Preview DJ** plays them talking. Up to eight seconds each
— a shorter clip plays right through, a long one is cut and faded — and both
are drawn at random from what the pack ships, so pressing either twice gets you
two different clips.

It plays through your speakers on its own, without touching whatever the app is
already playing, so you can audition four presenters in a row without stopping
the music.

> **A pack missing one half says so rather than playing silence** — *"…'s pack
> ships no jingle."*, or *"…'s pack ships no voice clips."* That's a pack that
> ships only ads, or only station idents. It works fine on a station; there's
> just nothing to audition on that button. Press either with no DJ picked and
> it tells you that instead.

### Songs between links

How many of your records play before the jingle and the DJ come back. It starts
at whatever the pack author wrote into their own running order, or 5 if they
wrote nothing. Your number beats both.

### "Also play" — the tick boxes

The boxes on each card are built **from what that pack actually ships**. Ships
no ads, no *Ads* box gets drawn. Depending on the pack you might see *Jingles*,
*Station idents*, *Ads*, *News*, *Time checks*, *Weather*, *Stings*, *Intro*,
*Outro* and *Backing beds*.

There's a **DJ breaks** group too, for packs that sort their talking into
kinds: *Introductions*, *Into the music*, *Out of the music*, *Station IDs* and
*Stories*.

Untick anything you're bored of. Switch the DJ off entirely and the **DJ
breaks** boxes grey out with them — there's nothing left for them to shape.

These belong to the **station**, not to the person. The same presenter on two
stations can be chatty on one and told to keep it brief on the other.

---

## A DJ nobody has given a station to

Install a personality pack and it appears at the **bottom of the Stations tab**
on a card of its own, with its name, its description and a **Preview** button.
One button — **Make a station for {DJ}** — turns it into a station named after
them, ready for you to point at your music.

**That card is the only place in the app you'll see them.** Until a DJ is on a
station with something to play, they're **not on the overlay's station dial**,
and **Show all stations** doesn't bring them back. That switch is about which
*screens* are worth tuning to, and "show me everything" is a fair answer to
that question. It isn't a fair answer to "this presenter has nothing to play".

> **And there's a reason for that.** An unassigned DJ on the dial would announce
> that presenter by name in the comms log, and then play **the screen's own
> shuffle** underneath — somebody else's records, wearing their name, with
> nothing anywhere saying so. The dial would be telling you something that wasn't
> true, and that's worse than a station that isn't offered.

Give them a station with music on it and they're on the dial straight away.
Nothing to restart.

---

## When a station is on air and playing nothing

If a station is on air with nothing to play, the comms log tells you which of
three things it is:

```
Assign DJ: bluesfm is on avenger and has nothing to play — that folder is not there (D:\Music\Blues).
Assign DJ: bluesfm is on avenger and has nothing to play — that folder holds no music (D:\Music\Blues).
Assign DJ: bluesfm is on avenger and has nothing to play — none of the 43 records in it reached that screen — another folder already has those filenames (D:\Music\Blues).
```

> **Yes, it still says "Assign DJ".** The comms log prefix hasn't caught up with
> the tab's new name. Same message, same meaning.

The first two speak for themselves. The third one is sneaky, looks like a bug,
and isn't — so here's what's going on.

**The app only ever plays one copy of a song.** If the same filename turns up
twice — once in your `STATE_AVENGER` folder and once in the "DJ music" folder
you copied it into — the app keeps one and quietly drops the other, so you
don't hear that track twice as often as everything else. The one it keeps is
the copy in the screen's own folder. Which leaves the station's folder holding
nothing at all.

**The fix takes ten seconds: point the station at the screen's own folder**, or
at a folder of *different* music. Either works fine. Copying your Avenger tracks
into a second folder is the one arrangement that doesn't — and left unsaid it
fails in total silence, with the card cheerfully reading *"on Avenger"* and
*"43 tracks found"* while your own music plays underneath a presenter who
never says a word. Somebody lost an hour to that. So the app just tells you.

---

## Empty states, and what they mean

* **"No stations yet."** — you haven't made one and you have no DJ packs
  switched on. Press **Create station**, or install a personality pack from the
  Workshop and switch it on in **Addons**.
* **"nothing to play yet"** — a station with a name and no source. Point it at
  a folder.
* **"no screen yet — pick one"** — it has music and nowhere to play it. Tick a
  screen under **Plays on**.
* **"That is not a folder I can find on this machine."** — what you typed isn't
  one, so nothing was stored. It's still in the box; fix it or press
  **Browse…**.
* **"That folder has no music in it."** — exactly what it says.
* **"That folder isn't there any more — is the drive plugged in?"** — the
  setting survives an unplugged drive. Plug it back in, hit Save & Rescan, and
  it carries on where it left off.
* **"No presenter on this station — your records play on their own."** — no DJ
  picked, which is a perfectly good way to run a station.

---

## Want to *ship* a DJ?

The authoring half — the `host` and `host_note` fields, the `"yours": true`
slots, and the rules the running order follows — lives on
**[The format clock → Shipping a DJ with no music](The-format-clock#shipping-a-dj-with-no-music)**.

Short version: two fields on your station, one field on the slots you leave
open, and **no music in the pack at all**. Which also means no rights problem,
which is rather the point.
