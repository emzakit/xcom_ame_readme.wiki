# ❓ Questions that keep coming in

**Questions I've been asked more than once, answered properly in one place.** If yours isn't here, [Troubleshooting](Troubleshooting) covers the things that go wrong, and [Features](Features) covers what the buttons do.

Right now there's one question on this page. It's the technical one people keep asking, so it gets a full answer rather than a shrug.

---

## IS THIS A VIRUS!?

No. [Covered here.](https://github.com/emzakit/xcom_ame_readme/wiki/Building-the-exe)

[Changelogs hold the VirusTotal results.](https://github.com/emzakit/xcom_ame_readme/wiki/Changelog)

---

## So, why not just use MMS?

This doesn't require Modbuddy or the SDK. You just drag and drop files into folders and it plays. Bish, bash, bosh. Easy.

* [More detailed guide on that here](https://github.com/emzakit/xcom_ame_readme/wiki/Making-a-music-pack)
* [This is how the app works](https://github.com/emzakit/xcom_ame_readme/wiki/How-it-works)

---

## 🎛️ Is this heavy on my PC compared with Wwise?

**Short answer: it costs the game almost nothing, and your desktop about 160–170 MB.** If that's all you wanted, you can stop here.

**Wwise is a professional sound engine** that a game is built around. It runs *inside* the game and owns every noise the game makes. It's built for thousands of sounds a second: footsteps, gunfire tails, or an alien snarling from behind you.

Anarchy Music Engine is a radio station that happens to be listening to your game. It's a separate program that sits outside XCOM and plays records depending on what it hears e.g. THE CHOSEN HAS APPEARED > play Chosen music.

Our half inside XCOM is **thirteen small scripts** whose entire job is noticing where you are in the game and saying so out loud. Here is everything that happens when you move somewhere new, copied straight out of the mod (`XiPod_UISL_Shell.uc`, if you want to go and look):

```unrealscript
class'XiPod_Settings'.static.SetCurrentScreen("SHELL_MENU");
`log("XIPOD: STATE_SHELL_MENU");
```

Setting one value, and printing one line of text. That's it.

**XCOM holds none of our music in memory, sets nothing aside to play it with, runs no effects for us, and never reads a file on our behalf.** We can't be eating into the game's sound budget, because we never go near it.

Wwise is the exact opposite, on purpose. Its sound files sit loaded and waiting, it sets aside room for however many noises might play at once, its effects run alongside the game's own sound work every few thousandths of a second, and big files are read off your disk by the game itself as they play. Every bit of that is money well spent when you're mixing a firefight — and every bit of it comes out of the game's pocket.

### Where Wwise would win comfortably

Before we play a track we unpack it into raw sound, which takes roughly **10 MB of memory per minute of music**. An hour-long station rip would be about **657 MB** if we swallowed the lot in one go — which is exactly why we don't, and why Radio Mode works five minutes at a time. On top of that we're a whole separate program, with a window and everything needed to play and shape audio in it.

Wwise would use a fraction of that for the same result. It keeps its audio squashed down and unpacks it in small pieces as it goes, it manages its memory properly, and its effects are hand-tuned by people who do this for a living. If your question is *how much of my RAM does this cost*, Wwise wins and it isn't close.

**The trade is deliberate.** We spend the **desktop's** memory — which in 2026 is plentiful and sitting idle while a turn-based game thinks about its next move — so that we can spend none of the **game's**.

### So what does it actually use?

**About 160–170 MB.** That's the app playing music, measured rather than guessed, and it's what you'll see next to it in Task Manager. On a machine with enough room to run XCOM 2 it's barely noticeable.

That's nowhere near the 657 MB above, and the difference is the whole point: 657 MB is the bill we *don't* pay. It's what an hour-long station rip would cost if we unpacked the lot in one go, and we never do. We unpack the first minute, then five minutes at a time after that, so only the piece you're actually listening to is ever open.

One caveat: that figure is the app in flight. Unpacking a fresh five-minute window and running the reverb over it spikes well above it for a second or two before handing the memory back, so if you catch it mid-change you'll see a bigger number than the one you'll see the rest of the time.

### Reaction time: Wwise wins, and we built around it

Wwise reacts instantly. We react to a line turning up in a log file, so the fastest we can ever be is a few tenths of a second rather than a few thousandths.

For a radio station that mostly doesn't matter — you're picking a record for the next four minutes, not ducking a gunshot.

Where it *does* bite is the thing we've documented rather than buried: a cinematic starts, XCOM stops writing to its log until the film's over, and the news of it arrives far too late to be any use. That's a real limit of listening to a log, and no amount of cleverness fixes it. It's why the mod shouts *before* a cinematic starts instead of reacting when one does.

---

## 🎙️ Where do the DJ personality packs come from?

**They're already bundled with the app!**

All eight official DJ packs (Roy Hollis, Boom-Bap Steele, Roxy, Valentine Sable, Jetpack Jimmy, Duke Van Halen, Sister Don Daddy Cool, and DJ Donk On It) are bundled directly inside the Steam Workshop binaries item (`3801304028` under `DJs/`).

When you subscribe to the binaries item, Anarchy Music Engine searches that folder automatically and lists the presenters in your **Addons** tab and **Stations** dropdowns ready to host your stations.

---

## 🔄 Can I bring over my old Music Modding System (MMS) mods?

**Yes, with one click in the app.**

Open the **MMS Converter** tab in the app. It scans your Steam Workshop subscriptions (or lets you browse to any mod folder on disk) for MMS packs. Pick the mods you want, choose your export format (lossless **WAV**, compact **MP3**, or modern **OGG Opus**), and hit **Convert Selected**.

The app extracts the audio out of the `.upk` files and builds clean, native Anarchy Music Engine addons with valid state folders and settings files.
