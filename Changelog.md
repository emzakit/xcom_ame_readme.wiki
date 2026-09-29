# Changelog

What changed in each release, newest first — and the checksums for it, so you
can check a download is the file it says it is.

Download source code here:

https://drive.google.com/drive/folders/1WSQk0aXRQExnR4gbJlhFQTb8tA83d_vo

Why is it not on GitHub? Wasn’t fully explained to me, but the OG version had a Spotify and YouTube feature being routed through an audio channel and that seemed to have caused a stir and got all my accounts suspended for a while.

This no longer has it, but I decided to play it safe.

**Is my antivirus right to complain?** Almost certainly not, and here's how to
be sure rather than take my word for it. The app isn't *signed*. Signing means
paying a company every year for a certificate vouching for who wrote the
program, and this is a free mod app. Some antivirus software is suspicious of
any program nobody has vouched for — that's a guess about an unknown file, not
a detection of anything in it.

So every release below has a **scan report** link. That page shows the result
of running that exact file past about seventy different antivirus engines at
once. Click it and read it yourself.

**Which number is which?** The **exe** checksum identifies the program, and is
what the scan report is for. The **zip** checksum only tells you the download
arrived in one piece.

**Checking a file yourself, on Windows.** Open PowerShell in the folder you
unzipped to and run `Get-FileHash .\AnarchyME.exe`. Compare what it prints
with the number below — they should match exactly, and upper or lower case
doesn't matter.

<!-- releases below, newest first -->

## v2.1.3

Support for DJ packs bundled in the Workshop Binaries item, and station track names.


**WORKSHOP BINARIES DJ PACK DISCOVERY**
DJ packs bundled directly inside the Steam Workshop binaries item (under DJs/)
are now automatically discovered. Workshop items were previously scanned only
one folder deep; the binaries item is now searched up to three folders deep,
so bundled presenter packs appear on the Addons tab ready to enable.


**TRACK NAMES FROM PACK SETTINGS**
Stations playing tracks from an addon now read custom track name overrides
defined in the pack's settings file, rather than falling back to raw filenames
in the in-game overlay.


**TEMPLATE PACKS ARE NOT ACTIVE PACKS**
The template folder provided for pack authors is now tagged as a template,
preventing it from appearing as an empty selectable music pack in the Addons
list.

### Checksums for this build

**[Scan report for this build's exe](https://www.virustotal.com/gui/file/d25f2341685732a33a2e6cbb1a4d7ab4e83dda70cb6ac671b666d2e6ebc47107)**

| | |
|---|---|
| Download | `AnarchyME_v2.1.3.zip` |
| Size | 88,322,840 bytes (84 MB) |
| Zip checksum (SHA-256) | `6b44103d3923637114544cb87d8b69d2b9a3753add7009da1e93eb5af2fff66c` |
| `AnarchyME.exe` checksum (SHA-256) | `d25f2341685732a33a2e6cbb1a4d7ab4e83dda70cb6ac671b666d2e6ebc47107` |


## v2.1.2

Fixes for v2.1.1, and a note about the overlay.


**THE OVERLAY NEEDS BORDERLESS WINDOW, AND NOW IT SAYS SO**
If XCOM 2 is running in fullscreen, the in-game overlay cannot appear at all.
The music plays, everything else works, and the overlay simply never shows --
which looks exactly like something being broken.

There is a line in the left-hand column now, under the launch-flag strip,
saying so. It is always there rather than something the app tries to detect:
the display mode lives in the game's own settings and can change between
launches without this app hearing about it, so a line that claimed to know
would be wrong half the time.


**THE RESISTANCE RADIO STATIONS APPEARED TWICE**
Each of the four showed up once as a station from the pack and once as a
station with its DJ attached. Now there are four, each with its presenter.

Turning the DJs off used to remove the four stations along with them. It does
not any more -- the stations stay, they just play with nobody talking over
them.


**A FIRST RUN WITH NO SETTINGS FILE**
v2.1.1 could fail to start on a machine that had no settings file yet. Fixed.

### Checksums for this build

**[Scan report for this build's exe](https://www.virustotal.com/gui/file/db3f30ccbc8b5fc0bf83c2a7f940c86cfd6c63f77d3529ac8c0b10f583fd7438)**

| | |
|---|---|
| Download | `AnarchyME_v2.1.2.zip` |
| Size | 80,751,462 bytes (77 MB) |
| Zip checksum (SHA-256) | `2db076adb9b7f1721a53c225dddc2cd9806f2a7ffd11990211d762bc78d6b4d9` |
| `AnarchyME.exe` checksum (SHA-256) | `db3f30ccbc8b5fc0bf83c2a7f940c86cfd6c63f77d3529ac8c0b10f583fd7438` |


## v2.1.1

The Resistance Radio stations bring their own DJs.


**THE DJS ASSIGN THEMSELVES**
The Resistance Radio Remade pack has four stations and no voices. The four DJ
packs -- Roy Hollis, Boom-Bap Steele, Roxy and Valentine Sable -- have voices
and no music. They were written for each other, so they now find each other:
subscribe to the pack and to any of the DJs, and each one turns up already
hosting the station they were written for.

Nothing else in the app works this way, and nothing else needs to. Every other
pack still leaves it to you -- make a station in the Stations tab, point it at
a folder, pick a DJ -- because every other pairing is yours to choose. This one
has a right answer.

A DJ you are not subscribed to is skipped, and that station simply plays with
nobody talking over it. Anything you change afterwards stays changed: the app
only ever fills in a station that is not there, and never touches one you have
renamed, re-pointed or given to somebody else.

They are on out of the box. Turn them off in the Stations tab if you would
rather do the pairing yourself.

### Checksums for this build

**[Scan report for this build's exe](https://www.virustotal.com/gui/file/ef63f4fdd06828065fcfe52ddc20239ac8bf91480a6f5c50a637351fc2a3d607)**

| | |
|---|---|
| Download | `AnarchyME_v2.1.1.zip` |
| Size | 80,748,971 bytes (77 MB) |
| Zip checksum (SHA-256) | `dc9a0024a095ee1a1162228edb1ec83113b5410509a3e11ac2fa5e475c8f57a4` |
| `AnarchyME.exe` checksum (SHA-256) | `ef63f4fdd06828065fcfe52ddc20239ac8bf91480a6f5c50a637351fc2a3d607` |


## v2.1.0

Music Modding System packs can now be turned into XIPOD packs.


**TURN AN MMS PACK INTO ONE OF YOURS**
There are years of Music Modding System soundtracks on the Workshop, and until
now none of them could be used here -- their music is locked inside Unreal
package files rather than sitting in folders.

There is an MMS tab now. It finds the MMS packs you are subscribed to, and
converts the ones you pick into ordinary XIPOD music packs: real audio files in
real folders, listed on the Addons tab like anything else. Once converted, a
pack is yours -- per-screen volume, effects, loop, the lot.

It reads the pack's own settings to work out what belongs where, so the main
menu music lands on the main menu and the combat music lands in combat. It does
not guess: anything the pack's settings do not account for is left out and
named, so you can see what was skipped and why.

You do not need Music Modding System installed, and converting changes nothing
about the original -- it is only ever read.


**CHOOSE WHAT THE MUSIC IS SAVED AS**
Unreal stores its audio uncompressed, so a big pack converts to a LOT of disk.
One of the packs tested came to 14 GB.

So there is a choice, on the tab:

* WAV keeps the audio exactly as the pack shipped it. Nothing is re-encoded,
  so nothing is lost. It is also the biggest by far.
* MP3 is about a seventh of the size, and plays anywhere.
* OGG is about an eighth, and encodes faster than MP3.

WAV is the default, because it is the one that changes nothing. The size shown
beside each pack follows whichever you pick, so you can see the cost before you
start.


**IT TELLS YOU WHAT IT IS DOING**
Converting a large pack takes a while, so the tab says which pack it is on and
which track it has reached, and the comms log follows along. Packs you have
already converted are marked and left unticked, so pressing Convert again does
not redo work you have already done.


**ALSO**
* The Import MMS button on the Addons tab opens the MMS tab, rather than a
  second converter of its own.

### Checksums for this build

**[Scan report for this build's exe](https://www.virustotal.com/gui/file/0783886f848e52d95e7f6b949ed14b5e4e459d1461c04f73e2773afa0abc0679)**

| | |
|---|---|
| Download | `AnarchyME_v2.1.0.zip` |
| Size | 80,732,169 bytes (77 MB) |
| Zip checksum (SHA-256) | `591379c37843f578a6f5bf29723218e8d99945aa70418e2a957254aa138b8ec6` |
| `AnarchyME.exe` checksum (SHA-256) | `0783886f848e52d95e7f6b949ed14b5e4e459d1461c04f73e2773afa0abc0679` |


## v2.0.3

Radio stations play again, the music stops jumping, and there is an update
button that does the looking for you.


**RADIO STATIONS WIRED TO A SCREEN NOW ACTUALLY PLAY**
If you made a station pack the way the guide describes -- your music in
folders named after your STATIONS rather than after parts of the game, and
each station told which screen it belongs to -- it played nothing at all.
Not on the screen it named, not anywhere.

It would still play if you pressed Play and forced it, which made it look
like a problem with the buttons. It was not. Arriving at a screen, and
tuning by name, both checked whether that screen had any loose music files
on it first -- and a station pack deliberately has none, because its music
is organised by station. So the app gave up before it ever looked at your
stations.

Both halves of the rule work now: put your files in the state folders, OR
name the screen in your settings file. Either is enough.

This also means the app correctly tells Music Modding System that it has
those screens covered, so you will not get two soundtracks playing over each
other on them.


**A SCREEN YOU SWITCHED OFF NOW SAYS SO**
Switching a part of the game off means "leave this one alone" -- the app
stands down and XCOM's own music plays there. That is on purpose, and it is
very easy to do by accident and then wonder why one screen is silent.

The log now says which screen is switched off and where to turn it back on,
once, instead of only the in-character line that never named either.


**THE MUSIC NO LONGER JUMPS AFTER A DJ TALKS**
When a station's DJ or a cue played over the music, the music ducked under
it -- correct -- and then came back at FULL volume instead of at yours. If
your volume was set to anything less than maximum, and it is by default, the
music surged every time a cue finished and sat there until the next screen
change put it right.

It reads like the rest of the game ducking away, because that is what a
sudden jump in one sound does to everything around it. Several people
described it as gunshots and dialogue dipping in and out. Nothing was ever
being done to the game's audio -- the app has never had any way to touch it --
it was our own music getting louder.

It now comes back exactly where it was, and it follows your per-screen
volume too, which it never did before.


**VICTORY AND DEFEAT HAVE THEIR OWN EFFECTS, AND THEY ARE CLEAN**
The two little stings that play when a mission ends had no slot of their own
under Effects, so they borrowed the Avenger's -- radio crackle, big-room
reverb and all. A one-second fanfare wearing the hangar's sound is not what
anyone picked, and it stood out badly.

They each have their own slot now, and out of the box they sound like Squad
Select does: clean, no effects. That is the setting you were almost certainly
expecting the whole time. If you want them dirty, they are yours to dirty --
Effects > Victory and Effects > Defeat.

Loop and Random Start are not offered on them. A sting plays once, start to
finish, so neither ever meant anything there.


**THE GEOSCAPE IS CLEAN OUT OF THE BOX TOO**
It was carrying a preset nobody chose. Same correction, same reason: the
world map is not the inside of the Avenger, and it should not sound like it.

Only the defaults moved. Anything you set yourself is untouched.


**AN UPDATE BUTTON, AT THE BOTTOM LEFT**
Under Music Folder. It says "Check for Updates" until there is one, and then
it says so and names the version. Press it and you are taken straight to it.

It looks in two places, in this order:

* The Steam Workshop item that carries the app. Steam has already downloaded
  it, so there is nothing to fetch, it works with the connection down, and
  the app can check the file against the checksum published beside it before
  installing anything.
* The Google Drive folder, exactly as before, for anyone not subscribed --
  people who downloaded the zip by hand, or unsubscribed, or run from source.

If the first one has nothing to say, for any reason at all, the second one
answers. Neither depends on the other.


**ALSO**
* The instructions on both Workshop pages have been rewritten from scratch to
  be much easier to follow, with numbered steps and plainer words.
* The manual and the wiki have had the same treatment, including a new
  section for "only one part of the game has music".
* Every release's notes and checksums now live on one page on the wiki, and
  everything else links to it.
* A station name written in the wrong half of a settings file used to be
  ignored without a word. The app now says so and names the station.

### Checksums for this build

**[Scan report for this build's exe](https://www.virustotal.com/gui/file/28be628579a944bb4263876431273d70385481c918ecf9b01b99a7ac1fda35db)**

| | |
|---|---|
| Download | `AnarchyME_v2.0.3.zip` |
| Size | 80,597,972 bytes (77 MB) |
| Zip checksum (SHA-256) | `26c102e030fcedc8c9d1e1a44dd7e3082a2eb980aab726e35c21615269eae87d` |
| `AnarchyME.exe` checksum (SHA-256) | `28be628579a944bb4263876431273d70385481c918ecf9b01b99a7ac1fda35db` |


## v2.0.2

The big one: a station you tune to stays where it belongs.


**A TUNED STATION NO LONGER FOLLOWS YOU EVERYWHERE**
Turn the dial to a station and it used to play on EVERY screen after that --
over the Geoscape, over the sneaking-around bit, over a firefight -- until
you turned it off again. The screen's own music was worked out and then
thrown away. If a pack had music wired for a Chosen showing up, you never
heard it, because the tuned station got there first.

A station now plays on the screen it belongs to, and the others go back to
their own music. Your choice is still remembered: walk away, come back, and
it is still tuned.

How a station knows where it belongs, in order:

* It says so, with "state" in the pack's settings file.
* Or the pack's "folders" block already said so -- a station that plays a
  file from a folder you mapped to a screen belongs to that screen. Nothing
  has to be written twice.
* Resistance Radio content belongs to the Avenger, which is where Resistance
  Radio has always played.

Nothing to change in any pack that was wired properly. If one of yours was
relying on a tuned station bleeding into other screens, that was never
deliberate.


**"RADIO MODE" IS NOW "AVENGER RADIO"**
Same switch, clearer name. It was always Avenger-only -- long-form radio is
downtime listening, and a DJ cracking jokes mid-firefight kills the tension
-- but nothing about the name said so.

Think of it as the Avenger's default: what plays there when nothing else has
claimed the screen. Stations and per-screen settings still override it.

The switch and its three Radio Source choices now also appear under
Effects > Avenger, so it is unmistakable which screen they apply to. It is
one setting shown in two places -- flip it anywhere and both move.

### Checksums for this build

**[Scan report for this build's exe](https://www.virustotal.com/gui/file/6f1494f9e4b6cce1c25090da73f9ba3a40e27947513c95c16f2ac0f63f1aba37)**

| | |
|---|---|
| Download | `AnarchyME_v2.0.2.zip` |
| Size | 80,552,791 bytes (77 MB) |
| Zip checksum (SHA-256) | `80db9b7179fe385b7859fbdbdd023fb9c78ad4f0b7ae1595b131523bcf86cfa6` |
| `AnarchyME.exe` checksum (SHA-256) | `6f1494f9e4b6cce1c25090da73f9ba3a40e27947513c95c16f2ac0f63f1aba37` |


## v2.0.1

A small one, about the manual.


**THE MANUAL IS A TAB NOW, AND IT KEEPS ITSELF CURRENT**
The little "?" in the title bar has become a proper HELP tab, next to Test
Bench. Same manual, somewhere you can actually find it.

It also stops going stale. The pages now come from the Workshop item that
carries the app, so Steam refreshes them on its own whenever they change --
no new version of the app needed to fix a typo or add a page.

The Help tab tells you which copy you are reading: the one Steam keeps up to
date, the one that shipped inside your build, or the wiki online if you have
neither. If there is no manual on your machine at all, the button opens the
wiki instead of doing nothing.

Nothing you set up changes. This is where the documentation lives, not how
the app works.

*No published checksums for this one — it predates the scan page.*


## v2.0.0

This one is about music packs: which ones you have, what each one is, what
one is allowed to do while it plays, and how you make your own.


**NOTHING YOU ALREADY SET UP NEEDS CHANGING**
The number jumps because there is a lot here, not because anything you have
has to be redone.

* Your music folders are where they were, with the names they had. Nothing
  to move, nothing to rename.
* Your xipod_config.json is read exactly as before. No setting was renamed
  or taken away.
* Every music pack already published works the way it did. Everything new a
  pack can do, it has to ask for, and a pack that asks for nothing behaves
  exactly as it always has.
* One name on screen changed: Shell Menu is now Main Menu. That is the
  label only. The STATE_SHELL_MENU folder keeps its name.


**A PACK YOU SWITCH OFF NOW STOPS PLAYING**
Switching a music pack off from the in-game overlay used to tick the box and
do nothing else. Its tracks stayed in the running order, so pressing Next
could hand you a song from the pack you had just turned off, and it kept
happening for the rest of the session.

A pack's tracks now leave the running order the moment you untick it. The
track already playing is left to finish.


**THREE KINDS OF PACK, AND EACH IS LABELLED RIGHT**
v1.0.1 sorted packs into soundtracks and stations. There are three:

* A SOUNDTRACK plays in the background and follows the screen you are on.
* A STATION sits on the dial and you tune to it.
* A DJ presents over your own records. You do not tune to a DJ. You pick one
  as the DJ on a station of your own, and its badge on the card says so.

DJ packs were turning up badged as soundtracks, and any soundtrack pack that
happened to carry a station inside it was badged as a station. Both are
right now.


**THE ADDONS LIST IS SORTED INTO SECTIONS**
Your packs sit under three headings, Soundtracks, Stations and DJs, instead
of in one long list. The in-game overlay's Addons page groups them the same
way, so the two never disagree, and a heading with nothing under it is not
drawn at all.

* Each section folds, and carries a count of how many of its packs are
  switched on out of the total. The count updates as you tick packs on and
  off without the list rebuilding underneath you. Sections start open, and
  the pack cards inside them start closed.
* A Show box, All or On or Off, sits beside the sort and genre boxes. The
  headings already say what kind each pack is, so this answers the question
  left over: what have you actually got running.
* Unticking a pack no longer throws you back to the top of the list. It used
  to redraw the whole list half a second later, and that scrolled you up.
  Nothing on screen needed redrawing, so the redraw is gone.


**LOCAL FILES GROUPS EACH SCREEN WITH ITS LOOP FOLDER**
A screen's normal music folder and its _LOOP twin now sit together inside
one folding section named for that screen, with the number of tracks under
it. Before, the two halves of one screen could be at opposite ends of a long
scroll. A screen where you are only using one of the two folders is still
drawn as a single plain card, so nothing gains a box around it for no
reason.


**WHAT A PACK IS ALLOWED TO DO WHILE IT PLAYS**
Two new things, and a pack has to ask for each one.

* A pack can make ITS OWN music loop on screens it names, the Geoscape for
  instance, without touching your Loop Track boxes. It only applies to that
  pack's music. Another pack's track, or your own, still follows whatever
  you set. Nothing is saved and no setting of yours moves, so the comms log
  naming the pack that asked is the only way to tell why a track went round
  while your own box sits unticked.
* A pack can mark folders whose recordings should drop in part-way through
  rather than start at 0:00. It was built for hour-and-a-half DJ mixes,
  which otherwise get heard from their opening minutes over and over,
  because the running order is rebuilt every time you change screen. This is
  not Radio Mode: the recording plays on to the end rather than re-tuning
  after a few minutes. Only music is treated this way. A jingle, a station
  ident or a DJ line is never cut into.

The pack authoring guide covers both: what each one does, what it cannot do,
and the ways a declaration can end up doing nothing.


**MAKING A MUSIC PACK NO LONGER NEEDS THE XCOM 2 SDK**
A content-only music pack needs no SDK, no ModBuddy and nothing compiled. It
is a folder you copy.

Music Pack Template sits in the folder you unzipped the app into. Copy it,
rename it, drop your audio into the Content folders, fill in a few lines of
JSON, upload. The template now carries its own guide, covering every setting
a pack can have and both ways of writing one.

Uploading is the Alternative Mod Uploader's job, and players need no mod
launcher to enable your pack -- they switch it on in the Addons tab.

If you are updating a pack you have already published, use the right button.
The uploader's main Upload button always creates a brand new Workshop item,
even for a pack that is already up there, because it throws the pack's own
id away. Pick the pack's row and use Upload a new version instead. That is
written down in the guide now, after it produced a duplicate in testing.


**A PACK'S SETTINGS CAN BE SPLIT ACROSS SEVERAL FILES**
A pack used to need one settings file carrying everything. It can now keep
who it is in xipod_settings.json and what it plays in xipod_clock_*.json
files beside it, one per kind: soundtrack, DJ, station. Keep the one you are
making and delete the rest -- or leave them, because a file pointing at
folders you never made finds nothing and stays quiet.

Writing the whole pack in one file still works and is unchanged, so every
pack already published behaves exactly as before.

The settings that say what a pack IS -- its name, its author, its kind --
are only allowed in the main file, so a leftover clock file cannot quietly
relabel a soundtrack pack as a presenter.


**THE TEMPLATE THAT SHIPS WITH THE APP**
* It is split the same way: an identity file plus one file each for a
  soundtrack, a DJ and a station, each carrying only what that kind needs.
  Before, there were four near-identical copies of one long file with most
  of it switched off.
* It arrives with a ready-made folder for every part of the game, already
  wired up, so you only drop music in.
* It is one folder now. The download used to carry the template alongside
  two test packs and 5.7 MB of test tones, so an author opening Music Pack
  Template had to guess which of three folders was the template -- and one
  of the test packs would have listed in your own Addons tab as an ordinary
  pack. Only the template ships.


**THE MUSIC PACKS THEMSELVES**
All seven are on the Workshop and all were rebuilt for this release.

* RESISTANCE RADIO puts seven named stations on the dial instead of arriving
  as one entry: Chatterbox, County Radio, Podcast, West Coast, HipHop
  Classics, Liberty Rock and Non Stop Pop.
* THE CINEMATIC MUSIC PACK is a soundtrack pack that also puts four
  feature-length mixes on the dial under their own names. Each is one long
  recording rather than a shuffle, and each drops in part-way through, so
  you are not always hearing its opening minutes. Its mission music stays
  off the dial, where it belongs.
* XCOM: THE MUSICAL plays the music it says it does. Most of its stations
  were pointing at folders that had been renamed or deleted, so they played
  nothing at all. Every one was repointed at the real folder.
* THE FOUR DJ PACKS -- Valentine Sable, Roy Hollis, Roxy and Boom-Bap
  Steele -- ship a presenter and no music. Their readmes described a tab the
  app no longer has; they describe the real route now, which is the Stations
  tab, Create station, and the DJ dropdown.


**ALSO IN THE APP**
* The row of tick boxes for which parts of the game get your music has a
  proper heading now, instead of one dim line that was easy to miss.
  Underneath it, a note spells out what unticking a screen actually does:
  the game's own soundtrack plays there instead, or your Music Modding
  System packs if you have them. It also says the change takes effect
  immediately, while silencing Music Modding System itself waits for the
  next game launch.
* Shell Menu is called Main Menu everywhere it appears: the screen toggles,
  the Effects tabs, the overlay, and the picker where you choose where a
  station plays.
* The window and system tray icon is the current artwork. It was still the
  cover art of the older app this one replaced. The icon on the .exe file
  itself, the one Explorer and a desktop shortcut draw, is still the old
  art.
* The manual that ships with the app pointed at a Workshop mod that no
  longer exists, beside a cover image that had already been deleted. It
  points at Resistance Radio instead.


**KNOWN, AND NOT FIXED**
* A tuned station restarts from the top when you change screen. That is fine
  for a DJ pack of short items, less so for a two-hour mix. A pack can now
  mark its long recordings to drop in at a random point instead, which is
  what the mixes on the dial do, and ticking Random Start for a screen has
  the same effect for anything else. Holding a tuned station steady across
  screen changes has not been done.
* Switching a pack off in the desktop Addons window has a fraction of a
  second where Next can still reach that pack. The in-game overlay is fixed.
* Spotting which enemy you are facing -- pointing music at a Chosen or an
  Alien Ruler -- is still experimental and can be missed entirely. Build a
  pack around a Chosen theme only if you are happy for it not to fire.
* The tactical side is still beta. For combat we still recommend Music
  Modding System packs: leave STATE_MISSION_COMBAT empty and it takes
  combat straight back.

### Checksums for this build

**[Scan report for this build's exe](https://www.virustotal.com/gui/file/32a9191f68804de7add1ba626fc84d4ddebc4993c6497ea35f09933696c5e9f2)**

| | |
|---|---|
| Download | `AnarchyME_v2.0.0.zip` |
| Size | 81,874,247 bytes (78 MB) |
| Zip checksum (SHA-256) | `118a050d657645f71bc0f3bbeea203c1c6f3b9e5a3bcca43c5132c1ca20c5fc5` |
| `AnarchyME.exe` checksum (SHA-256) | `32a9191f68804de7add1ba626fc84d4ddebc4993c6497ea35f09933696c5e9f2` |


## v1.0.1

Fixes how music packs appear on the in-game dial.


**SOUNDTRACKS AND STATIONS ARE NOW TWO DIFFERENT THINGS**
Every music pack used to land on the dial as something you could tune to,
whether or not it was built to be one. A pack of combat cues showed up as
dozens of separate entries. Nobody tunes to Combat Music on purpose.

There are two kinds of pack now, and the first is the default:

* A SOUNDTRACK plays in the background and follows the screen you are on.
  You never pick it and never see it listed. A pack gets this by doing
  nothing, so every pack already published behaves this way unchanged.

* A STATION sits on the dial. You flick through them, tune to one on purpose,
  and it stays put while you move between screens. A pack has to ask to be
  one.

A pack asks by putting "type": "radio" in its xipod_settings.json, or by
listing folders under a "dial" block if it ships background music as well as
a station. The pack authoring guide in the wiki covers both.

The Addons list now shows which kind each pack is, so a pack that is missing
from the dial says why on its own card.

Your own STATE_RESISTANCE_RADIO and STATE_AVENGER folders are unaffected and
still appear on the dial as they always did. The Show All Stations toggle
still reveals the rest of your own folders.


**REMOVED: THE VINYL CRACKLE**
The looped record-surface noise that played under everything is gone, along
with its on/off switch and level slider on the Effects > Extras tab.

It was never doing much: the Avenger is a loud room full of hums and engine
noise, and the crackle sat under all of that where nobody could hear it.

The tuning sting is untouched. That is the short sweep you hear when a track
starts partway through, and it stays exactly as it was.

If your xipod_config.json still has "vinyl_bed" or "vinyl_bed_volume" in it,
the app ignores them and you can delete the lines. A music pack that declares
a "vinyl_bed" block is likewise ignored and plays normally otherwise.


**ALSO FIXED**
* Two packs that declared a station under the same name used to collapse into
  a single dial entry. One of them vanished and its music played under the
  other one's name.
* A pack could take over one of your own stations -- renaming it and mixing
  its own tracks into it -- if it happened to use the same name for a folder.
* A pack that declared itself a radio station could still be missing from the
  dial, depending on how it was built.
* Typing a station name at the console now finds the same stations the
  overlay shows. The two could disagree.
* The Options screen no longer names an older version of the app in the
  Addon Testing Folder description.
* The overlay's Addons page now shows the same pack information the desktop
  window does.

*No published checksums for this one — it predates the scan page.*


## v1.0.0

First release.

Anarchy Music Engine replaces XCOM 2's soundtrack with your own music. You
drop audio files into folders and they play in the right part of the game.
This is version one, so everything below is new.

You need the Workshop mod and Music Modding System as well as this app. The
app on its own makes no sound, and the mod on its own makes no sound either.


**YOUR MUSIC**
* A folder for each part of the game: the main menu, your ship, the world
  map, choosing your squad, exploring, combat, and the win and lose stingers.
  Fill the ones you want and leave the rest alone.
* An empty folder means XCOM's own music still plays there. Nothing is
  replaced unless you replace it.
* Each folder has a _LOOP twin, for one track on repeat instead of a shuffle.
* Plays .mp3, .ogg, .wav, .flac, .m4a, .opus and .wma as they are. No
  converting, no renaming, no ffmpeg to install.
* Your music is never copied or moved. It plays where it sits.


**RADIO MODE**
* Every track starts partway through, wherever the broadcast happens to be,
  rather than from the beginning. It sounds like a station that was already
  on air rather than a playlist starting over.
* A two-second sweep across the band before each landing.
* Built for long radio rips: DJ chat, adverts, phone-ins.
* Turn several stations on at once and they are woven together rather than
  queued one after another.


**STATIONS**
* Build your own. Name one, point it at a folder of music, choose where it
  plays.
* Give a station a DJ. Some packs are a presenter and no music at all: they
  do their whole show over your records, with jingles, links and ad reads.
  Preview one before you commit to it.
* A format clock lets a station run to a schedule rather than a shuffle.


**EFFECTS**
* Fourteen sliders in plain English: Tinny, Muffled, Room size, Room amount,
  Bass boost, Wobble, Wobble speed, Crunch, Echo gap, Echo amount, Fuzzy,
  Bad signal, Phone call and Real room.
* Set them differently for each part of the game.
* Move a slider and you hear it land on the track already playing.
* Presets, saved and named, and shareable as a file.
* Real room uses impulse responses you supply yourself. The app ships none:
  an impulse response is someone's recording of someone's room and carries
  its own licence.
* Load your own VST plugin into the chain.
* Vinyl crackle, laid under the music rather than over it.


**IN THE GAME**
* An overlay: press Ctrl+Alt+R to see what is playing, switch station and
  change settings without leaving the game. Needs borderless windowed mode.
* Global hotkeys: Ctrl+Alt+P to play or pause, N for next, B for back. These
  work whatever the game is doing.
* Eighteen console commands, for anyone playing in exclusive fullscreen where
  no overlay can draw.


**MUSIC PACKS**
* Packs from the Steam Workshop appear in the app with an on/off switch.
  Nothing is copied to your drive.
* A pack a friend zips up and sends you works too: drop it in your music
  folder.
* Make your own without writing any code. The ModBuddy template is in the
  Music Pack Template folder next to the app, and the guide walks through it.


**THE APP ITSELF**
* The whole manual is included. Press the ? button in the title bar and it
  opens in your browser. No internet needed.
* Checks for updates on its own, installs beside the version you have rather
  than over it, and keeps the old one. One button puts it back if an update
  goes wrong.
* Finds your game, your log and your Workshop folder by itself. Press
  "Find my paths" and correct anything it marks red.
* Writes nothing outside its own folder and your music folder.


**NOT IN THIS VERSION**
* Spotify and YouTube. Earlier builds of the previous app could treat a
  playlist link as a station. That is gone and is not coming back: a station
  takes a folder of files on your own machine.

*No published checksums for this one — it predates the scan page.*

